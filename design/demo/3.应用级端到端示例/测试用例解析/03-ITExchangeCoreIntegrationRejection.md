# ITExchangeCoreIntegrationRejection 解析：IOC / FOK_BUDGET 拒单与事件聚合

> 分析对象：[ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java)
> 目标：说明该测试类如何用 Mockito 捕获 `IEventsHandler` 回调，验证 GTC / IOC / FOK_BUDGET 在「可成交 / 数量不足 / 预算不符」三种情况下的成交序列、拒单量、以及 taker 完成标记。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. `ITExchangeCoreIntegrationRejection` 是抽象基类，含 **28 个 `@Test`**；两个子类各跑一遍，共 56 个用例：
   - `ITExchangeCoreIntegrationRejectionBasic` → `baseBuilder().build()`（等价 `DEFAULT`，Naive 订单簿）；
   - `ITExchangeCoreIntegrationRejectionLatency` → `latencyPerformanceBuilder()`（Direct 订单簿）。
2. 被测对象是 `SimpleEventsProcessor`（[SimpleEventsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java)）：它把 `OrderCommand.matcherEvent` 事件链聚合成 **一条 `TradeEvent`（内含多个 `Trade`）** 和最多 **一条 `RejectEvent`**。
3. 测试用 `MockitoExtension` 注入 `@Mock IEventsHandler`，并用三个 `@Captor` 捕获 `ApiCommandResult / TradeEvent / RejectEvent`；所有 `verify(...)` 都在容器关闭之后执行，因此不存在事件尚未回调的竞态。
4. 三种订单类型的行为：
   - **GTC**：吃掉可成交部分，剩余挂在簿上，**永不产生 reject**（测试注释明确说明）；
   - **IOC**：吃掉可成交部分，剩余立刻 `REJECT(rejectedSize)`；
   - **FOK_BUDGET**：先按预算做全成或全不成判断；不满足则 `REJECT(整个 size)`，**完全不成交**。
5. 预算口径：`FOK_BUDGET` 的 `price` 字段是**预算总额**，由全簿（不受限价约束）自最优价向下计算 `Σ size×price`；BID 要求 `计算值 <= 限定值`，ASK 要求 `计算值 >= 限定值`，相等也算通过。见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L155-L201)。
6. 手续费符号 `SYMBOLSPECFEE_XBT_LTC`（现货）与 `SYMBOLSPECFEE_USD_JPY`（期货）各覆盖一套；`initFeeUsers` 给 4 个用户预置了足够资金，5 条下单命令全部成功，最后由 `totalBalanceReport().isGlobalBalancesAllZero()` 验证账本闭合。

---

## 2. 测试类结构

```java
@ExtendWith(MockitoExtension.class)
public abstract class ITExchangeCoreIntegrationRejection {
    private SimpleEventsProcessor processor;

    @Mock private IEventsHandler handler;
    @Captor private ArgumentCaptor<IEventsHandler.ApiCommandResult> commandResultCaptor;
    @Captor private ArgumentCaptor<IEventsHandler.TradeEvent> tradeEventCaptor;
    @Captor private ArgumentCaptor<IEventsHandler.RejectEvent> rejectEventCaptor;

    @BeforeEach
    public void before() { processor = new SimpleEventsProcessor(handler); }

    public abstract PerformanceConfiguration getPerformanceConfiguration();
}
```

见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L50-L72) 与 [L250-L251](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L250-L251)。

| 子类 | 配置 | 订单簿 |
| --- | --- | --- |
| `ITExchangeCoreIntegrationRejectionBasic` | `baseBuilder().build()` | `OrderBookNaiveImpl` |
| `ITExchangeCoreIntegrationRejectionLatency` | `latencyPerformanceBuilder().build()` | `OrderBookDirectImpl` |

用例矩阵（每个子类各 28 个）：

| 方向 | 订单类型 | 符号 | 无拒单 | 数量拒单 | 预算拒单 |
| --- | --- | --- | --- | --- | --- |
| BID | GTC | margin / exchange | 2 | 2 | — |
| BID | IOC | margin / exchange | 2 | 2 | — |
| BID | FOK_BUDGET | margin / exchange | 2 | 2 | 2 |
| ASK | GTC | margin / exchange | 2 | 2 | — |
| ASK | IOC | margin / exchange | 2 | 2 | — |
| ASK | FOK_BUDGET | margin / exchange | 2 | 2 | 2 |

用例入口见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L76-L248)。

---

## 3. 事件聚合链路

### 3.1 消费者如何拿到事件

测试在容器初始化之后才替换 consumer：

```java
container.initFeeSymbols();
container.initFeeUsers();
container.setConsumer(processor);   // 只有后续 5 条下单命令会进入 processor
```

见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L266-L275)。

`setConsumer` 最终成为 `ExchangeCore.builder().resultsConsumer(...)`，由 E 阶段的 `ResultsHandler` 调用，见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L198-L208)。因此 Mockito 捕获到的 `commandResult` 恰好是 5 条 PLACE。

### 3.2 `SimpleEventsProcessor` 的三段处理

`accept(cmd, seq)` 依次执行（[SimpleEventsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java#L27-L36)）：

1. `sendCommandResult`：按命令类型构造 `ApiCommandResult`。仅 PLACE/MOVE/CANCEL/REDUCE/ADD_USER/BALANCE_ADJUSTMENT/BINARY/ORDER_BOOK 会回调（[L143-L196](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java#L143-L196)）。
2. `sendTradeEvents`：
   - 若首事件是 `REDUCE` → 回调 `reduceEvent`，并要求链上只能有这一个事件（否则抛 `IllegalStateException`）；
   - 否则遍历 `cmd.processMatcherEvents`：`TRADE` 收集成 `List<Trade>`，`REJECT` 生成 `RejectEvent`；
   - **有成交才回调 `tradeEvent`**，有拒绝才回调 `rejectEvent`（两者可同时发生，如 IOC 部分成交 + 剩余被拒）。
3. `sendMarketData`：仅当 `cmd.marketData != null` 时回调；本测试未触发 L2 数据，不会干扰计数。

关键字段：

| 聚合字段 | 来源 |
| --- | --- |
| `TradeEvent.totalVolume` | 所有 `TRADE.size` 求和 |
| `TradeEvent.takeOrderCompleted` | 任一事件 `activeOrderCompleted == true` |
| `Trade.makerOrderId / makerUid / price / volume` | `evt.matchedOrderId / matchedOrderUid / price / size` |
| `Trade.makerOrderCompleted` | `evt.matchedOrderCompleted` |
| `RejectEvent.rejectedVolume` | `REJECT.size` |

事件链由撮合引擎构造，见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L104-L175) 与 `OrderBookEventsHelper`。

---

## 4. 挂单梯子与成交序列

### 4.1 买入场景（测试先挂 4 条 ASK）

| 订单 | 用户 | 价格 | 数量 | 备注 |
| --- | --- | --- | --- | --- |
| 101 | UID_1 | 160,000 | 7 | 先挂 |
| 202 | UID_2 | 159,900 | 10 | 最优价 |
| 303 | UID_3 | 160,000 | 3 | 同价后挂 |
| 304 | UID_3 | 160,500 | 20 | 最差价 |

见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L272-L275)。

买盘 taker 405 的成交顺序（价格优先，同价时间优先）：

```text
202 (159,900 × 10) → 101 (160,000 × 7) → 303 (160,000 × 3) → 304 (160,500 × 20)
```

合计 40 lots。测试逐笔断言 maker 订单号、用户、价格、数量与「maker 已完成」。

### 4.2 卖出场景（测试先挂 4 条 BID）

| 订单 | 用户 | 价格 | 数量 |
| --- | --- | --- | --- |
| 101 | UID_1 | 160,000 | 12 |
| 202 | UID_2 | 159,900 | 1 |
| 303 | UID_3 | 160,000 | 8 |
| 304 | UID_3 | 160,500 | 1 |

见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L365-L368)。

卖盘 taker 405 的成交顺序（价格优先降序）：

```text
304 (160,500 × 1) → 101 (160,000 × 12) → 303 (160,000 × 8) → 202 (159,900 × 1)
```

合计 22 lots。

> 同价 160,000 上 101 在 303 之前成交，验证的是时间优先；两个场景都特意让同一用户（UID_3）持有多笔订单。

---

## 5. 三种拒单原因的执行差异

### 5.1 NO_REJECTION

- taker 数量 = 40（买）/ 22（卖），恰好等于簿上总量。
- 4 笔成交全部完成，`takeOrderCompleted = true`。
- 无 `REJECT`，`verify(handler, never()).rejectEvent(any())`。

### 5.2 REJECTION_BY_SIZE

- taker 数量 = 41（买）/ 23（卖），比可成交量多 1。
- **IOC**：成交 4 笔共 40/22，剩余 1 被拒；`totalVolume` 仍是 40/22，`takeOrderCompleted = false`，`RejectEvent.rejectedVolume = 1`。
- **GTC**：成交 4 笔，剩余 1 挂在簿上；`takeOrderCompleted = false`，**没有** `RejectEvent`（测试第 335/422 行明确跳过 GTC）。
- **FOK_BUDGET**：数量超过全簿流动性 → `checkBudgetToFill` 返回 `Optional.empty()` → `REJECT(size)`，**没有任何 `TRADE`**；`rejectedVolume = size`（41/23）。

FOK 分支见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L155-L175)。

### 5.3 REJECTION_BY_BUDGET（仅 FOK_BUDGET）

买入预算：

```text
price = 160,000×7 + 159,900×10 + 160,000×3 + 160,500×20 = 6,409,000
REJECTION_BY_BUDGET 时 price = 6,408,999
```

卖出预算：

```text
price = 160,500 + 160,000×20 + 159,900 = 3,520,400
REJECTION_BY_BUDGET 时 price = 3,520,401
```

判断逻辑（[OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L173-L201)）：

```java
boolean isBudgetLimitSatisfied(action, calculated, limit) {
    return calculated == limit || (action == BID ^ calculated > limit);
}
```

- BID：`计算值 > 限定值` 视为超预算 → 失败；所以把预算减 1 就必然被拒。
- ASK：`计算值 < 限定值` 视为不满足最低收入 → 失败；所以把预算加 1 就必然被拒。
- 失败时 `REJECT(整个 size)`，不产生任何成交。

这与期货/现货无关，预算计算只使用价格与数量，不含手续费。

---

## 6. 断言清单

每条用例在容器关闭后统一执行：

| 断言 | 含义 |
| --- | --- |
| `verify(handler, times(5)).commandResult(...)` | 恰好 5 条 PLACE 的回执（初始化命令在 consumer 切换前，不计入） |
| `verify(handler, never()).reduceEvent(any())` | 没有撤单/减量 |
| `verify(handler, never/times(1)).tradeEvent(...)` | FOK 预算/数量拒单时为 0，其余为 1 |
| `tradeEvent.getSymbol/getTakerOrderId/getTakerUid/getTakerAction` | taker 基本信息 |
| `tradeEvent.getTotalVolume()` | 40（买）/ 22（卖） |
| `tradeEvent.isTakeOrderCompleted()` | 仅 NO_REJECTION 为 true |
| `trades.size()` 与逐笔字段 | 价格-时间优先的成交序列 |
| `rejectEvent.getRejectedVolume()` | IOC 为 1；FOK 为整个 size |
| `totalBalanceReport().isGlobalBalancesAllZero()` | 账本闭合（含手续费、调整项；期货还会校验 OI long==short） |

见 [ITExchangeCoreIntegrationRejection.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L285-L345)（买入）与 [L372-L432](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L372-L432)（卖出）。

---

## 7. 资金与风险层

- `initFeeUsers()` 为 UID_1..4 各预置：USD 1,000,000、JPY 10,000,000、XBT 100,000,000、LTC 100,000,000,000，见 [ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L173-L193)。
- 现货场景：ASK maker 冻结 `size×baseScaleK`（最大 23 lots = 23,000,000 XBT），BID taker 冻结含 takerFee 的 LTC，均远小于预置资金。
- 期货场景：BID 40 lots 需 200,000 JPY 保证金、ASK 22 lots 需 132,000 JPY，均小于 10,000,000。
- FOK_BUDGET 的 BID 在风控层要求 `reserveBidPrice == price`，测试在 283 行保证；GTC/IOC 只要求 `reserveBidPrice >= price`。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L452-L472)。

---

## 8. 注意点与不确定项

1. **consumer 的安装时机**是「5 条 commandResult」成立的前提；若提前安装，`ADD_USER` 与 `BALANCE_ADJUSTMENT` 也会回调。
2. `SimpleEventsProcessor.accept` 内部 `try/catch` 会吞掉异常并只打日志（[L28-L36](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/SimpleEventsProcessor.java#L28-L36)），因此回调里若抛异常，测试不会直接失败；本类用的是 Mockito mock，不受影响。
3. GTC + REJECTION_BY_SIZE 会在簿上留下 1 lot，并把 taker 标记为未完成；测试不检查该残留订单，容器随后被关闭。
4. `verify(handler, ...)` 位于 `try-with-resources` 之外，必须等 `close()`（`shutdown`）完成后才校验，避免事件回调未完成。
5. 类注释中的 `TODO count/verify number of commands and events`（[L259](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java#L259)）说明事件数量校验仍是作者预留项。
6. 预算公式中 `calculated` 只用 `price × size`，与 `quoteScaleK` 无关；真正冻结金额时才乘 `quoteScaleK`。若后续阅读 `RiskEngine` 的 `calculateAmountBidTakerFeeForBudget`，注意两者口径不同。
