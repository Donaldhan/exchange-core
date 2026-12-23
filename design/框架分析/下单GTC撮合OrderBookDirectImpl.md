这次重点把三个机制串起来：

1. **GTC 新订单如何先尝试撮合，再决定是否挂单。**
2. `insertOrder()`**&#x20;如何将新订单插入价格档位及全局有序链表。**
3. `bestAskOrder`**、**`bestBidOrder`**&#x20;如何维护，以及撮合时如何从 best 订单开始推进。**

先强调 Direct 实现的一个核心设计：

> `bestAskOrder` 和 `bestBidOrder` 不只是最优订单缓存，它们还是各自方向全局有序订单链表的入口。撮合时从 best 开始，沿着 `prev` 指针向更差价格、同价更晚的订单遍历。

## **一、核心数据结构与指针方向**

源码中的核心字段：

```
private final LongAdaptiveRadixTreeMap<Bucket> askPriceBuckets;
private final LongAdaptiveRadixTreeMap<Bucket> bidPriceBuckets;

private final LongAdaptiveRadixTreeMap<DirectOrder> orderIdIndex;

private DirectOrder bestAskOrder = null;
private DirectOrder bestBidOrder = null;
```

其中：

- `askPriceBuckets`：卖盘价格索引。
- `bidPriceBuckets`：买盘价格索引。
- `orderIdIndex`：订单 ID 到订单对象的索引。
- `bestAskOrder`：当前最优卖单。
- `bestBidOrder`：当前最优买单。

`DirectOrder` 中还有三个关键字段：

```
Bucket parent;

DirectOrder next;

DirectOrder prev;
```

源码注释：

```
// next order (towards the matching direction, price grows for asks)

// previous order (to the tail of the queue,
// lower priority and worst price, towards the matching direction)
```

这里要特别注意：**撮合是从 best 开始沿&#x20;**`prev`**&#x20;遍历，而不是沿&#x20;**`next`**&#x20;遍历。**

### **1.1 卖盘链表**

假设卖盘有三个价格档位：

- 100：两个订单 A、B
- 101：一个订单 C
- 102：一个订单 D

其链表关系如下：

**Ask：从最优卖单向更差价格推进**

**bestAsk**

A · 100

**B**

100

**C**

101

**D**

102

上图箭头表示 prev 遍历方向，即撮合顺序；next 方向与之相反。

同一个价格档位中，先进入订单簿的订单先成交。

### **1.2 买盘链表**

买盘逻辑相同，只是价格优先级反过来：

```
bestBidOrder
      |
      v
   102  →  101  →  100
```

从 `bestBidOrder` 开始，沿 `prev` 遍历，价格逐渐降低。

### **1.3 Bucket 的作用**

每个价格档位对应一个 Bucket：

```
private static class Bucket {
    long volume;
    int numOrders;
    DirectOrder tail;
}
```

| 字段          | 含义               |
| ----------- | ---------------- |
| `volume`    | 该价格档位全部订单的剩余数量之和 |
| `numOrders` | 该价格档位的订单数量       |
| `tail`      | 该价格档位最后插入的订单     |

注意：`Bucket.tail` 是同一价格档位的队列尾部，不是整个订单簿的尾部。

## **二、GTC 下单入口：**`newOrderPlaceGtc()`

源码：

```
private void newOrderPlaceGtc(final OrderCommand cmd) {
    final long size = cmd.size;

    // check if order is marketable there are matching orders
    final long filledSize = tryMatchInstantly(cmd, cmd);

    if (filledSize == size) {
        // completed before being placed - can just return
        return;
    }

    final long orderId = cmd.orderId;

    if (orderIdIndex.get(orderId) != null) {
        // duplicate order id - can match, but can not place
        eventsHelper.attachRejectEvent(cmd, size - filledSize);
        log.warn("duplicate order id: {}", cmd);
        return;
    }

    final long price = cmd.price;

    final DirectOrder orderRecord = objectsPool.get(
        ObjectsPool.DIRECT_ORDER,
        (Supplier<DirectOrder>) DirectOrder::new
    );

    orderRecord.orderId = orderId;
    orderRecord.price = price;
    orderRecord.size = size;
    orderRecord.reserveBidPrice = cmd.reserveBidPrice;
    orderRecord.action = cmd.action;
    orderRecord.uid = cmd.uid;
    orderRecord.timestamp = cmd.timestamp;
    orderRecord.filled = filledSize;

    orderIdIndex.put(orderId, orderRecord);
    insertOrder(orderRecord, null);
}
```

### **2.1 第一步：先执行撮合**

```
final long filledSize = tryMatchInstantly(cmd, cmd);
```

这里有两个参数：

- `takerOrder = cmd`：当前新订单作为 Taker。
- `triggerCmd = cmd`：当前命令用于承载成交事件链。

`OrderCommand` 本身实现了 `IOrder` 所需要的订单访问接口，因此可以直接作为撮合对象，不需要先创建 `DirectOrder`。

这点很重要：

**只有当前订单确实需要进入订单簿挂单时，才需要创建&#x20;**`DirectOrder`**。**

如果订单能够全部立即成交，就不需要创建订单对象，也不需要插入订单索引。

### **2.2 第二步：判断是否全部成交**

```
if (filledSize == size) {
    return;
}
```

如果：

\\[ filledSize = cmd.size \\]

说明新订单全部成交。

此时：

- 不创建 `DirectOrder`。
- 不写入 `orderIdIndex`。
- 不执行 `insertOrder()`。
- 成交结果已经写入 `cmd.matcherEvent`。

如果只成交了一部分，才继续挂单。

### **2.3 第三步：检查订单 ID**

```
if (orderIdIndex.get(orderId) != null) {
    eventsHelper.attachRejectEvent(cmd, size - filledSize);
    return;
}
```

这里有个值得关注的业务行为：

**订单 ID 检查发生在撮合之后。**

例如：

- 新订单数量 10。
- 已经撮合成交 4。
- 剩余 6。
- 订单 ID 已存在。

结果是：

- 已经成交的 4 不会回滚。
- 剩余 6 生成 REJECT 事件。
- 不会把新订单插入订单簿。

因此，这里的重复 ID 检查只阻止剩余部分挂单，并不阻止已经发生的撮合。

### **2.4 第四步：从对象池获取 DirectOrder**

```
final DirectOrder orderRecord = objectsPool.get(
    ObjectsPool.DIRECT_ORDER,
    (Supplier<DirectOrder>) DirectOrder::new
);
```

对象池负责复用订单对象。

接下来将 `OrderCommand` 中的订单信息复制到 `DirectOrder`：

```
orderRecord.orderId = orderId;
orderRecord.price = price;
orderRecord.size = size;
orderRecord.reserveBidPrice = cmd.reserveBidPrice;
orderRecord.action = cmd.action;
orderRecord.uid = cmd.uid;
orderRecord.timestamp = cmd.timestamp;
orderRecord.filled = filledSize;
```

特别注意：

```
orderRecord.filled = filledSize;
```

新挂单的 `filled` 并不一定是 0。

如果新订单先成交了一部分，只有剩余部分才进入订单簿。

例如：

```
新订单 size = 10
已成交 filled = 4
剩余挂单数量 = 6
```

订单对象仍然记录：

```
size   = 10
filled = 4
```

而 Bucket 只统计：

\\[ RemainingSize = size-filled=6 \\]

### **2.5 第五步：先写索引，再插入订单簿**

```
orderIdIndex.put(orderId, orderRecord);
insertOrder(orderRecord, null);
```

两个操作分别负责：

- `orderIdIndex.put()`：建立订单 ID 索引。
- `insertOrder()`：维护价格档位、Bucket 和全局订单链表。

因此，Direct 的订单管理实际上有两套索引：

1. 按订单 ID 查询的索引。
2. 按价格及撮合优先级组织的索引。

## **三、核心：**`insertOrder()`**&#x20;如何插入新订单**

这是 Direct 订单簿维护的核心。

源码首先确定方向和价格索引：

```
final boolean isAsk = order.action == OrderAction.ASK;

final LongAdaptiveRadixTreeMap<Bucket> buckets =
    isAsk ? askPriceBuckets : bidPriceBuckets;

final Bucket toBucket = buckets.get(order.price);
```

随后分成两种情况：

1. 当前价格档位已经存在。
2. 当前价格档位不存在，需要创建新的 Bucket。

这两种情况的链表操作不同。

## **四、情况一：价格档位已经存在**

源码：

```
if (toBucket != null) {

    if (freeBucket != null) {
        objectsPool.put(ObjectsPool.DIRECT_BUCKET, freeBucket);
    }

    toBucket.volume += order.size - order.filled;
    toBucket.numOrders++;

    final DirectOrder oldTail = toBucket.tail;
    final DirectOrder prevOrder = oldTail.prev;

    toBucket.tail = order;
    oldTail.prev = order;

    if (prevOrder != null) {
        prevOrder.next = order;
    }

    order.next = oldTail;
    order.prev = prevOrder;
    order.parent = toBucket;
}
```

### **4.1 更新 Bucket 统计数据**

```
toBucket.volume += order.size - order.filled;
toBucket.numOrders++;
```

假设价格 100 已经有两个订单：

```
A：数量 5
B：数量 3
```

当前 Bucket：

```
volume = 8
numOrders = 2
tail = B
```

新订单 C：

```
price = 100
size = 4
filled = 0
```

插入后：

```
volume = 12
numOrders = 3
tail = C
```

这里统计的是剩余可成交数量，而不是订单原始数量。

### **4.2 维护同价 FIFO 链表**

核心代码：

```
final DirectOrder oldTail = toBucket.tail;
final DirectOrder prevOrder = oldTail.prev;

toBucket.tail = order;
oldTail.prev = order;

if (prevOrder != null) {
    prevOrder.next = order;
}

order.next = oldTail;
order.prev = prevOrder;
order.parent = toBucket;
```

我们用三个订单说明指针变化。

初始状态：

```
best
 |
 v
 A <-> B
       ^
       |
      tail
```

这里：

```
A.prev = B
B.next = A

B.prev = null
A.next = null
```

插入 C 后：

```
best
 |
 v
 A <-> B <-> C
             ^
             |
            tail
```

对应关系：

```
A.prev = B
B.prev = C
C.prev = null

A.next = null
B.next = A
C.next = B
```

因此，沿着 `prev` 从 best 开始遍历：

```
A -> B -> C
```

这保证了：

**同价订单按照进入订单簿的先后顺序成交。**

这里容易混淆：

- `next`：指向更优先的前一个订单。
- `prev`：指向撮合顺序中的下一个订单，即更低优先级的订单。

### **4.3 为什么不更新 best？**

因为当前价格档位已经存在。

对于卖盘，同价新订单不可能比该档位的第一个订单优先。

对于买盘，同理。

因此，已有价格档位插入新订单时：

- 不需要修改 `bestAskOrder`。
- 不需要修改 `bestBidOrder`。
- 只需要把新订单追加到对应价格档位的 FIFO 尾部。

## **五、情况二：价格档位不存在**

源码：

```
} else {

    final Bucket newBucket = freeBucket != null
            ? freeBucket
            : objectsPool.get(ObjectsPool.DIRECT_BUCKET, Bucket::new);

    newBucket.tail = order;
    newBucket.volume = order.size - order.filled;
    newBucket.numOrders = 1;

    order.parent = newBucket;

    buckets.put(order.price, newBucket);

    final Bucket lowerBucket = isAsk
            ? buckets.getLowerValue(order.price)
            : buckets.getHigherValue(order.price);

    if (lowerBucket != null) {
        DirectOrder lowerTail = lowerBucket.tail;
        final DirectOrder prevOrder = lowerTail.prev;

        lowerTail.prev = order;

        if (prevOrder != null) {
            prevOrder.next = order;
        }

        order.next = lowerTail;
        order.prev = prevOrder;

    } else {

        final DirectOrder oldBestOrder =
            isAsk ? bestAskOrder : bestBidOrder;

        if (oldBestOrder != null) {
            oldBestOrder.next = order;
        }

        if (isAsk) {
            bestAskOrder = order;
        } else {
            bestBidOrder = order;
        }

        order.next = null;
        order.prev = oldBestOrder;
    }
}
```

这里的逻辑可以进一步拆成三步。

### **5.1 创建新的 Bucket**

```
final Bucket newBucket = freeBucket != null
        ? freeBucket
        : objectsPool.get(ObjectsPool.DIRECT_BUCKET, Bucket::new);
```

这里支持复用 `freeBucket`。

这主要是为了 `moveOrder()` 等场景服务：订单从原价格档位移除后，如果原 Bucket 被释放，可以将它复用于新价格档位。

对于普通 GTC 新订单：

```
insertOrder(order, null);
```

因此通常从对象池获取新的 Bucket。

初始化：

```
newBucket.tail = order;
newBucket.volume = order.size - order.filled;
newBucket.numOrders = 1;
order.parent = newBucket;
```

一个新的价格档位初始只有一个订单。

随后：

```
buckets.put(order.price, newBucket);
```

将价格和 Bucket 建立关联。

### **5.2 查找相邻的更优价格档位**

```
final Bucket lowerBucket = isAsk
        ? buckets.getLowerValue(order.price)
        : buckets.getHigherValue(order.price);
```

这个变量叫 `lowerBucket`，但不能简单理解成买卖两边都找更低的价格。

它实际表达的是：**寻找当前新价格之前、优先级更高的相邻价格档位。**

| 订单方向 | 查询方式                    | 找到的价格档位   |
| ---- | ----------------------- | --------- |
| ASK  | `getLowerValue(price)`  | 比新卖价更低的卖盘 |
| BID  | `getHigherValue(price)` | 比新买价更高的买盘 |

为什么？

卖盘价格越低，优先级越高。

买盘价格越高，优先级越高。

因此，两个方向的查询方法正好相反。

### **5.3 找到更优价格档位：插入到全局链表中间**

假设卖盘已有：

```
价格 100：A、B
价格 102：C、D
```

现在插入卖单：

```
价格 101：E
```

价格 100 是新价格之前的更优价格档位。

源码：

```
DirectOrder lowerTail = lowerBucket.tail;
final DirectOrder prevOrder = lowerTail.prev;

lowerTail.prev = order;

if (prevOrder != null) {
    prevOrder.next = order;
}

order.next = lowerTail;
order.prev = prevOrder;
```

插入前：

```
bestAsk
   |
   v
   A <-> B <-> C <-> D
   100         102
```

插入后：

```
bestAsk
   |
   v
   A <-> B <-> E <-> C <-> D
   100     101     102
```

沿 `prev` 遍历：

```
A -> B -> E -> C -> D
```

新价格档位被插入到了全局订单链表中正确的位置。

注意：`lowerBucket.tail` 代表更优价格档位中最后一个订单，因此新订单插在它之后、下一个更差价格档位之前。

这一步同时保证了：

- 价格优先。
- 同价 FIFO。
- 全局链表有序。

而且不会改变 `bestAskOrder` 或 `bestBidOrder`。

## **六、情况三：没有更优价格档位，新订单成为 best**

这是 `insertOrder()` 中最重要的 best 维护逻辑。

对应源码：

```
final DirectOrder oldBestOrder =
    isAsk ? bestAskOrder : bestBidOrder;

if (oldBestOrder != null) {
    oldBestOrder.next = order;
}

if (isAsk) {
    bestAskOrder = order;
} else {
    bestBidOrder = order;
}

order.next = null;
order.prev = oldBestOrder;
```

什么时候会进入这里？

当：

```
lowerBucket == null
```

意味着新订单没有比它更优的价格档位。

因此，新订单就是该方向的最优订单。

### **6.1 新卖单成为 bestAsk**

原来：

```
bestAsk
   |
   v
   A <-> B <-> C
   100     101
```

现在插入卖单 D：

```
price = 99
```

由于不存在比 99 更低的卖盘：

```
bestAskOrder = order;
```

执行后：

```
bestAsk
   |
   v
   D <-> A <-> B <-> C
   99   100     101
```

指针变化：

```
D.next = null
D.prev = A

A.next = D
```

此时：

- `bestAskOrder` 指向 D。
- D 是最优卖单。
- 从 D 沿 `prev` 可以遍历原来的所有卖单。

### **6.2 新买单成为 bestBid**

买盘完全类似，只是价格优先级相反。

原来：

```
bestBid
   |
   v
   A <-> B <-> C
   102     101
```

插入新买单 D：

```
price = 103
```

新买价高于原来的所有买价，所以：

```
bestBidOrder = order;
```

最终：

```
bestBid
   |
   v
   D <-> A <-> B <-> C
   103  102     101
```

### **6.3 空订单簿首次插入**

如果原来没有任何订单：

```
oldBestOrder == null
```

此时：

```
bestAskOrder = order;
```

或者：

```
bestBidOrder = order;
```

然后：

```
order.next = null;
order.prev = null;
```

新订单成为该方向唯一的订单。

## **七、best 订单如何参与后续撮合？**

新订单挂单之后，订单簿已经维护好 best 入口。

下一笔 GTC 订单再次执行：

```
final long filledSize = tryMatchInstantly(cmd, cmd);
```

进入：

```
private long tryMatchInstantly(
    final IOrder takerOrder,
    final OrderCommand triggerCmd
)
```

### **7.1 根据 Taker 方向选择 Maker 入口**

```
final boolean isBidAction =
    takerOrder.getAction() == OrderAction.BID;

DirectOrder makerOrder;

if (isBidAction) {
    makerOrder = bestAskOrder;

    if (makerOrder == null || makerOrder.price > limitPrice) {
        return takerOrder.getFilled();
    }
} else {
    makerOrder = bestBidOrder;

    if (makerOrder == null || makerOrder.price < limitPrice) {
        return takerOrder.getFilled();
    }
}
```

规则：

| Taker 方向 | Maker 起点       | 成交条件             |
| -------- | -------------- | ---------------- |
| BID      | `bestAskOrder` | Ask 价格不高于 Bid 限价 |
| ASK      | `bestBidOrder` | Bid 价格不低于 Ask 限价 |

公式：

\\[ BID: MakerAskPrice \le TakerBidPrice \\]

\\[ ASK: MakerBidPrice \ge TakerAskPrice \\]

如果没有对手盘，或者最优对手盘价格已经不满足限价，直接返回当前已成交数量。

这里不需要查询 Radix Tree，也不需要遍历价格索引。

**best 指针就是撮合的直接入口。**

### **7.2 计算剩余数量**

```
long remainingSize =
    takerOrder.getSize() - takerOrder.getFilled();
```

然后保存当前价格档位的尾部：

```
DirectOrder priceBucketTail = makerOrder.parent.tail;
```

`priceBucketTail` 的作用是判断当前 Maker 是否已经走到该价格档位的最后一个订单。

这样当某个价格档位被完全消耗时，就可以正确删除该档位。

### **7.3 沿 prev 遍历 Maker**

```
do {
    final long tradeSize = Math.min(
        remainingSize,
        makerOrder.size - makerOrder.filled
    );

    makerOrder.filled += tradeSize;
    makerOrder.parent.volume -= tradeSize;
    remainingSize -= tradeSize;

    final boolean makerCompleted =
        makerOrder.size == makerOrder.filled;

    if (makerCompleted) {
        makerOrder.parent.numOrders--;
    }

    // 构建成交事件

    // 完全成交则删除 Maker
    // ...

    makerOrder = makerOrder.prev;

} while (makerOrder != null
        && remainingSize > 0
        && (isBidAction
            ? makerOrder.price <= limitPrice
            : makerOrder.price >= limitPrice));
```

这里最重要的是：

```
makerOrder = makerOrder.prev;
```

它让撮合过程按照：

1. 最优价格优先。
2. 同价格按照 FIFO。
3. 价格逐渐变差。

的顺序执行。

### **7.4 完全成交后如何维护 best？**

Maker 完全成交：

```
orderIdIndex.remove(makerOrder.orderId);
objectsPool.put(ObjectsPool.DIRECT_ORDER, makerOrder);
```

随后继续沿 `prev` 向下一个订单推进。

撮合结束后：

```
if (makerOrder != null) {
    makerOrder.next = null;
}

if (isBidAction) {
    bestAskOrder = makerOrder;
} else {
    bestBidOrder = makerOrder;
}
```

这段代码非常关键。

以 BID Taker 撮合卖盘为例：

原来：

```
bestAsk
   |
   v
   A -> B -> C -> D
```

如果 A、B 全部成交，C 部分成交，那么：

```
bestAsk
   |
   v
   C -> D
```

最终：

```
bestAskOrder = C;
C.next = null;
```

如果 A、B、C、D 全部成交：

```
bestAskOrder = null;
```

卖盘为空。

所以，best 不是单纯在新订单插入时维护的，它也会在撮合消耗最优订单后更新。

## **八、完整 GTC 链路示例**

我们用一个完整例子把插入、best 和撮合串起来。

### **8.1 初始订单簿**

卖盘：

| 价格  | 订单 | 数量 |
| --- | -- | -- |
| 100 | A  | 5  |
| 101 | B  | 4  |

买盘：

| 价格 | 订单 | 数量 |
| -- | -- | -- |
| 98 | C  | 3  |
| 97 | D  | 6  |

初始 best：

```
bestAskOrder = A (100)
bestBidOrder = C (98)
```

### **8.2 插入新卖单 E**

```
ASK E
price = 99
size = 2
```

先尝试撮合：

```
bestBid = 98
98 < 99
```

无法成交，`tryMatchInstantly()` 返回 0。

进入 `insertOrder()`：

```
lowerBucket = buckets.getLowerValue(99);
```

找到价格 98？注意这里查的是卖盘自己的 `askPriceBuckets`，所以找到的是卖盘中价格 100 的 Bucket。

插入后：

```
bestAsk
   |
   v
   E(99) -> A(100) -> B(101)
```

新卖单 E 成为 bestAsk。

### **8.3 插入新买单 F**

```
BID F
price = 100
size = 7
```

从 `bestAskOrder` 开始：

```
E(99)：成交 2
A(100)：成交 5
```

总共成交 7，订单全部成交。

最终：

```
bestAskOrder = B(101)
bestBidOrder = C(98)
```

F 不会进入订单簿，因为它已经全部成交。

### **8.4 插入新买单 G**

```
BID G
price = 99
size = 5
```

当前最优卖单：

```
bestAsk = B(101)
```

因为：

```
101 > 99
```

不能成交。

因此 G 进入买盘。

买盘原来：

```
C(98) -> D(97)
```

新买价 99 高于原来的最优买价 98。

所以：

```
bestBidOrder = G(99)
```

最终：

```
bestAsk:
B(101)

bestBid:
G(99) -> C(98) -> D(97)
```

**整个过程的核心状态变化**

1. **初始状态**

   bestAsk = A(100)，bestBid = C(98)
2. **插入 E(99 ASK)**

   不可成交，插入卖盘中间，E 成为 bestAsk。
3. **插入 F(100 BID)**

   从 bestAsk 开始撮合 E、A，全部成交，bestAsk 更新为 B。
4. **插入 G(99 BID)**

   无法与 B(101) 成交，插入买盘头部，G 成为 bestBid。

## **九、关键不变量与实现总结**

`OrderBookDirectImpl` 的正确性依赖几组数据结构始终保持一致。

| 不变量         | 具体含义                                   |
| ----------- | -------------------------------------- |
| Best 正确     | `bestAskOrder` / `bestBidOrder` 指向最优订单 |
| 链表有序        | 从 best 沿 `prev`，价格优先级逐渐降低              |
| FIFO 正确     | 同价格订单按进入订单簿的顺序排列                       |
| Bucket 一致   | `volume` 等于该档位订单剩余数量之和                 |
| Bucket 数量一致 | `numOrders` 等于该档位订单数量                  |
| Parent 正确   | 每个订单的 `parent` 指向所属价格档位                |
| ID 索引一致     | 每个在簿订单都能通过 `orderIdIndex` 找到           |

源码中的 `validateInternalState()` 和 `validateChain()` 就是在验证这些关系：

- best 订单的 `next` 必须为 null。
- 链表相邻节点的指针必须一致。
- 价格变化方向必须符合订单方向。
- Bucket 统计数量必须与链表订单匹配。
- Radix Tree 中的 Bucket 必须全部能在链表中找到。
- 链表中的订单必须全部能在 `orderIdIndex` 中找到。

这也说明 Direct 的优化本质上是以更复杂的手工指针维护换取撮合路径上的效率。

### **最终总结**

我认为可以用三句话概括 Direct GTC 的实现：

1. **先撮合，后挂单**：新订单直接作为 Taker 参与撮合，只有剩余未成交数量才创建 `DirectOrder`。
2. **Radix Tree 管价格，双向链表管优先级**：新价格档位通过相邻 Bucket 定位插入位置，同价格档位通过 tail 维护 FIFO。
3. **best 是撮合入口，也是链表头部**：新订单成为最优价格时更新 best；旧 best 被撮合消耗后，将 best 推进到剩余链表的第一个订单。

核心流程图：

```
newOrderPlaceGtc(cmd)
        |
        v
tryMatchInstantly(cmd, cmd)
        |
        v
是否全部成交？
   |             |
  是             否
   |             |
 return      检查订单 ID
                 |
                 v
          创建 DirectOrder
                 |
                 v
       orderIdIndex.put()
                 |
                 v
          insertOrder()
                 |
                 v
       查询当前价格 Bucket
          /           \
       已存在         不存在
         |               |
    插入 FIFO         创建 Bucket
         |               |
    更新 volume      查找更优 Bucket
    更新 numOrders      /       \
                     有         无
                     |           |
                  插入链表中间   更新 best
                     \           /
                      完成插入
```

源码：

- [OrderBookDirectImpl#newOrderPlaceGtc](https://github.com/Donaldhan/exchange-core/blob/master/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java?utm_source=chatgpt.com)
- [OrderBookDirectImpl#insertOrder](https://github.com/Donaldhan/exchange-core/blob/master/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java?utm_source=chatgpt.com)

**建议接下来重点分析&#x20;**`tryMatchInstantly()`**&#x20;中 Maker 完全成交时，如何同步删除订单 ID、回收对象、删除空 Bucket，以及更新 best。** 这部分是 Direct 订单簿状态维护最容易出错、也最体现其设计水平的地方。