# 阶段六：订单状态及事件处理

> 目标：说明 `OrderCommand` 的生命周期、订单「状态」的表达方式、事件模型（`MatcherTradeEvent`）、R2 清算、结果派发与报表聚合。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. **系统没有显式的订单状态枚举/状态机**。订单状态是**隐式**的，由以下信息共同表达：
   - `OrderCommand.resultCode`（命令执行结果）；
   - `DirectOrder.filled` 与 `size`（是否全部成交）；
   - 订单是否仍在 `orderIdIndex` / 价格链中（是否挂在订单簿上）；
   - `MatcherTradeEvent` 链中的 `TRADE/REJECT/REDUCE`。
2. 事件统一建模为 `MatcherTradeEvent` 单向链表，挂在 `OrderCommand.matcherEvent` 上，由 ME 生成、R2 消费、E 派发。
3. R1 负责「冻结/风控」，ME 负责「撮合成交并生成事件」，R2 负责「按事件结算与释放冻结」。
4. 结果通过 `ResultsHandler` → `SimpleEventsProcessor` → `IEventsHandler` 派发，同时 `ExchangeApi.processResult` 完成 Future。

---

## 2. `OrderCommand` 结构

见 [OrderCommand.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/cmd/OrderCommand.java#L29-L79)。

| 字段 | 含义 | 写入阶段 |
|---|---|---|
| `command` | `OrderCommandType` | 提交时（`ExchangeApi`） |
| `orderId` | 订单号（也用作序列号定位） | 提交时 |
| `symbol` | 标的 id | 提交时 |
| `price` | 价格（`FOK_BUDGET` 时语义特殊） | 提交时 |
| `size` | 数量（`REDUCE` 时为减量；`BALANCE_ADJUSTMENT` 时为 0） | 提交时 |
| `reserveBidPrice` | 买单预留价（用于改价/冻结差额释放） | 提交时 |
| `action` | `ASK/BID` | 提交时；撤单/减量/改价时由订单簿回填原方向 |
| `orderType` | `GTC/IOC/FOK_BUDGET/...` | 提交时 |
| `uid` | 用户 id | 提交时 |
| `timestamp` | 时间戳 | 提交时 |
| `userCookie` | 网关透传标识（二进制消息的 transferId） | 提交时 |
| `eventsGroup` | 分组号 | `GroupingProcessor` |
| `serviceFlags` | 服务标记（bit0 触发 L2 快照） | `GroupingProcessor` |
| `resultCode` | 执行结果码 | R1 / ME / R2 / 持久化命令 |
| `matcherEvent` | 事件链头 | ME |
| `marketData` | L2 快照（可选） | ME |

辅助方法：`newOrder/cancel/reduce/update` 工厂方法（主要供测试），`processMatcherEvents(Consumer)` 遍历事件链，`writeTo/copy`。见 [OrderCommand.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/cmd/OrderCommand.java#L81-L214)。

---

## 3. 订单「状态」的隐式表达

### 3.1 下单

| 阶段 | 状态特征 | 源码 |
|---|---|---|
| 提交 | `resultCode = NEW`，尚未进入订单簿 | `NEW_ORDER_TRANSLATOR` |
| R1 通过 | `resultCode = VALID_FOR_MATCHING_ENGINE`，资金已冻结 | `RiskEngine.preProcessCommand` / `placeExchangeOrder` |
| R1 拒绝 | `RISK_NSF` / `AUTH_INVALID_USER` / `INVALID_SYMBOL` 等，**不进入撮合** | 同上 |
| 撮合后全部成交 | 订单不写入 `orderIdIndex`，仅返回事件链 | `newOrderPlaceGtc`：`filledSize == size` 直接 return |
| 撮合后部分成交并挂单 | `DirectOrder.filled < size`，存在于 `orderIdIndex` 与价格链 | `insertOrder` |
| IOC 未完全成交 | 不挂单，链首出现 `REJECT`（未成交量） | `newOrderMatchIoc` + `attachRejectEvent` |
| FOK_BUDGET 预算不满足 | 不撮合，整单 `REJECT` | `newOrderMatchFokBudget` |

依据：[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L305)、[OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L104-L171)。

> **重要**：完全成交/已撤销的订单不会保留历史记录。`OrderBook` 只保存未完成订单，`UserProfile` 只保存余额/持仓。需要用报表（`SingleUserReportQuery`）或外部系统来还原历史。

### 3.2 撤单 / 减量 / 改价

| 操作 | 状态变化 | 事件 |
|---|---|---|
| `CANCEL_ORDER` | 从 `orderIdIndex` 和价格链移除，对象归还池 | 单个 `REDUCE`（`activeOrderCompleted=true`） |
| `REDUCE_ORDER` | 减 `size` / `bucket.volume`；减到 0 则移除 | 单个 `REDUCE`（`completed` 表示是否移除） |
| `MOVE_ORDER` | 先移除，改价后再以 taker 撮合，剩余重新挂单 | 可能有多条 `TRADE` |

依据：[OrderBookDirectImpl.java `cancelOrder/reduceOrder/moveOrder`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L338-L443)。

---

## 4. 事件模型：`MatcherTradeEvent`

### 4.1 结构

见 [MatcherTradeEvent.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/MatcherTradeEvent.java#L35-L67)。

```java
MatcherEventType eventType;      // TRADE / REJECT / REDUCE / BINARY_EVENT
int section;                     // 报表分片标识
boolean activeOrderCompleted;    // taker 是否完成/被拒/被撤
long matchedOrderId;             // maker 订单号（TRADE）
long matchedOrderUid;            // maker uid（TRADE）
boolean matchedOrderCompleted;   // maker 是否完全成交
long price;                      // 成交价（maker 价）
long size;                       // 成交量 / 减量 / 未成交量
long bidderHoldPrice;            // 买单持有价（冻结口径）
MatcherTradeEvent nextEvent;     // 链
```

### 4.2 各类型字段语义

| `eventType` | `size` 含义 | 其他关键字段 | 生成位置 |
|---|---|---|---|
| `TRADE` | 本笔成交量 | `matchedOrderId/Uid`、`price`、`matchedOrderCompleted`、`bidderHoldPrice` | `OrderBookEventsHelper.sendTradeEvent` |
| `REJECT` | 被拒绝/未成交数量 | `price`、`bidderHoldPrice` | `attachRejectEvent` |
| `REDUCE` | 撤单剩余量 / 实际减量 | `price`、`bidderHoldPrice` | `sendReduceEvent` |
| `BINARY_EVENT` | 二进制/报表数据分段 | `section`、5 个 long 组成的记录 | `createBinaryEventsChain` |

见 [MatcherEventType.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/MatcherEventType.java#L18-L35) 与 [OrderBookEventsHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookEventsHelper.java#L44-L156)。

### 4.3 链的构造顺序

- `TRADE` / `REDUCE`：**顺序追加**（`eventsTail.nextEvent = ...`）。
- `REJECT`：**头插**（`event.nextEvent = cmd.matcherEvent; cmd.matcherEvent = event`）。
- 因此对于一个「先部分成交、后因 IOC 剩余被拒」的订单，链是 `REJECT -> TRADE...`。这与 `RiskEngine.handlerRiskRelease` 中「REJECT always comes first」的注释一致。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L586-L592)。

### 4.4 池化

- 全局常量 `ExchangeCore.EVENTS_POOLING = false`，因此 `OrderBookEventsHelper.newMatcherEvent()` 每次都 `new MatcherTradeEvent()`。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L68-L69) 与 [OrderBookEventsHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookEventsHelper.java#L186-L199)。
- `SharedPool` 与池化分支仍然存在，但默认不启用；启用后 `GroupingProcessor` 会把上一轮事件链归还池。见 [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L182-L208)。

---

## 5. R2 清算：事件如何改变账户状态

入口：[`RiskEngine.handlerRiskRelease(seq, cmd)`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L558-L622)。

### 5.1 总体流程

1. 读取 `cmd.marketData` 与 `cmd.matcherEvent`；若二者都为空，或只有 `BINARY_EVENT`，直接返回。
2. 查 `CoreSymbolSpecification`；`takerSell = cmd.action == ASK`。
3. 按 symbol 类型分派：
   - `CURRENCY_EXCHANGE_PAIR`（现货）：先处理链首的 `REJECT/REDUCE`，再按 taker 方向批量处理 `TRADE`。
   - `FUTURES_CONTRACT`（合约）：逐条处理，更新持仓与保证金。
4. 若 `marketData != null` 且开启保证金模式，更新 `lastPriceCache`（最优买卖价）。

### 5.2 现货卖出（taker ASK）

[`handleMatcherEventsExchangeSell`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L687-L736)：

- taker 汇总：`Σ(size)`、`Σ(size * price)`；
- 对属于本 shard 的 maker（买方）：
  - 释放预留差额：`priceDiff = bidderHoldPrice - price` → `calculateAmountBidReleaseCorrMaker(...)` 计入 maker 的 quote；
  - maker 获得 base：`calculateAmountAsk(size, spec)`；
- taker 获得 quote：`Σ(size*price) * quoteScaleK - takerFee * Σ(size)`；
- 累计手续费：`takerFee*takerSize + makerFee*makerSize`。

### 5.3 现货买入（taker BID）

[`handleMatcherEventsExchangeBuy`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L738-L791)：

- taker 汇总：`Σ(size*price)`（实际花费）、`Σ(size*bidderHoldPrice)`（冻结口径）；
- 对属于本 shard 的 maker（卖方）：maker 获得 quote `size*price*quoteScaleK - makerFee*size`；
- taker：
  - 退回差额：`(heldSum - priceSum) * quoteScaleK`；
  - 获得 base：`size * baseScaleK`；
  - `FOK_BUDGET` 特例：`heldSum = cmd.price`（预算总额）。
- 累计手续费。

### 5.4 REJECT / REDUCE

[`handleMatcherRejectReduceEventExchange`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L661-L684)：

- taker 卖出：退回冻结的 base `calculateAmountAsk(size, spec)`；
- taker 买入：
  - `FOK_BUDGET`：按预算口径退回 quote；
  - 其他：按 `bidderHoldPrice` 退回 quote（正好是下单时冻结的金额）。

### 5.5 合约（保证金）

[`handleMatcherEventMargin`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L624-L659)：

- taker：`SymbolPositionRecord.updatePositionForMarginTrade(action, size, price)` → 先释放 pending，再平/开仓；按 `takerFee` 扣费。
- maker（若属于本 shard）：方向取反更新持仓，按 `makerFee` 扣费。
- 持仓空则 `removePositionRecord` 并归还对象池。
- 持仓/保证金计算见 [SymbolPositionRecord.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/SymbolPositionRecord.java#L111-L207)。

---

## 6. 结果派发：从 Disruptor 到用户回调

### 6.1 `ResultsHandler`

[ResultsHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/ResultsHandler.java#L18-L28)：

- 维护 `processingEnabled`，由 `GROUPING_CONTROL`（`orderId == 1`）开关；回放期间关闭。
- 开启时调用 `resultsConsumer.accept(cmd, seq)`。

在 `ExchangeCore` 中该 consumer 是先 `resultsHandler.onEvent` 再 `api.processResult`（见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L203-L208)）。

### 6.2 `SimpleEventsProcessor` / `IEventsHandler`

[SimpleEventsProcessor.accept](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java#L27-L36) 的调用顺序：

1. `sendCommandResult` → `IEventsHandler.commandResult(ApiCommandResult)`；
2. `sendTradeEvents`：
   - 若链首是 `REDUCE` → `reduceEvent(...)`；
   - 否则遍历链收集 `TRADE` 与 `REJECT`，先 `tradeEvent(...)` 再 `rejectEvent(...)`；
3. `sendMarketData` → `orderBook(...)`（若 `cmd.marketData != null`）。

接口契约（含顺序说明）见 [IEventsHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/IEventsHandler.java#L10-L58)。

要点：
- `SimpleEventsProcessor` 把内部事件转换为**不可变 DTO**（`TradeEvent`、`ReduceEvent`、`RejectEvent`、`OrderBook`），避免用户看到会被复用的内部对象。
- 用户回调发生在一个 Disruptor 线程上，**不要阻塞**，否则会拖慢整条流水线。

### 6.3 Future 完成

`ExchangeApi.processResult(seq, cmd)` 从 `promises` 移除并执行回调，从而 `complete` 对应 Future。见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L64-L73)。

---

## 7. 报表查询：跨 shard 的事件聚合

报表使用二进制命令通道：

1. `ExchangeApi.processReport(query, transferId)` → `submitQueryAsync` → `publishQuery`（`BINARY_DATA_QUERY`），见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L255-L296)。
2. 大消息被 `publishBinaryData` 分片成多条 `OrderCommand`，最后一片 `symbol = -1`。
3. `BinaryCommandsProcessor.acceptBinaryFrame` 在 **每个 RE shard（R1 阶段）** 与 **每个 ME shard（ME 阶段）** 各执行一次：
   - 收齐分片后反序列化查询，调用 `ReportQuery.process(RiskEngine)` 或 `process(MatchingEngineRouter)`；
   - 结果写入 `BINARY_EVENT` 链，`section` 区分来源：RE 用 `shardId`，ME 用 `shardId + 1024`。
4. 所有 R1 在 ME 之前完成，所有 ME 在 E 之前完成，因此到 Results 阶段时所有分片的 `BINARY_EVENT` 都已挂到命令上。
5. `ExchangeApi.processReport` 用 `OrderBookEventsHelper.deserializeEvents(cmd)` 按 `section` 聚合，调用 `query.createResult(sections)` 生成最终结果。

依据：[BinaryCommandsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/BinaryCommandsProcessor.java#L95-L148)、[MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L134-L158)、[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L128-L136)、[ReportQuery.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/api/reports/ReportQuery.java#L31-L59)。

---

## 8. 状态哈希

`StateHash` 用于一致性校验（`StateHashReportQuery`）：

- `IOrderBook.stateHash()` 与实现无关：ask 流 + bid 流 + symbolSpec。见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L114-L135)。
- `UserProfile.stateHash()` 覆盖 uid、positions、adjustmentsCounter、accounts、userStatus。见 [UserProfile.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/UserProfile.java#L111-L119)。
- `RiskEngine.writeMarshallable` 与 `MatchingEngineRouter.writeMarshallable` 定义各自模块的快照内容，`StateHashReportResult` 汇总各模块哈希。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L799-L811)、[MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L273-L280)、[StateHashReportResult.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/api/reports/StateHashReportResult.java#L48-L73)。

---

## 9. 线程模型与并发安全

- `MatcherTradeEvent` 链由 ME 线程构造，R2/E 只读；可见性由 SequenceBarrier 保证。
- `ResultsHandler.processingEnabled` 是普通 `boolean`，只在 Results 线程读写（`GROUPING_CONTROL` 也由它消费），因此无需同步；但这意味着它的状态是**每 Results 线程私有**的，与 `GroupingProcessor` 的 `groupingEnabled` 是两份独立状态。
- `SimpleEventsProcessor` 在每个回调里创建 DTO；若用户回调抛异常，`SimpleEventsProcessor` 会捕获并记录（`try/catch` 包住整个 `accept`），但 `ExchangeApi.processResult` 在其之后执行，异常不会阻止 Future 完成。见 [SimpleEventsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java#L27-L36) 与 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L203-L208)。

---

## 10. 不确定项

1. **无显式订单状态**：本文的「状态」是从字段与事件推断出的语义，不是源码中的枚举；若调用方需要「已成交/已撤销」状态，需自行从事件推导。
2. **`ResultsHandler` 与 R2 的时序**：从 Disruptor 图看二者并列（阶段四），本文不保证「Future 完成时账户已结算」。
3. **报表结果与 R2 的时序**：报表查询命令被 `GroupingProcessor` 强制放在新组起始位置，理论上能看到上一组已结算后的状态；但同一报表在多个 shard 上的执行顺序由序列屏障保证，本文未逐一验证「所有 R2 都已完成后才执行查询」的严格性。
4. `EVENTS_POOLING` 为 `false` 时 `SharedPool` 实际上不会被用于事件复用；其存在的意义仅在开启池化时体现。
