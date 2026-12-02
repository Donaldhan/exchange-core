在 Exchange Core 中，`OrderBookDirectImpl` 和 `OrderBookNaiveImpl` 都是订单簿（Order Book）的实现，负责维护买卖盘、订单插入、撤单、改单和撮合。

**最核心的区别是：**`Direct`**&#x20;面向生产级撮合性能，**`Naive`**&#x20;更偏向简单、直观的参考实现，便于理解和验证撮合逻辑。**

可以先这样理解：

- `OrderBookNaiveImpl`：优先考虑逻辑清晰，方便理解订单簿如何工作。
- `OrderBookDirectImpl`：优先考虑执行效率，尽量减少对象操作和额外开销。

但要注意，不能简单认为 Naive 是错误实现或只能用于测试。它们都是订单簿实现，具体使用场景还要结合 Exchange Core 的工厂配置和测试代码确认。

结合当前 GitHub `master` 分支源码，二者的差异不只是数据结构不同，还包括订单对象组织方式、撮合遍历方式、内存管理，以及部分订单类型的支持情况。

## **1. 核心区别对比**

| 对比维度  | OrderBookNaiveImpl            | OrderBookDirectImpl                        |
| ----- | ----------------------------- | ------------------------------------------ |
| 设计目标  | 简单、易理解                        | 高性能、低延迟                                    |
| 价格索引  | `TreeMap`                     | `LongAdaptiveRadixTreeMap`                 |
| 订单索引  | `UuidObjectHashtable`         | `LongAdaptiveRadixTreeMap`                 |
| 价格档位  | `OrdersBucketNaive`           | `Bucket`                                   |
| 同价格订单 | Bucket 内部管理                   | 双向链表                                       |
| 最优买卖价 | 从有序价格结构获取                     | `bestBidOrder` / `bestAskOrder` 直接引用       |
| 对象管理  | 普通对象管理                        | `ObjectsPool` 对象池                          |
| 订单类型  | 当前源码支持 GTC、IOC、FOK、FOK_BUDGET | 当前源码的 `newOrder()` 分支支持 GTC、IOC、FOK_BUDGET |
| 可读性   | 相对简单                          | 指针维护和状态更新更复杂                               |

来源：[OrderBookNaiveImpl.java](https://github.com/exchange-core/exchange-core/blob/master/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java?utm_source=chatgpt.com)、[OrderBookDirectImpl.java](https://github.com/exchange-core/exchange-core/blob/master/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **2. 数据结构有什么区别？**

这是最值得深入理解的地方。

### **2.1 Naive：TreeMap + Bucket**

核心字段：

```
private final NavigableMap<Long, OrdersBucketNaive> askBuckets;
private final NavigableMap<Long, OrdersBucketNaive> bidBuckets;

private final UuidObjectHashtable<Order> idMap;
```

初始化：

```
this.askBuckets = new TreeMap<>();
this.bidBuckets = new TreeMap<>(Collections.reverseOrder());
```

可以理解成：

**OrderBookNaiveImpl**

**askBuckets**

TreeMap 升序

**30000**

订单 A、订单 B

**30100**

订单 C

**30200**

订单 D

**bidBuckets**

TreeMap 降序

**29900**

订单 E、订单 F

**29800**

订单 G

**29700**

订单 H

每个价格对应一个 OrdersBucketNaive，桶内维护同价位订单。

例如：

```
ASK
30000 -> [A, B]
30100 -> [C]
30200 -> [D]
```

TreeMap 负责价格排序，`OrdersBucketNaive` 负责同一价格下的订单管理。

这是一种比较直观的实现。

### **2.2 Direct：RadixTree + 双向链表**

核心字段：

```
private final LongAdaptiveRadixTreeMap<Bucket> askPriceBuckets;
private final LongAdaptiveRadixTreeMap<Bucket> bidPriceBuckets;

private final LongAdaptiveRadixTreeMap<DirectOrder> orderIdIndex;

private DirectOrder bestAskOrder = null;
private DirectOrder bestBidOrder = null;
```

订单对象：

```
public static final class DirectOrder implements IOrder {

    long orderId;
    long price;
    long size;
    long filled;

    Bucket parent;

    DirectOrder next;
    DirectOrder prev;
}
```

同一价格档位下的订单通过 `prev` 和 `next` 连接。

**OrderBookDirectImpl**

**价格索引：RadixTree**

**30000**

Bucket A

**30100**

Bucket B

**30000 价格档位：订单链表**

Order A

FIFO 1

Order B

FIFO 2

Order C

FIFO 3

每个订单持有前后节点引用，桶维护 tail 和聚合数量。

bestAskOrder

直接定位最优卖单

bestBidOrder

直接定位最优买单

这里有两个重要优化：

**第一，直接维护最优订单引用。**

```
private DirectOrder bestAskOrder;
private DirectOrder bestBidOrder;
```

撮合时不必每次都从价格索引中重新查找最优档位。

**第二，订单链表便于撮合遍历。**

撮合时：

```
makerOrder = bestAskOrder;
```

然后沿着订单链表寻找可以成交的 Maker 订单。

这样可以减少价格档位与订单之间反复查找的开销。

## **3. 撮合流程有什么区别？**

假设订单簿：

```
ASK:
100 @ 30000
200 @ 30100

BID:
```

新订单：

```
BID 250 @ 30100
```

撮合过程：

| 成交顺序 | Maker 价格 | 成交数量 | 剩余数量 |
| ---- | -------- | ---- | ---- |
| 1    | 30000    | 100  | 150  |
| 2    | 30100    | 150  | 0    |

两种实现都遵循价格优先、同价格时间优先。

区别在于遍历方式：

- Naive：从 `TreeMap` 找到可匹配的价格档位，再通过 `OrdersBucketNaive` 遍历订单。
- Direct：从 `bestAskOrder` 开始，通过订单链表直接遍历 Maker 订单，必要时跨越价格档位。

所以 Direct 的主要优化方向是减少撮合热路径中的查找和对象操作。

## **4. 结合你刚才研究的改单风险限制**

你前面分析的：

```
When A client Bob could not move a price to 18501
of the order 203
due to MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT
```

正好可以对比两个实现。

**Direct：**

```
if (symbolSpec.type == SymbolType.CURRENCY_EXCHANGE_PAIR
        && orderToMove.action == OrderAction.BID
        && cmd.price > orderToMove.reserveBidPrice) {

    return CommandResultCode.MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT;
}
```

**Naive：**

```
final CommandResultCode priceCheck =
        IOrderBook.validateMovePrice(symbolSpec, order, cmd.price);

if (priceCheck != CommandResultCode.SUCCESS) {
    return priceCheck;
}
```

Naive 把检查委托给 `IOrderBook.validateMovePrice()`，Direct 在 `moveOrder()` 中直接检查。

两者的业务约束是一致的，但实现位置不同。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



## **5. 为什么需要两个实现？**

可以从工程设计角度理解：

| 目的       | Naive | Direct |
| -------- | ----- | ------ |
| 验证撮合业务规则 | 适合    | 适合     |
| 研究撮合逻辑   | 更容易   | 相对复杂   |
| 性能基准测试   | 可作为对照 | 重点优化对象 |
| 生产级低延迟   | 非主要目标 | 主要目标   |

Exchange Core 的 README 也明确将其描述为两种订单簿实现：简单实现 Naive 和性能实现 Direct。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **6. 建议你按这个顺序读源码**

你现在正在研究风控和撮合，我建议不要同时逐行读完两个类，而是先读 Naive 理解业务，再读 Direct 理解性能优化。 
```
| 顺序 | 方法                                        | 重点               |
| -- | ----------------------------------------- | ---------------- |
| 1  | `OrderBookNaiveImpl.newOrder()`           | 新订单如何处理          |
| 2  | `OrderBookNaiveImpl.tryMatchInstantly()`  | 撮合核心算法           |
| 3  | `OrdersBucketNaive`                       | 同价格订单如何维护        |
| 4  | `OrderBookDirectImpl.newOrder()`          | 对照 Direct 的订单入口  |
| 5  | `OrderBookDirectImpl.tryMatchInstantly()` | 链表撮合             |
| 6  | `OrderBookDirectImpl.insertOrder()`       | 订单插入与链表维护        |
| 7  | `OrderBookDirectImpl.removeOrder()`       | 订单删除与最优订单更新      |
| 8  | 两者的 `moveOrder()`                         | 对比改单、重新撮合及风险价格检查 |
```
**特别建议：重点研究&#x20;**`tryMatchInstantly()`**。** 这是订单簿最核心的热路径。理解它之后，你就能进一步理解为什么 Direct 要使用 RadixTree、链表、最优订单引用和对象池，而不是简单地使用 TreeMap。

另外，当前 `master` 的 Naive 和 Direct 在订单类型支持上并不完全相同，不要仅凭 `IOrderBook` 接口就认为两者所有行为都完全等价；如果要验证功能一致性，应结合对应版本的测试和配置。