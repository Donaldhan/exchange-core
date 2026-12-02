# 阶段三：OrderBook 数据结构

> 目标：剖析 `IOrderBook` 的契约，以及两种实现的内部数据结构、索引、链表维护方式与访问复杂度。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. `IOrderBook` 定义统一的订单簿契约（下单、撤单、减量、改价、L2 快照、序列化、遍历），并通过静态工厂 `IOrderBook.create` 支持两种实现。见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L33-L250)。
2. 两种实现：
   - `OrderBookNaiveImpl`：`TreeMap<price, OrdersBucketNaive>` + 每价格桶内 `LinkedHashMap<orderId, Order>`，简单、易验证、便于测试。
   - `OrderBookDirectImpl`：**价格档位用自适应基数树（ART）**，**订单链用侵入式双向链表**，`orderIdIndex` 也是 ART；追求低 GC、低延迟。
3. 默认配置使用 Naive（`PerformanceConfiguration.baseBuilder`），延迟/吞吐配置使用 Direct。见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L162)。
4. `DirectOrder` 与 `Bucket` 从 `ObjectsPool` 复用，降低 GC 压力。

---

## 2. 接口契约：`IOrderBook`

| 方法 | 语义 |
|---|---|
| `newOrder(OrderCommand)` | 新单：能撮合则撮合，剩余量按 GTC 挂单 / IOC 拒绝 / FOK_BUDGET 视预算而定 |
| `cancelOrder(OrderCommand)` | 全撤，回填 `cmd.action`，返回 `MATCHING_UNKNOWN_ORDER_ID` 或 `SUCCESS` |
| `reduceOrder(OrderCommand)` | 减量，回填 `cmd.action` |
| `moveOrder(OrderCommand)` | 改价，内部重新撮合或重挂 |
| `getOrdersNum` / `getTotalOrdersVolume` | 测试用聚合 |
| `getOrderById` | 测试用查询 |
| `validateInternalState` | 反序列化/测试用一致性校验 |
| `findUserOrders(uid)` | 慢查询，产生垃圾，注释明确说明 |
| `askOrdersStream` / `bidOrdersStream` | 订单流 |
| `getL2MarketDataSnapshot(size)` | 生成 L2 快照（默认方法，基于 `fillAsks/fillBids`） |
| `stateHash()` | 与实现无关的状态哈希（默认方法：ask/bid 流 + symbolSpec） |
| `writeMarshallable` | 快照序列化 |

见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L33-L180)。

### 2.1 静态分派与工厂

- `IOrderBook.processCommand(orderBook, cmd)` 根据 `OrderCommandType` 分派到具体方法；仅 `PLACE_ORDER` 会检查 `resultCode == VALID_FOR_MATCHING_ENGINE`。见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210)。
- `IOrderBook.create(BytesIn, ...)` 根据 `OrderBookImplType` 反序列化出 Naive/Direct。见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L212-L221)。
- `OrderBookFactory` 是函数式接口，配置项 `orderBookFactory` 决定实例化哪一个。见 [IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L223-L227)。

---

## 3. Naive 实现

### 3.1 结构

```java
NavigableMap<Long, OrdersBucketNaive> askBuckets;  // TreeMap 升序
NavigableMap<Long, OrdersBucketNaive> bidBuckets;  // TreeMap 降序（reverseOrder）
LongObjectHashMap<Order> idMap;                    // orderId -> Order
```

见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L36-L41)。

`OrdersBucketNaive`：

```java
long price;
LinkedHashMap<Long, Order> entries;  // 插入顺序 = 时间优先
long totalVolume;
```

见 [OrdersBucketNaive.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrdersBucketNaive.java#L37-L51)。

### 3.2 撮合选择

`subtreeForMatching(action, price)` 使用 `headMap(price, true)` 取得可成交的最优价格区间：
- 新 ASK 撮合 `bidBuckets.headMap(price, true)`；
- 新 BID 撮合 `askBuckets.headMap(price, true)`。

见 [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L203-L206)。

### 3.3 特点与代价

- 每个价格一个 `OrdersBucketNaive`，桶内 `LinkedHashMap` 保留时间优先。
- 撮合时逐桶 `match`，完成后把 `ordersToRemove` 从 `idMap` 删除。见 [OrdersBucketNaive.java `match`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrdersBucketNaive.java#L98-L146)。
- 存在较多样本对象与装箱（`Long`），适合测试/基准对照，不适合极低延迟。

---

## 4. Direct 实现（核心数据结构）

### 4.1 字段

```java
LongAdaptiveRadixTreeMap<Bucket> askPriceBuckets;
LongAdaptiveRadixTreeMap<Bucket> bidPriceBuckets;
LongAdaptiveRadixTreeMap<DirectOrder> orderIdIndex;
DirectOrder bestAskOrder;   // 最优卖单（链头）
DirectOrder bestBidOrder;   // 最优买单（链头）
ObjectsPool objectsPool;
OrderBookEventsHelper eventsHelper;
```

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L46-L80)。

`DirectOrder`（侵入式链表节点）：

```java
long orderId, price, size, filled, reserveBidPrice;
OrderAction action;
long uid, timestamp;

Bucket parent;       // 所属价格桶
DirectOrder prev;    // 撮合/遍历方向：指向更差价格、同价更晚挂入的订单
DirectOrder next;    // 反向指针：指向更优价格、同价更早挂入的订单（用于删除与链截断）
```

见 [OrderBookDirectImpl.java `DirectOrder`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L803-L917)。

`Bucket`：

```java
long volume;      // 该价格档位剩余总量
int numOrders;    // 该价格档位订单数
DirectOrder tail; // 该价格档位最后一个订单（队尾）
```

见 [OrderBookDirectImpl.java `Bucket`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L919-L924)。

### 4.2 全局结构图

```
orderIdIndex: ART(orderId -> DirectOrder)

ask 链（价格从低到高；best 为最低卖价、同价最早挂入）
  [bestAskOrder] --prev--> [同价更晚] --prev--> ... --prev--> [tail]
                                                        │
                                                        └─ prev --> [下一个更差价格档位头部] ...
  next 指向相反方向（朝向更优价格 / 更早挂入）

bid 链（与 ask 对称；best 为最高买价）
  [bestBidOrder] --prev--> ... --prev--> [tail]
```

说明（按实际代码行为）：
- `tryMatchInstantly` 与 `OrdersSpliterator` 均沿 **`prev`** 前进，因此 `prev` 是「撮合/遍历方向」：跨价格从最优到更差，同价内从早到晚。
- `next` 是反向引用，用于 O(1) 删除、更新 best 指针，以及撮合结束时 `maker.next = null` 截断已成交链。
- `Bucket.tail` 是该价格档位最后挂入（优先级最低）的订单；`tail.prev` 指向下一个更差价格档位的头部。
- 全局 `bestAskOrder` / `bestBidOrder` 是整个订单簿的链头，跨价格档位。
- 源码字段注释（[DirectOrder 字段](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L831-L839)）对 `next/prev` 的文字描述与上述实际行为存在表述歧义，以调用点代码为准。

### 4.3 插入 `insertOrder`

两条路径（[OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L485-L562)）：

1. **价格桶已存在**：更新 `volume`、`numOrders`，把新订单设为新的 `bucket.tail`（`order.next = 旧 tail`），维护 `next/prev`。
2. **价格桶不存在**：新建/复用 `Bucket`，插入 ART，然后找「相邻更低档位」（ASK 用 `getLowerValue`，BID 用 `getHigherValue`）把新档位链接进全局链；若无相邻档位则更新 `bestAskOrder/bestBidOrder`。

`freeBucket` 参数允许复用被删除的桶对象，减少对象池往返。

### 4.4 删除 `removeOrder`

见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L446-L482)：

- 扣减 `bucket.volume`、`bucket.numOrders`。
- 若删除的是桶尾 `bucket.tail`：
  - 且 `order.next == null || order.next.parent != bucket` → 该价格档位已空，从 ART 移除桶并返回 `bucketRemoved` 供复用；
  - 否则把 `bucket.tail` 前移。
- 更新前后邻居 `next/prev`。
- 若删除的是 `bestAskOrder/bestBidOrder`，把 best 指针前移。

### 4.5 L2 快照

- ASK：`askPriceBuckets.forEach` 升序填充；
- BID：`bidPriceBuckets.forEachDesc` 降序填充。

见 [OrderBookDirectImpl.java `fillAsks/fillBids`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L758-L778)。
快照容器 `L2MarketData` 预分配数组，`L2_SIZE = 32`。见 [L2MarketData.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/L2MarketData.java#L28-L68)。

### 4.6 序列化与遍历

- `writeMarshallable` 写实现类型、symbolSpec、订单数量，然后按 ask/bid 链顺序写每个 `DirectOrder`。见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L790-L797)。
- 反序列化时 `insertOrder(order, null)` 重建结构，并填充 `orderIdIndex`。见 [OrderBookDirectImpl.java 构造器](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L82-L101)。
- 遍历使用 `OrdersSpliterator`，沿 `prev` 方向。见 [OrdersSpliterator.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrdersSpliterator.java#L24-L53)。

### 4.7 一致性校验

`validateInternalState()` 与 `validateChain()` 校验：链方向、桶 volume/numOrders 与链上订单求和一致、`bucket.tail` 正确、ART 与链一一对应、orderIdIndex 与链一一对应。见 [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L585-L696)。

---

## 5. 复杂度与设计取舍

| 操作 | Naive | Direct |
|---|---|---|
| 按 orderId 查 | `LongObjectHashMap` O(1) 均摊 | ART O(log key 长度)，无装箱 |
| 找最优价 | `TreeMap` 首节点 O(log n) | `bestAskOrder/bestBidOrder` O(1) |
| 撮合逐笔 | 桶内 `LinkedHashMap` 遍历 | 侵入式链表 `prev` 遍历 |
| 删除中间订单 | `LinkedHashMap` O(1) | 链表 O(1)（已知节点） |
| 内存/GC | 对象多、装箱多 | 对象池 + 基本类型，GC 低 |

对应源码：`ObjectsPool` 配置见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L110-L118)。

---

## 6. 线程模型与并发安全

- 每个 `IOrderBook` 实例只属于一个 `MatchingEngineRouter` shard，只被该 shard 的 ME 线程访问（阶段四详述）。
- `OrderBookDirectImpl` 内部**没有任何锁或原子变量**，依赖「单线程独占 + Disruptor 序列屏障」保证可见性。
- `ObjectsPool` 是 shard 级对象池，同样单线程访问（`MatchingEngineRouter` 构造函数中创建）。
- `OrderBookEventsHelper` 在非池化模式下 `new MatcherTradeEvent()`（`EVENTS_POOLING=false`），因此事件对象跨线程传递时不存在复用竞争。见 [OrderBookEventsHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookEventsHelper.java#L186-L199) 与 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L69)。

---

## 7. 不确定项

1. `LongAdaptiveRadixTreeMap` 的迭代顺序（升序/降序、`getLowerValue/getHigherValue` 的精确语义）来自外部 `collections` 依赖，本仓库无源码；本文依据调用方式推断其行为为有序映射。
2. Direct 实现中 `bestAskOrder` 的 `next` 在撮合结束时被置 `null`（[tryMatchInstantly](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L319-L322)），该操作同时承担「截断已成交链」与「维护 best 指针」两个职责；其边界正确性由 `validateInternalState` 与测试保证，本文不做额外证明。
