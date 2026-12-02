# 阶段五：Matching Engine 撮合算法

> 目标：说明撮合路由、订单类型分支、价格-时间优先的撮合主循环、预算型 FOK 的计算方式，以及撤单/减量/改价的处理。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. 撮合入口是 `MatchingEngineRouter.processOrder`，先按 `symbol & shardMask` 选择分片，再调用 `IOrderBook.processCommand` → `orderBook.newOrder/cancelOrder/reduceOrder/moveOrder`。见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L271)。
2. `OrderBookDirectImpl` 实际支持三种订单类型：**GTC、IOC、FOK_BUDGET**；`IOC_BUDGET` 与 `FOK`（价格版）在 `newOrder` 的 `switch` 中走 `default` 分支，直接挂 `REJECT` 事件。见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L104-L121)。
3. 核心算法是 `tryMatchInstantly`：**从对手方最优价开始，沿链表逐个 maker 订单撮合**（价格优先 + 同价时间优先），每笔成交生成一个 `MatcherTradeEvent` 并串成链。见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L222-L336)。
4. `OrderBookNaiveImpl` 用 `TreeMap` + `LinkedHashMap` 实现同样的语义，作为可读性与正确性参照。见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L219-L300)。

---

## 2. 路由与分片

```java
public void processOrder(long seq, OrderCommand cmd) {
    ...
    if (MOVE/CANCEL/PLACE/REDUCE/ORDER_BOOK_REQUEST) {
        if (symbolForThisHandler(cmd.symbol)) processMatchingCommand(cmd);
    } else if (BINARY_DATA_QUERY || BINARY_DATA_COMMAND) {
        ...
    } else if (RESET) { orderBooks.clear(); ... }
    else if (NOP) { ... }
    else if (PERSIST_STATE_MATCHING) { serializationProcessor.storeData(...); }
}

private boolean symbolForThisHandler(final long symbol) {
    return (shardMask == 0) || ((symbol & shardMask) == shardId);
}
```

见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L235)。

- `shardMask = numShards - 1`，且要求 `numShards` 是 2 的幂（构造器校验 `Long.bitCount(numShards) != 1` 则抛异常）。
- 同一个 `OrderCommand` 会被**所有** ME 处理器看到，但只有 `symbolForThisHandler` 命中的那一个执行撮合。
- `processMatchingCommand` 取 `orderBooks.get(cmd.symbol)`，不存在则 `MATCHING_INVALID_ORDER_BOOK_ID`。见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L253-L271)。

---

## 3. 订单簿命令分派

`IOrderBook.processCommand`（[IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210)）：

| 命令 | 行为 |
|---|---|
| `MOVE_ORDER` | `orderBook.moveOrder(cmd)` |
| `CANCEL_ORDER` | `orderBook.cancelOrder(cmd)` |
| `REDUCE_ORDER` | `orderBook.reduceOrder(cmd)` |
| `PLACE_ORDER` | 若 `resultCode == VALID_FOR_MATCHING_ENGINE` → `newOrder` 并返回 `SUCCESS`；否则原样返回 `resultCode` |
| `ORDER_BOOK_REQUEST` | 生成 L2 快照并返回 `SUCCESS` |
| 其他 | `MATCHING_UNSUPPORTED_COMMAND` |

注意：`PLACE_ORDER` 的 `resultCode` 由 R1 预风控写入（见阶段二），这是「风控拒绝单不会进入撮合」的闸门。

---

## 4. 新单撮合

### 4.1 GTC

```java
private void newOrderPlaceGtc(OrderCommand cmd) {
    long size = cmd.size;
    long filledSize = tryMatchInstantly(cmd, cmd);   // 先尝试吃对手盘
    if (filledSize == size) return;                  // 完全成交，不挂单

    long orderId = cmd.orderId;
    if (orderIdIndex.get(orderId) != null) {         // 重复 orderId
        eventsHelper.attachRejectEvent(cmd, size - filledSize);
        return;
    }
    DirectOrder orderRecord = objectsPool.get(DIRECT_ORDER, DirectOrder::new);
    // 填充 orderId/price/size/reserveBidPrice/action/uid/timestamp/filled
    orderIdIndex.put(orderId, orderRecord);
    insertOrder(orderRecord, null);                  // 剩余量挂单
}
```

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L124-L159)。

要点：
- **先撮合后挂单**：市价可成交部分先成交；剩余量才进入订单簿。
- **重复 orderId**：允许成交，但不允许挂单，未成交部分 `REJECT`。
- `filled` 字段记录在 `DirectOrder` 上，便于后续减量/改价时计算剩余量。

### 4.2 IOC

```java
long filledSize = tryMatchInstantly(cmd, cmd);
long rejectedSize = cmd.size - filledSize;
if (rejectedSize != 0) eventsHelper.attachRejectEvent(cmd, rejectedSize);
```

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L161-L171)。

IOC 不挂单；未成交部分以 `REJECT` 事件返回，R2 据此释放冻结。

### 4.3 FOK_BUDGET（预算型 FOK）

```java
long budget = checkBudgetToFill(cmd.action, cmd.size);
if (isBudgetLimitSatisfied(cmd.action, budget, cmd.price)) {
    tryMatchInstantly(cmd, cmd);
} else {
    eventsHelper.attachRejectEvent(cmd, cmd.size);
}
```

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L173-L219)。

`checkBudgetToFill` 沿订单簿计算「吃满 `size` 所需/所得的报价币总额」：

- 从 `bestAskOrder`（BID）或 `bestBidOrder`（ASK）开始；
- 每个价格档位直接用 `bucket.volume` 累加，跳过桶内逐笔；
- 通过 `bucket.tail.prev` 跳到下一个价格档位；
- 若流动性不足返回 `Long.MAX_VALUE`。

`isBudgetLimitSatisfied`：

```java
return calculated != Long.MAX_VALUE
        && (calculated == limit || (orderAction == OrderAction.BID ^ calculated > limit));
```

即：BID 要求 `calculated <= limit`（预算上限），ASK 要求 `calculated >= limit`（最低收入）。

> 语义说明：`FOK_BUDGET` 把 `cmd.price` 当作「报价币预算/下限」使用，而不是单价。这是与普通限价单不同的字段复用，阅读时需特别注意。

---

## 5. 核心撮合循环 `tryMatchInstantly`

源码：[OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L222-L336)。

### 5.1 步骤

1. **确定方向与价格上限**
   - BID taker：maker = `bestAskOrder`；若无或 `maker.price > limitPrice` → 直接返回。
   - ASK taker：maker = `bestBidOrder`；若无或 `maker.price < limitPrice` → 直接返回。
   - 特例：`FOK_BUDGET` 的 ASK taker 把 `limitPrice` 设为 `0`（等价于不限价的市场卖）。
2. **剩余量**：`remainingSize = taker.size - taker.filled`。
3. **逐笔撮合**（`do/while`）：
   - `tradeSize = min(remainingSize, maker.size - maker.filled)`；
   - 更新 maker：`maker.filled += tradeSize`、`maker.parent.volume -= tradeSize`、`remainingSize -= tradeSize`；
   - `makerCompleted = maker.size == maker.filled`，完成则 `parent.numOrders--`；
   - `eventsHelper.sendTradeEvent(maker, makerCompleted, remainingSize == 0, tradeSize, bidderHoldPrice)` 生成事件并串到 `triggerCmd.matcherEvent` 链；
   - 若 maker 未完全成交 → `break`（只能吃到该价位的一部分，撮合结束）；
   - maker 完全成交 → 从 `orderIdIndex` 移除、归还对象池；
     - 若 maker 是当前价格桶的 `tail` → 从 ART 删除该价格档位并归还 `Bucket`，同时把 `priceBucketTail` 移到下一个档位尾部；
   - `makerOrder = makerOrder.prev`（向更差价格方向前进）。
4. **循环条件**：`maker != null && remainingSize > 0 && (BID ? maker.price <= limit : maker.price >= limit)`。
5. **收尾**：
   - `if (makerOrder != null) makerOrder.next = null;` —— 截断已成交部分的链引用；
   - 更新 `bestAskOrder` / `bestBidOrder` 为新的链头；
   - 返回 `taker.size - remainingSize`。

### 5.2 价格-时间优先如何体现

- **价格优先**：从 `bestAskOrder/bestBidOrder` 出发，沿 `prev` 方向即「从最优价到更差价」。
- **时间优先**：同一价格档位内，最早进入的订单位于链的前端，先被撮合；新单通过 `insertOrder` 追加到桶的 `tail` 端。
- 依据：`insertOrder` 对已有桶的处理（[OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L485-L562)），以及 `OrdersSpliterator` 沿 `prev` 遍历（[OrdersSpliterator.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrdersSpliterator.java#L29-L37)）。

### 5.3 复杂度

- 理想 O(1) 命中最优价；最坏 O(k)（k 为被吃的订单数）。
- 删除价格档位为 ART 删除，O(log key 长度)。
- 无额外分配：`DirectOrder`/`Bucket` 复用对象池，事件对象在非池化模式下按事件数分配。

---

## 6. 撤单 / 减量 / 改价

### 6.1 撤单 `cancelOrder`

```java
DirectOrder order = orderIdIndex.get(cmd.orderId);
if (order == null || order.uid != cmd.uid) return MATCHING_UNKNOWN_ORDER_ID;
orderIdIndex.remove(cmd.orderId);
objectsPool.put(DIRECT_ORDER, order);
Bucket freeBucket = removeOrder(order);
if (freeBucket != null) objectsPool.put(DIRECT_BUCKET, freeBucket);
cmd.action = order.getAction();
cmd.matcherEvent = eventsHelper.sendReduceEvent(order, order.size - order.filled, true);
return SUCCESS;
```

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L338-L360)。

- **归属校验**：`order.uid == cmd.uid`，否则视为未知订单。
- 生成单个 `REDUCE` 事件（`activeOrderCompleted = true`），R2 据此释放冻结。

### 6.2 减量 `reduceOrder`

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L362-L401)。

- `reduceSize <= 0` → `MATCHING_REDUCE_FAILED_WRONG_SIZE`。
- `reduceBy = min(remainingSize, requestedReduceSize)`；若减到 0 则等同撤单（移除索引与链表），否则只减 `order.size` 和 `bucket.volume`。
- 生成 `REDUCE` 事件，`completed` 表示是否整单移除。

### 6.3 改价 `moveOrder`

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L403-L443)。

1. 按 `orderId + uid` 定位，否则 `MATCHING_UNKNOWN_ORDER_ID`。
2. 现货买单的 reserve 校验：`symbolSpec.type == CURRENCY_EXCHANGE_PAIR && action == BID && newPrice > reserveBidPrice` → `MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT`。
3. 先从订单簿移除（保留 `freeBucket` 复用）。
4. 更新 `price`，以 taker 身份 `tryMatchInstantly`。
5. 若全部成交 → 从索引移除并归还对象池；否则更新 `filled` 后重新 `insertOrder`。

---

## 7. Naive 实现对照

`OrderBookNaiveImpl`（[OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L219-L300)）：

- 用 `subtreeForMatching(action, price)` 取 `TreeMap.headMap(price, true)` 作为可成交价格集合；
- 每个 `OrdersBucketNaive.match(...)` 在 `LinkedHashMap` 中按插入顺序撮合；
- 返回 `MatcherResult`（事件头/尾、成交量、待删除订单 id）；
- 主循环把各桶事件链拼接、从 `idMap` 删除完全成交订单。

语义与 Direct 实现一致，但实现更直观，适合作为交叉验证基准。

---

## 8. 事件生成

`OrderBookEventsHelper`（[OrderBookEventsHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookEventsHelper.java#L44-L119)）：

| 方法 | 事件类型 | 关键字段 |
|---|---|---|
| `sendTradeEvent(maker, makerCompleted, takerCompleted, size, bidderHoldPrice)` | `TRADE` | `matchedOrderId/Uid`、`price`（maker 价）、`size`、`bidderHoldPrice` |
| `sendReduceEvent(order, reduceSize, completed)` | `REDUCE` | `price`、`size`（减量）、`bidderHoldPrice` |
| `attachRejectEvent(cmd, rejectedSize)` | `REJECT` | `price`、`size`（未成交量）、`bidderHoldPrice` |

- `TRADE`/`REDUCE` 由撮合过程**顺序追加**到 `triggerCmd.matcherEvent` 链。
- `REJECT` 采用**头插**：`event.nextEvent = cmd.matcherEvent; cmd.matcherEvent = event;`，因此 REJECT 总在链首。见 [OrderBookEventsHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookEventsHelper.java#L114-L118)。
- `bidderHoldPrice` 用于 R2 计算买单冻结价的差额释放（见阶段六）。

---

## 9. 线程模型与并发安全

- 撮合只在对应 ME shard 线程执行；`OrderBookDirectImpl` 无锁。
- `tryMatchInstantly` 的 `triggerCmd.matcherEvent` 是**单线程写入**；跨线程读取（R2/Results）依赖 Disruptor 屏障。
- `ObjectsPool` 为 shard 级、单线程访问；不要跨 shard 共享。
- 订单簿内部 `bestAskOrder/bestBidOrder` 是普通字段，无 `volatile`，正确性依赖单线程 + 屏障。

---

## 10. 不确定项 / 限制

1. `OrderType` 中声明了 `IOC_BUDGET`、`FOK`，但 `newOrder` 未实现，会走 `default` 分支直接 `REJECT`。见 [OrderType.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/OrderType.java#L21-L55)。
2. `DirectOrder` 字段注释「next 指向撮合方向 / price grows for asks」与实际链表操作方向存在表述歧义；本文按实际代码行为（`tryMatchInstantly` 沿 `prev` 前进）描述。
3. `FOK_BUDGET` 对 `cmd.price` 的复用（BID 作为预算上限、ASK 作为最低收入）未在类型系统中显式表达，属于隐式约定。
4. `tryMatchInstantly` 依赖 `FOK_BUDGET` 的 `limitPrice=0` 特例实现「不限价市场卖」；该路径的边界（极低价格、零价订单）未见显式校验。
