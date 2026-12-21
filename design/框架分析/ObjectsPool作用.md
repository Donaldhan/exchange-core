`ObjectsPool` 的核心作用是：**为撮合引擎中的订单、价格档位以及订单簿索引节点提供对象复用，减少频繁创建和销毁对象带来的 GC 压力，从而提升撮合系统的吞吐量和延迟稳定性。**

结合刚才分析的 `MatchingEngineRouter#MatchingEngineRouter`，它不是一个普通的 Java 对象缓存，而是订单簿底层数据结构的内存管理组件。

先区分两个对象池：

- `ObjectsPool`：当前 MatchingEngineRouter 的本地对象池，主要服务于订单簿数据结构。
- `SharedPool`：多个处理组件共享的对象池，这里通过 `sharedPool::getChain` 为成交事件链提供对象。

二者解决的问题不同。

## **1. ObjectsPool 本身是怎样工作的？**

从 Collections 项目的实现说明来看，它是一个**基于数组的预分配对象池**，不是线程安全的。基本使用方式是：

```
// 从对象池获取对象；池为空则创建新对象
MyOrder order = pool.get(
    ObjectsPool.ORDER,
    MyOrder::new
);

// 使用对象……

// 对象不再使用，归还对象池
pool.put(ObjectsPool.ORDER, order);
```

其工作机制可以概括为：

**对象获取**

`pool.get(type, supplier)`

**池中有对象**

直接复用

**池中无对象**

调用 Supplier 创建

**对象使用完成**

`pool.put(type, object)`

归还并等待下次复用

特别注意：对象池容量不足时，`get()` 仍然可以创建新对象；归还时如果对应类型的池已经满了，对象就会被丢弃，而不是无限扩容。

## **2. 为什么 MatchingEngineRouter 要初始化这些对象？**

回到刚才的代码：

```
objectsPoolConfig.put(ObjectsPool.DIRECT_ORDER, 1024 * 1024);
objectsPoolConfig.put(ObjectsPool.DIRECT_BUCKET, 1024 * 64);
objectsPoolConfig.put(ObjectsPool.ART_NODE_4, 1024 * 32);
objectsPoolConfig.put(ObjectsPool.ART_NODE_16, 1024 * 16);
objectsPoolConfig.put(ObjectsPool.ART_NODE_48, 1024 * 8);
objectsPoolConfig.put(ObjectsPool.ART_NODE_256, 1024 * 4);

this.objectsPool = new ObjectsPool(objectsPoolConfig);
```

这六种对象分别对应订单簿的不同数据结构。

### **2.1 DIRECT_ORDER：订单对象**

对应：

```
ObjectsPool.DIRECT_ORDER
```

在 `OrderBookDirectImpl#newOrderPlaceGtc` 中：

```
final DirectOrder orderRecord =
    objectsPool.get(
        ObjectsPool.DIRECT_ORDER,
        (Supplier<DirectOrder>) DirectOrder::new);
```

订单进入订单簿时，从对象池获取 `DirectOrder`，然后填充：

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

订单被完全撤销或成交后：

```
objectsPool.put(ObjectsPool.DIRECT_ORDER, order);
```

因此生命周期是：

```
新订单
  |
  v
获取 DirectOrder
  |
  v
填充订单属性
  |
  v
进入订单簿
  |
  v
撮合 / 撤单 / 完全成交
  |
  v
归还 ObjectsPool
```

### **2.2 DIRECT_BUCKET：价格档位对象**

对应：

```
ObjectsPool.DIRECT_BUCKET
```

订单簿中，同一个价格可以有多个订单。

例如：

```
BTC-USDT ASK

价格       订单
-----------------------
68000      Order A
68000      Order B
68000      Order C
68100      Order D
68200      Order E
```

每一个价格档位可以用一个 `Bucket` 表示，内部维护订单数量、总挂单量以及订单链表。

当一个新价格档位出现：

```
final Bucket newBucket =
    freeBucket != null
        ? freeBucket
        : objectsPool.get(
            ObjectsPool.DIRECT_BUCKET,
            Bucket::new);
```

如果价格档位被删除：

```
objectsPool.put(
    ObjectsPool.DIRECT_BUCKET,
    freeBucket);
```

这样可以复用 Bucket，而不需要每次价格档位消失或创建都产生新的对象。

### **2.3 ART_NODE\_\*：自适应基数树节点**

这部分比较重要。

`OrderBookDirectImpl` 使用：

```
LongAdaptiveRadixTreeMap<Bucket> askPriceBuckets;
LongAdaptiveRadixTreeMap<Bucket> bidPriceBuckets;
LongAdaptiveRadixTreeMap<DirectOrder> orderIdIndex;
```

也就是说，订单簿使用 ART（Adaptive Radix Tree）管理：

- 买单价格索引。
- 卖单价格索引。
- 订单 ID 索引。

ART 树根据节点分支数量使用不同类型的节点：

| 节点类型           | 主要特点       |
| -------------- | ---------- |
| `ART_NODE_4`   | 最多 4 个分支   |
| `ART_NODE_16`  | 最多 16 个分支  |
| `ART_NODE_48`  | 最多 48 个分支  |
| `ART_NODE_256` | 最多 256 个分支 |

当树结构变化时，节点可能被创建、扩展、缩小或删除。

通过 ObjectsPool，可以回收不再需要的树节点，在后续结构调整时重新使用。

这也是为什么对象池不只是管理订单和价格档位，还要管理 ART 节点。

## **3. 对象池与订单簿之间的关系**

[Paper Reading: Adaptive Radix Tree | Wonderland](https://images.openai.com/static-rsc-4/77a-XKoxvPEGDRI3vE8Xmg2J0_Fxla_tCcD2b9DktH23ajAq_pvQTr7unnorv_iHrTE6ldafJwP63esB8LGna0zqdtqQfnVdyMBWIwmLBqKrQrdplqcQ7UxOqluToCGgeMIhJs5b8pW0oXsgwVJ4g555e7upb59dv5q7xOzaMb4?purpose=inline)

[blog.waynest.com](https://blog.waynest.com/2020/07/adaptive-radix-tree/?utm_source=chatgpt.com)

结合 `OrderBookDirectImpl`，可以得到以下结构：

```
MatchingEngineRouter
    |
    +-- ObjectsPool
    |     |
    |     +-- DIRECT_ORDER
    |     +-- DIRECT_BUCKET
    |     +-- ART_NODE_4
    |     +-- ART_NODE_16
    |     +-- ART_NODE_48
    |     +-- ART_NODE_256
    |
    +-- OrderBookDirectImpl (BTC-USDT)
    |     |
    |     +-- askPriceBuckets
    |     +-- bidPriceBuckets
    |     +-- orderIdIndex
    |
    +-- OrderBookDirectImpl (ETH-USDT)
    |     |
    |     +-- askPriceBuckets
    |     +-- bidPriceBuckets
    |     +-- orderIdIndex
    |
    +-- OrderBookDirectImpl (...)
```

多个订单簿可以使用当前 Router 的同一个 ObjectsPool。

这里的一个关键点是：对象池是 Router 级别的，而不是每个订单簿独立创建一个对象池。

## **4. 为什么对象池不是线程安全的？**

对象池的说明明确指出它不是线程安全的。

[image](https://www.google.com/s2/favicons?domain=https://github.itlym.cn\&sz=32)

GitHub



这并不是缺陷，而是与撮合引擎的线程模型有关。

同一个 MatchingEngineRouter 的订单簿由对应的 MatchingEngine 处理器顺序处理：

```
MatchingEngine Shard 0
        |
        v
MatchingEngineRouter 0
        |
        v
ObjectsPool 0
        |
        +-- OrderBook BTC-USDT
        +-- OrderBook ETH-USDT
```

不需要多个线程同时对同一个 ObjectsPool 执行 `get()` 和 `put()`。

这样可以避免：

- 锁竞争。
- CAS 原子操作。
- 并发队列管理成本。
- 对象池本身成为撮合热路径的性能瓶颈。

但需要注意：这个结论依赖于实际的线程调度和访问约束。不能因为对象池非线程安全，就认为任何调用方都可以任意访问它。

## **5. 对象池使用时需要注意的问题**

对象池有一个非常重要的约束：

**对象归还之后，原持有者必须停止使用该对象。**

例如：

```
objectsPool.put(ObjectsPool.DIRECT_ORDER, order);
```

归还后，该 `order` 可能马上被其他订单复用。

如果旧代码还持有引用并继续修改它，就可能污染新订单的数据。

因此，正确的生命周期应当是：

```
获取对象
  |
初始化对象
  |
使用对象
  |
从订单簿索引和链表中彻底移除
  |
归还对象
  |
不再访问旧引用
```

此外，池容量也不是订单簿的最大容量。池为空时仍然能够创建对象，只是失去复用收益。

## **6. 最终总结**

| 对比项  | ObjectsPool               | SharedPool        |
| ---- | ------------------------- | ----------------- |
| 主要用途 | 订单簿数据结构对象复用               | 成交事件链对象复用         |
| 典型对象 | DirectOrder、Bucket、ART 节点 | MatcherTradeEvent |
| 作用范围 | MatchingEngineRouter 本地   | 多个处理组件共享          |
| 主要目标 | 减少订单簿结构对象分配               | 减少成交事件对象分配        |
| 线程安全 | 非线程安全                     | 需结合其具体实现判断        |

**我的理解是：ObjectsPool 是 exchange-core 为撮合热路径设计的一项底层内存优化机制。**

它和 ART、DirectOrder、Bucket 一起构成订单簿的数据结构基础设施。

它真正解决的不是订单撮合算法本身，而是订单簿在高频新增、撤销、成交、价格档位变化过程中，如何尽可能减少对象分配和 GC 对延迟的影响。

后续最值得继续分析的是 `OrderBookDirectImpl#newOrderPlaceGtc`、`cancelOrder` 和 `tryMatchInstantly`，观察对象从池中获取、进入订单簿、被撮合，最后归还对象池的完整生命周期。