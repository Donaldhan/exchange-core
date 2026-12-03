`OrderBookBaseTest#shouldAddGtcOrders` 是一个非常基础、但很重要的订单簿测试。

它主要验证三件事：

1. GTC 限价单在不满足成交条件时，能否正确进入订单簿。
2. 新订单插入后，价格档位是否按照价格优先原则排列。
3. 同一价格档位的订单数量、总挂单量是否正确更新。

它**不测试撮合成交**，而是专门测试 GTC 订单的挂簿行为。

我结合当前仓库 `OrderBookBaseTest.java` 的源码来解释。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **1. 先理解测试初始化：before()**

有个重要细节：执行 `shouldAddGtcOrders()` 之前，JUnit 会先执行 `@BeforeEach` 的 `before()` 方法。

所以这个测试并不是从一个空订单簿开始的。

首先创建订单簿：

```
@BeforeEach
public void before() {
    orderBook = createNewOrderBook();
    orderBook.validateInternalState();
    // ...
}
```

然后初始化一批 GTC 订单。

### **初始化卖单 ASK**

```
processAndValidate(
    OrderCommand.newOrder(GTC, 1L, UID_1, 81600L, 0L, 100L, ASK),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 2L, UID_1, 81599L, 0L, 50L, ASK),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 3L, UID_1, 81599L, 0L, 25L, ASK),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 8L, UID_1, 201000L, 0L, 28L, ASK),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 9L, UID_1, 201000L, 0L, 32L, ASK),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 10L, UID_1, 200954L, 0L, 10L, ASK),
    SUCCESS
);
```

初始卖盘：

| 价格     | 订单 ID | 数量  | 订单数 |
| ------ | ----- | --- | --- |
| 81599  | 2、3   | 75  | 2   |
| 81600  | 1     | 100 | 1   |
| 200954 | 10    | 10  | 1   |
| 201000 | 8、9   | 60  | 2   |

注意：

- ASK 价格越低，优先级越高。
- 同一价格下，按照时间优先排列。
- 订单 2、3 都在 81599 这个价格档位。

### **初始化买单 BID**

```
processAndValidate(
    OrderCommand.newOrder(GTC, 4L, UID_1, 81593L, 82000L, 40L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 5L, UID_1, 81590L, 82000L, 20L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 6L, UID_1, 81590L, 82000L, 1L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 7L, UID_1, 81200L, 82000L, 20L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 11L, UID_1, 10000L, 12000L, 12L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 12L, UID_1, 10000L, 12000L, 1L, BID),
    SUCCESS
);

processAndValidate(
    OrderCommand.newOrder(GTC, 13L, UID_1, 9136L, 12000L, 2L, BID),
    SUCCESS
);
```

初始买盘：

| 价格    | 订单 ID | 数量 | 订单数 |
| ----- | ----- | -- | --- |
| 81593 | 4     | 40 | 1   |
| 81590 | 5、6   | 21 | 2   |
| 81200 | 7     | 20 | 1   |
| 10000 | 11、12 | 13 | 2   |
| 9136  | 13    | 2  | 1   |

注意：

- BID 价格越高，优先级越高。
- 同价格订单按照时间优先。
- 订单 5、6 都在 81590 价格档位。

## **2. 初始化后的完整订单簿**

`before()` 最后构建预期 L2 快照：

```
expectedState = new L2MarketDataHelper(
    new L2MarketData(
        new long[]{81599, 81600, 200954, 201000},
        new long[]{75, 100, 10, 60},
        new long[]{2, 1, 1, 2},
        new long[]{81593, 81590, 81200, 10000, 9136},
        new long[]{40, 21, 20, 13, 2},
        new long[]{1, 2, 1, 2, 1}
    )
);
```

可以将其理解为：

**初始化后的订单簿**

ASK · 卖盘（价格从低到高）

| 价格     | 数量  | 订单数 |
| ------ | --- | --- |
| 81599  | 75  | 2   |
| 81600  | 100 | 1   |
| 200954 | 10  | 1   |
| 201000 | 60  | 2   |

BID · 买盘（价格从高到低）

| 价格    | 数量 | 订单数 |
| ----- | -- | --- |
| 81593 | 40 | 1   |
| 81590 | 21 | 2   |
| 81200 | 20 | 1   |
| 10000 | 13 | 2   |
| 9136  | 2  | 1   |

最优卖价：81599；最优买价：81593；价差：6。

这里最重要的是：

\\[ BestBid=81593 < BestAsk=81599 \\]

所以当前订单簿没有交叉，不会立即成交。

## **3. 正式解析 shouldAddGtcOrders()**

### **第一步：新增 ASK 订单 93**

源码：

```
IOrderBook.processCommand(
    orderBook,
    OrderCommand.newOrder(
        GTC, 93, UID_1, 81598, 0, 1, ASK
    )
);

expectedState.insertAsk(0, 81598, 1);
```

这个订单表示：

| 字段        | 值     |
| --------- | ----- |
| orderId   | 93    |
| uid       | UID_1 |
| orderType | GTC   |
| action    | ASK   |
| price     | 81598 |
| size      | 1     |

先判断能不能成交：

\\[ 81598 > BestBid(81593) \\]

不满足卖单立即成交条件，因此不会成交。

它进入卖盘。

原卖盘：

```
81599 : 75
81600 : 100
200954 : 10
201000 : 60
```

新增后：

```
81598    : 1       <- 新增订单93
81599    : 75
81600    : 100
200954   : 10
201000   : 60
```

为什么调用：

```
expectedState.insertAsk(0, 81598, 1);
```

因为 ASK 价格升序排列，81598 应该插入第 0 个位置。

### **第二步：新增 BID 订单 94**

源码：

```
IOrderBook.processCommand(
    orderBook,
    OrderCommand.newOrder(
        GTC, 94, UID_1, 81594, MAX_PRICE,
        9_000_000_000L, BID
    )
);

expectedState.insertBid(0, 81594, 9_000_000_000L);
```

订单信息：

| 字段           | 值             |
| ------------ | ------------- |
| orderId      | 94            |
| uid          | UID_1         |
| orderType    | GTC           |
| action       | BID           |
| price        | 81594         |
| reservePrice | MAX_PRICE     |
| size         | 9,000,000,000 |

这里特别注意：

\\[ 81594 < BestAsk(81598) \\]

因此买单不会立即成交，而是进入买盘。

原买盘：

```
81593 : 40
81590 : 21
81200 : 20
10000 : 13
9136  : 2
```

新增后：

```
81594 : 9,000,000,000  <- 新增订单94
81593 : 40
81590 : 21
81200 : 20
10000 : 13
9136  : 2
```

为什么放到第 0 位？

因为 BID 按照价格降序排列，价格越高，买入优先级越高。

这里还有一个值得注意的地方：`size=9_000_000_000L` 是一个非常大的数量，主要用于测试订单簿对大数量订单的处理能力。

`reservePrice=MAX_PRICE` 是订单命令中的预留价格参数，不能简单理解成成交价格。

### **第三步：验证当前 L2 快照**

```
L2MarketData snapshot =
    orderBook.getL2MarketDataSnapshot(25);

assertEquals(expectedState.build(), snapshot);

orderBook.validateInternalState();
```

这里有两层验证：

**第一层：L2 数据是否正确**

检查：

- ASK 价格顺序。
- BID 价格顺序。
- 每个价格档位的总数量。
- 每个价格档位的订单数。

**第二层：内部数据结构是否正确**

`validateInternalState()` 检查订单簿内部索引、价格档位和订单链表的一致性。

例如 Direct 实现中存在：

```
askPriceBuckets
bidPriceBuckets
orderIdIndex
bestAskOrder
bestBidOrder
```

以及 `DirectOrder` 的 `prev`、`next`、`parent` 引用。

这些结构必须互相对应，不能出现：

- 订单索引存在，但订单链表找不到。
- 订单链表存在，但价格树中没有对应 Bucket。
- Bucket 的总数量与订单链表实际数量不一致。
- 同一个价格存在多个 Bucket。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1

### **第四步：新增 ASK 订单 95**

源码：

```
IOrderBook.processCommand(
    orderBook,
    OrderCommand.newOrder(
        GTC, 95, UID_1, 130000, 0,
        13_000_000_000L, ASK
    )
);

expectedState.insertAsk(
    3, 130000, 13_000_000_000L
);
```

订单信息：

| 字段      | 值              |
| ------- | -------------- |
| orderId | 95             |
| action  | ASK            |
| price   | 130000         |
| size    | 13,000,000,000 |

判断能否成交：

\\[ 130000 > BestBid(81594) \\]

不成交，挂入卖盘。

这里容易疑惑：为什么 `insertAsk(3, ...)` 是第 3 位？

因为之前已经添加了 81598 的 ASK 订单 93。

当前卖盘是：

```
81598
81599
81600
200954
201000
```

130000 应该放在 81600 和 200954 之间，因此索引是 3。

插入后：

```
81598  : 1
81599  : 75
81600  : 100
130000 : 13,000,000,000  <- 订单95
200954 : 10
201000 : 60
```

### **第五步：新增 BID 订单 96**

源码：

```
IOrderBook.processCommand(
    orderBook,
    OrderCommand.newOrder(
        GTC, 96, UID_1, 1000, MAX_PRICE, 4, BID
    )
);

expectedState.insertBid(6, 1000, 4);
```

订单信息：

| 字段      | 值    |
| ------- | ---- |
| orderId | 96   |
| action  | BID  |
| price   | 1000 |
| size    | 4    |

判断能否成交：

\\[ 1000 < BestAsk(81598) \\]

不成交，进入买盘。

当前买盘：

```
81594
81593
81590
81200
10000
9136
```

新增后：

```
81594
81593
81590
81200
10000
9136
1000   <- 新增订单96
```

所以索引是 6。

## **4. 最终订单簿**

执行完四个新增订单后，最终结果如下：

**最终订单簿**

无成交

ASK · 卖盘

| 价格     | 数量             | 订单数 |
| ------ | -------------- | --- |
| 81598  | 1              | 1   |
| 81599  | 75             | 2   |
| 81600  | 100            | 1   |
| 130000 | 13,000,000,000 | 1   |
| 200954 | 10             | 1   |
| 201000 | 60             | 2   |

BID · 买盘

| 价格    | 数量            | 订单数 |
| ----- | ------------- | --- |
| 81594 | 9,000,000,000 | 1   |
| 81593 | 40            | 1   |
| 81590 | 21            | 2   |
| 81200 | 20            | 1   |
| 10000 | 13            | 2   |
| 9136  | 2             | 1   |
| 1000  | 4             | 1   |

最终源码再次检查：

```
snapshot = orderBook.getL2MarketDataSnapshot(25);

assertEquals(expectedState.build(), snapshot);

orderBook.validateInternalState();
```

也就是：预期 L2 快照与真实订单簿完全一致，内部数据结构也没有破坏。

## **5. 这几个测试订单具体验证了什么？**

| 订单 | 方向  | 价格     | 数量             | 验证目的       |
| -- | --- | ------ | -------------- | ---------- |
| 93 | ASK | 81598  | 1              | 插入最优卖价     |
| 94 | BID | 81594  | 9,000,000,000  | 插入最优买价、大数量 |
| 95 | ASK | 130000 | 13,000,000,000 | 插入已有价格档位之间 |
| 96 | BID | 1000   | 4              | 插入买盘末尾     |

这个测试最核心的不是订单成交，而是验证：

- **价格优先**：ASK 升序，BID 降序。
- **价格档位聚合**：同价格的多个订单合并为一个 Bucket。
- **数量统计**：Bucket.volume 等于该档位未成交订单数量之和。
- **订单数量统计**：Bucket.numOrders 等于该档位订单个数。
- **内部索引一致性**：订单 ID 索引、价格树、订单链表保持一致。

## **6. 从源码继续追踪：GTC 订单如何进入订单簿？**

这里建议重点看 `OrderBookDirectImpl#newOrder()` 和 `newOrderPlaceGtc()`。

其核心流程是：

**newOrder(cmd)**

根据 OrderType 分发

**newOrderPlaceGtc(cmd)**

**tryMatchInstantly(cmd, cmd)**

先尝试与对手盘成交

**剩余数量大于 0**

检查订单 ID 是否重复

**创建 DirectOrder**

orderIdIndex.put() → insertOrder()

这里有一个关键认知：

**GTC 不代表订单一定直接进入订单簿。**

它会先尝试撮合：

- 如果完全成交，就不会挂簿。
- 如果部分成交，剩余数量进入订单簿。
- 如果完全不能成交，整个订单进入订单簿。

本测试四笔新增订单全部属于第三种情况。

另外，`@AfterEach` 的 `clearOrderBook()` 会在测试结束后使用 IOC 订单清空订单簿，避免测试之间互相影响。

**建议下一步：** 深入看 `OrderBookDirectImpl#insertOrder()`。它是这个测试最值得追踪的方法：可以看到 `DirectOrder` 如何插入价格档位、如何维护 `prev/next` 链表、如何更新 `Bucket.volume` 和 `Bucket.numOrders`。这一步能真正理解 Direct OrderBook 的底层数据结构。