# **MatchingEngineRouter 构造函数源码分析**

先给出核心结论：`MatchingEngineRouter` 是 **撮合引擎分片（Shard）的路由与状态管理组件**。它不是具体的订单簿撮合器，而是负责为当前分片准备订单簿集合、二进制命令处理器、对象池、序列化恢复能力，以及撮合相关配置。

它的构造函数有一个很重要的设计：**优先从 Snapshot 恢复当前 Shard 的撮合状态；如果没有可用 Snapshot，则创建空的订单簿集合和全新的二进制命令处理器。**

以下按 Donaldhan 仓库当前 `master` 分支的实际源码分析。

源码：[MatchingEngineRouter.java](https://github.com/Donaldhan/exchange-core/blob/master/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java?utm_source=chatgpt.com)。

## **1. 构造函数与参数**

```
public MatchingEngineRouter(
        final int shardId,
        final long numShards,
        final ISerializationProcessor serializationProcessor,
        final IOrderBook.OrderBookFactory orderBookFactory,
        final SharedPool sharedPool,
        final ExchangeConfiguration exchangeCfg)
```

| 参数                       | 作用                            |
| ------------------------ | ----------------------------- |
| `shardId`                | 当前 MatchingEngineRouter 的分片编号 |
| `numShards`              | 撮合分片总数                        |
| `serializationProcessor` | 负责 Snapshot / Journal 持久化和恢复  |
| `orderBookFactory`       | 创建具体订单簿实例                     |
| `sharedPool`             | 提供可复用的 MatcherTradeEvent 对象链  |
| `exchangeCfg`            | 交易所整体配置                       |

可以把它理解为：一个 `MatchingEngineRouter` 对应一个撮合分片，管理分配给该分片的多个 Symbol 订单簿。

## **2. 第一步：校验分片数量**

```
if (Long.bitCount(numShards) != 1) {
    throw new IllegalArgumentException(
        "Invalid number of shards " + numShards
        + " - must be power of 2");
}
```

这里要求 `numShards` 必须是 2 的幂，例如：

- 1
- 2
- 4
- 8
- 16

不允许 3、5、6、10 等数量。

原因在于后续使用位运算进行分片路由，而不是取模运算。

```
this.shardId = shardId;
this.shardMask = numShards - 1;
```

例如：

| numShards | shardMask |
| --------- | --------- |
| 1         | 0         |
| 2         | 1         |
| 4         | 3         |
| 8         | 7         |
| 16        | 15        |

后面通过：

```
private boolean symbolForThisHandler(final long symbol) {
    return (shardMask == 0)
        || ((symbol & shardMask) == shardId);
}
```

判断一个 Symbol 应该由哪个分片处理。

例如 `numShards = 4`：

```
shardMask = 4 - 1 = 3

symbol = 100
100 & 3 = 0  -> shard 0

symbol = 101
101 & 3 = 1  -> shard 1

symbol = 102
102 & 3 = 2  -> shard 2

symbol = 103
103 & 3 = 3  -> shard 3
```

因此，Symbol ID 的低位决定其所属分片。

**关键点：** 这不是动态负载均衡，而是基于 Symbol ID 的确定性分片。相同 Symbol 的订单会进入同一个撮合分片，从而保证同一订单簿由单个撮合处理器顺序处理。

## **3. 第二步：读取初始状态配置**

```
final InitialStateConfiguration initStateCfg =
        exchangeCfg.getInitStateCfg();

this.exchangeId = initStateCfg.getExchangeId();
this.folder = Paths.get(
        DiskSerializationProcessorConfiguration.DEFAULT_FOLDER);
```

这里做了两件事：

1. 从初始状态配置中读取 `exchangeId`。
2. 将默认持久化目录转换为 `Path`，保存到 `folder`。

需要注意：当前构造函数只是保存了这两个值，**没有在这里创建 Snapshot 文件、Journal 文件，也没有执行恢复文件扫描**。实际的 Snapshot 加载由后续的 `serializationProcessor.loadData()` 完成。

另外，`folder` 在当前构造函数中被赋值，但从本类展示的代码来看，并没有参与后续订单簿初始化。不要把它理解成这里已经打开了持久化目录。

## **4. 第三步：初始化分片和订单簿相关基础设施**

```
this.shardId = shardId;
this.shardMask = numShards - 1;
this.serializationProcessor = serializationProcessor;
this.orderBookFactory = orderBookFactory;

this.eventsHelper =
        new OrderBookEventsHelper(sharedPool::getChain);
```

这里初始化了四个关键字段。

| 字段                       | 职责              |
| ------------------------ | --------------- |
| `shardId`                | 当前分片编号          |
| `shardMask`              | Symbol 分片路由掩码   |
| `serializationProcessor` | Snapshot 持久化与恢复 |
| `orderBookFactory`       | 订单簿创建工厂         |
| `eventsHelper`           | 处理订单簿事件及成交事件对象链 |

重点看：

```
new OrderBookEventsHelper(sharedPool::getChain)
```

这里传入的是 `sharedPool::getChain` 方法引用。

意味着 `OrderBookEventsHelper` 需要 MatcherTradeEvent 对象链时，可以通过共享对象池获取，而不是每次都重新创建一批对象。

这是一种典型的撮合热路径优化：

- 减少对象分配。
- 降低 GC 压力。
- 复用成交事件对象。
- 减少撮合过程中的内存分配抖动。

这里的 `eventsHelper` 会在后面创建具体订单簿时继续传入。

## **5. 第四步：初始化日志配置**

```
this.loggingCfg = exchangeCfg.getLoggingCfg();

this.logDebug = loggingCfg.getLoggingLevels()
        .contains(
            LoggingConfiguration.LoggingLevel
                .LOGGING_MATCHING_DEBUG);
```

这里保存日志配置，并判断是否开启 Matching Debug 日志。

需要留意：

`loggingCfg` 后续会传递给订单簿工厂：

```
orderBookFactory.create(
    spec,
    objectsPool,
    eventsHelper,
    loggingCfg);
```

所以它不仅仅用于 `MatchingEngineRouter` 自身的日志，也会影响具体订单簿的日志行为。

`logDebug` 是单独缓存的布尔值，避免后续频繁从配置集合中查询。

## **6. 第五步：初始化订单簿对象池**

```
final HashMap<Integer, Integer> objectsPoolConfig =
        new HashMap<>();

objectsPoolConfig.put(ObjectsPool.DIRECT_ORDER, 1024 * 1024);
objectsPoolConfig.put(ObjectsPool.DIRECT_BUCKET, 1024 * 64);
objectsPoolConfig.put(ObjectsPool.ART_NODE_4, 1024 * 32);
objectsPoolConfig.put(ObjectsPool.ART_NODE_16, 1024 * 16);
objectsPoolConfig.put(ObjectsPool.ART_NODE_48, 1024 * 8);
objectsPoolConfig.put(ObjectsPool.ART_NODE_256, 1024 * 4);

this.objectsPool = new ObjectsPool(objectsPoolConfig);
```

这是构造函数中非常值得关注的一段。

它为当前 MatchingEngineRouter 创建一个**本地对象池**。

各对象池配置的初始数量

| 对象类型            | 数量        | 用途          |
| --------------- | --------- | ----------- |
| `DIRECT_ORDER`  | 1,048,576 | 订单对象        |
| `DIRECT_BUCKET` | 65,536    | 价格档位 Bucket |
| `ART_NODE_4`    | 32,768    | ART 节点      |
| `ART_NODE_16`   | 16,384    | ART 节点      |
| `ART_NODE_48`   | 8,192     | ART 节点      |
| `ART_NODE_256`  | 4,096     | ART 节点      |

这些对象类型与 `OrderBookDirectImpl` 使用的数据结构有关。

例如：

- `DIRECT_ORDER`：订单簿中的订单节点。
- `DIRECT_BUCKET`：价格档位对应的订单集合。
- `ART_NODE_*`：Adaptive Radix Tree 的不同节点类型，用于高效组织和查询价格、订单等索引数据。

这里有三个关键设计点：

**第一，每个 MatchingEngineRouter 都有自己的 ObjectsPool。**

如果有 4 个 MatchingEngineRouter，就会分别创建 4 个本地对象池，而不是所有撮合分片共享一个大对象池。

**第二，对象池配置是固定写在代码中的。**

源码也留有：

```
// initialize object pools // TODO move to perf config
```

说明作者原本考虑将对象池参数迁移到 `PerformanceConfiguration`，但当前实现仍然是硬编码。

**第三，这些配置是池的初始容量配置，不代表系统最多只能存在这么多订单。**

对象池是否能够扩容、对象如何回收，需要继续查看 `ObjectsPool` 的实现，不能直接把这些数字理解成撮合系统的容量上限。

## **7. 第六步：判断是否从 Snapshot 恢复**

这是整个构造函数最重要的部分。

```
if (ISerializationProcessor.canLoadFromSnapshot(
        serializationProcessor,
        initStateCfg,
        shardId,
        MODULE_ME)) {
```

这里判断当前分片是否存在可加载的 Snapshot。

其中：

```
public static final
ISerializationProcessor.SerializedModuleType MODULE_ME =
    ISerializationProcessor.SerializedModuleType
        .MATCHING_ENGINE_ROUTER;
```

表示当前恢复的是 MatchingEngineRouter 模块的数据。

注意，Snapshot 是按照模块和分片进行组织的。这里传入 `shardId`，意味着恢复的是当前分片自己的撮合状态。

### **7.1 有 Snapshot：加载当前分片状态**

```
final DeserializedData deserialized =
    serializationProcessor.loadData(
        initStateCfg.getSnapshotId(),
        ISerializationProcessor.SerializedModuleType
            .MATCHING_ENGINE_ROUTER,
        shardId,
        bytesIn -> {
            ...
        });
```

加载时有三个核心参数：

| 参数           | 含义                      |
| ------------ | ----------------------- |
| `snapshotId` | 要恢复的 Snapshot 编号        |
| `MODULE_ME`  | MatchingEngineRouter 模块 |
| `shardId`    | 当前撮合分片编号                |

真正的反序列化逻辑通过 Lambda 完成。

### **7.2 校验分片信息**

```
if (shardId != bytesIn.readInt()) {
    throw new IllegalStateException("wrong shardId");
}

if (shardMask != bytesIn.readLong()) {
    throw new IllegalStateException("wrong shardMask");
}
```

为什么要校验这两个字段？

因为 Snapshot 中保存的撮合状态必须与当前运行实例的分片拓扑匹配。

例如：

```
Snapshot:
    shardId = 1
    shardMask = 3

当前实例:
    shardId = 1
    shardMask = 3

结果：允许恢复
```

如果当前实例变成：

```
shardId = 1
shardMask = 7
```

就会因为 `shardMask` 不一致而拒绝恢复。

这意味着：

**当前实现要求恢复时的分片编号和分片掩码与 Snapshot 保持一致。**

例如原来 4 个 MatchingEngineRouter，不能直接通过加载原 Snapshot 就变成 8 个分片。

这是一个非常重要的运维约束：调整 `matchingEnginesNum` 可能涉及重新初始化状态或专门的数据迁移，而不是简单修改配置后启动。

### **7.3 恢复 BinaryCommandsProcessor**

```
final BinaryCommandsProcessor bcp =
    new BinaryCommandsProcessor(
        this::handleBinaryMessage,
        this::handleReportQuery,
        sharedPool,
        exchangeCfg.getReportsQueriesCfg(),
        bytesIn,
        shardId + 1024);
```

这里创建一个新的 `BinaryCommandsProcessor`，并通过 `bytesIn` 恢复它的内部状态。

构造参数可以理解为：

| 参数                          | 作用              |
| --------------------------- | --------------- |
| `this::handleBinaryMessage` | 处理二进制管理命令       |
| `this::handleReportQuery`   | 处理报告查询          |
| `sharedPool`                | 共享对象池           |
| `getReportsQueriesCfg()`    | 报告查询配置          |
| `bytesIn`                   | 从 Snapshot 恢复状态 |
| `shardId + 1024`            | 当前分片对应的处理器 ID   |

这里的 `shardId + 1024` 是当前源码使用的 ID 计算方式，不应简单理解为全局唯一性保证；需要结合其他 Processor 的 ID 分配方式理解。

BinaryCommandsProcessor 负责处理的管理类命令包括后面能看到的：

- `BatchAddSymbolsCommand`
- `BatchAddAccountsCommand`

它与普通订单撮合命令是不同的处理路径。

### **7.4 恢复订单簿集合**

```
final IntObjectHashMap<IOrderBook> ob =
    SerializationUtils.readIntHashMap(
        bytesIn,
        bytes -> IOrderBook.create(
            bytes,
            objectsPool,
            eventsHelper,
            loggingCfg));
```

这是第二个核心恢复动作。

它从 Snapshot 中恢复：

```
symbolId -> IOrderBook
```

也就是当前 Shard 所管理的全部订单簿。

恢复每一个订单簿时，都会传入：

- `objectsPool`
- `eventsHelper`
- `loggingCfg`

这说明恢复后的订单簿会继续使用当前 MatchingEngineRouter 创建的本地对象池和事件处理器，而不是恢复旧进程中的对象引用。

最后将两部分恢复结果封装：

```
return DeserializedData.builder()
    .binaryCommandsProcessor(bcp)
    .orderBooks(ob)
    .build();
```

并赋值：

```
this.binaryCommandsProcessor =
    deserialized.binaryCommandsProcessor;

this.orderBooks = deserialized.orderBooks;
```

因此 Snapshot 恢复的主要内容是：

1. BinaryCommandsProcessor 状态。
2. 当前分片所有订单簿的状态。

注意：Snapshot 中保存的是订单簿和处理器的可序列化业务状态，不是 Java 线程、对象池引用或 Disruptor 运行状态。

## **8. 第七步：没有 Snapshot 时初始化空状态**

```
} else {
    this.binaryCommandsProcessor =
        new BinaryCommandsProcessor(
            this::handleBinaryMessage,
            this::handleReportQuery,
            sharedPool,
            exchangeCfg.getReportsQueriesCfg(),
            shardId + 1024);

    this.orderBooks = new IntObjectHashMap<>();
}
```

如果没有可加载的 Snapshot，就走这里。

主要做两件事：

**1. 创建全新的 BinaryCommandsProcessor**

```
new BinaryCommandsProcessor(...)
```

这里没有传入 `bytesIn`，因此不是从 Snapshot 恢复，而是初始化一个新的处理器。

**2. 创建空订单簿集合**

```
this.orderBooks = new IntObjectHashMap<>();
```

此时：

```
orderBooks = {}
```

还没有任何交易对的订单簿。

这点容易产生误解：

**MatchingEngineRouter 构造完成，不代表交易对和订单簿已经创建完成。**

订单簿是在后续处理 `BatchAddSymbolsCommand` 时创建的。

### **Snapshot 恢复与全新初始化对比**

| 项目                      | 有 Snapshot    | 无 Snapshot |
| ----------------------- | ------------- | ---------- |
| BinaryCommandsProcessor | 从 Snapshot 恢复 | 新建         |
| orderBooks              | 恢复历史订单簿       | 创建空 Map    |
| 历史挂单                    | 保留            | 不存在        |
| 历史订单簿状态                 | 保留            | 不存在        |
| 对象池                     | 当前进程新建        | 当前进程新建     |
| eventsHelper            | 当前进程新建        | 当前进程新建     |

这体现了一个很重要的设计：

Snapshot 恢复的是业务状态，而不是整个 Java 运行环境。

## **9. 第八步：读取保证金交易配置**

```
final OrdersProcessingConfiguration ordersProcCfg =
    exchangeCfg.getOrdersProcessingCfg();

this.cfgMarginTradingEnabled =
    ordersProcCfg.getMarginTradingMode()
        == OrdersProcessingConfiguration.MarginTradingMode
            .MARGIN_TRADING_ENABLED;
```

这里决定当前撮合引擎是否允许保证金交易品种。

后面在添加 Symbol 时会使用：

```
if (spec.type != SymbolType.CURRENCY_EXCHANGE_PAIR
        && !cfgMarginTradingEnabled) {
    log.warn("Margin symbols are not allowed: {}", spec);
}
```

也就是说：

- `CURRENCY_EXCHANGE_PAIR`：现货交易对。
- 其他 Symbol 类型：需要考虑保证金交易模式是否开启。

这里值得特别注意：**当前代码只记录 Warning，并没有直接拒绝添加 Symbol。**

所以不能把这个配置理解为严格的交易品种注册拦截机制。真正是否允许交易，还需要结合 RiskEngine 和订单处理逻辑继续分析。

## **10. 第九步：读取行情发布配置**

```
final PerformanceConfiguration perfCfg =
    exchangeCfg.getPerformanceCfg();

this.cfgSendL2ForEveryCmd =
    perfCfg.isSendL2ForEveryCmd();

this.cfgL2RefreshDepth =
    perfCfg.getL2RefreshDepth();
```

这里读取两个配置。

| 配置                  | 含义                       |
| ------------------- | ------------------------ |
| `sendL2ForEveryCmd` | 是否每条成功执行的相关命令都生成 L2 行情快照 |
| `l2RefreshDepth`    | L2 行情快照的深度               |

后续 `processMatchingCommand()` 会使用：

```
if ((cfgSendL2ForEveryCmd || (cmd.serviceFlags & 1) != 0)
        && cmd.command != OrderCommandType.ORDER_BOOK_REQUEST
        && cmd.resultCode == CommandResultCode.SUCCESS) {

    cmd.marketData =
        orderBook.getL2MarketDataSnapshot(cfgL2RefreshDepth);
}
```

这里的行为是：

1. 当前命令必须是成功执行的撮合命令。
2. 必须开启每条命令发送 L2，或者命令携带了 L2 请求标记。
3. 排除 `ORDER_BOOK_REQUEST`。
4. 从当前订单簿生成指定深度的 L2 快照。
5. 将行情数据放入 `cmd.marketData`，供后续处理器使用。

它并不是直接向外部行情服务推送数据，而是把快照挂载到当前命令上，交由后续流水线处理。

这与之前分析的 `GroupingProcessor` 中 L2 请求标记形成了联系：

```
GroupingProcessor
    |
    | 设置 cmd.serviceFlags = 1
    v
MatchingEngineRouter
    |
    | 生成 L2 快照
    v
cmd.marketData
    |
    v
后续处理器
```

## **11. 把构造函数放到整个系统中理解**

结合 `ExchangeCore` 的构造逻辑，可以看到 MatchingEngineRouter 是按分片并行创建的。

例如：

```
IntStream.range(0, matchingEnginesNum)
    .mapToObj(shardId ->
        CompletableFuture.supplyAsync(
            () -> new MatchingEngineRouter(
                shardId,
                matchingEnginesNum,
                serializationProcessor,
                orderBookFactory,
                sharedPool,
                exchangeConfiguration),
            loaderExecutor))
```

假设：

```
matchingEnginesNum = 4
```

那么会创建：

**Matching Engine Shards**

**Router 0**

shardId = 0

orderBooks

**Router 1**

shardId = 1

orderBooks

**Router 2**

shardId = 2

orderBooks

**Router 3**

shardId = 3

orderBooks

每个 Router 都有独立的订单簿 Map、本地对象池、BinaryCommandsProcessor 和事件辅助组件；共享 SharedPool 与序列化处理器。

各分片通过 `symbol & shardMask` 选择自己负责的交易品种。

所以系统不是：

```
一个交易对 = 一个 MatchingEngineRouter
```

而是：

```
一个 MatchingEngineRouter
    |
    +-- BTC-USDT OrderBook
    +-- ETH-USDT OrderBook
    +-- SOL-USDT OrderBook
    +-- ...
```

多个 Symbol 的订单簿分布到有限数量的 Router 上。

这与 exchange-core 的整体多核流水线设计一致：不同 CPU 核心负责不同的处理阶段或账户、订单簿分片。

[image](https://www.google.com/s2/favicons?domain=https://exchange-core.github.io\&sz=32)

exchange-core.github.io+1



## **12. 构造函数的完整执行流程**

```
MatchingEngineRouter 构造
        |
        v
1. 校验 numShards 必须是 2 的幂
        |
        v
2. 初始化 exchangeId / folder
        |
        v
3. 初始化 shardId / shardMask
        |
        v
4. 初始化 serializationProcessor
   orderBookFactory / eventsHelper
        |
        v
5. 初始化 loggingCfg
        |
        v
6. 创建当前分片的 ObjectsPool
        |
        v
7. 判断是否可以从 Snapshot 恢复
        |
        +------------------------+
        |                        |
        v                        v
    有 Snapshot               无 Snapshot
        |                        |
        v                        v
 校验 shardId/mask          创建新的 BinaryCommandsProcessor
        |                        |
        v                        v
 恢复 BinaryCommandsProcessor 创建空 orderBooks
        |
        v
 恢复全部 OrderBook
        |
        +------------+-----------+
                     |
                     v
8. 初始化保证金交易配置
                     |
                     v
9. 初始化 L2 行情配置
                     |
                     v
             构造完成
```

## **13. 关键设计点总结**

| 设计点            | 核心意义                              |
| -------------- | --------------------------------- |
| 2 的幂分片         | 利用位运算实现低成本 Symbol 路由              |
| Symbol 固定分片    | 同一个订单簿由一个 Router 负责               |
| 本地 ObjectsPool | 减少撮合热路径对象分配与 GC                   |
| SharedPool     | 复用成交事件对象链                         |
| Snapshot 恢复    | 恢复订单簿和 BinaryCommandsProcessor 状态 |
| 分片校验           | 防止使用不匹配的分片拓扑恢复状态                  |
| 延迟创建订单簿        | Router 初始化与交易品种注册解耦               |
| L2 配置          | 控制行情快照的生成频率和深度                    |

**我认为这段代码最值得关注的是三个架构思想：**

1. **分片隔离：** 按 Symbol ID 分片，每个分片维护自己的订单簿集合，避免多个撮合线程同时修改同一个订单簿。
2. **状态恢复：** Snapshot 按模块、按 Shard 恢复，恢复后的订单簿重新绑定当前进程的对象池和事件处理器。
3. **性能优化：** 通过本地对象池、共享事件对象池、IntObjectHashMap 和位运算，尽量减少撮合核心路径上的内存分配和额外开销。

## **14. 下一步建议**

建议接下来分析：

`MatchingEngineRouter#processOrder`

它是这个类真正的运行时入口，可以继续沿着下面的调用链理解撮合过程：

```
MatchingEngineRouter#processOrder
        |
        +-- PLACE_ORDER
        +-- CANCEL_ORDER
        +-- MOVE_ORDER
        +-- REDUCE_ORDER
        +-- ORDER_BOOK_REQUEST
        |
        v
processMatchingCommand
        |
        v
IOrderBook.processCommand
        |
        v
OrderBookDirectImpl
        |
        v
订单簿撮合 / MatcherTradeEvent
```

这一步会把前面分析的构造初始化、分片路由和对象池，与真正的订单撮合逻辑连接起来。