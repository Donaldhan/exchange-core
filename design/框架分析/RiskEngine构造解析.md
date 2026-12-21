# `RiskEngine#RiskEngine`**&#x20;构造函数源码分析**

**核心结论：**`RiskEngine`**&#x20;是交易所核心中的有状态风控与账户状态处理引擎。** 它不是简单的下单前余额校验器，而是按用户分片维护用户账户、持仓、交易品种配置、手续费统计等状态，并在订单处理前后分别承担资金预留与成交后资金/持仓结算。

本次分析以你的仓库 `Donaldhan/exchange-core` 当前 `master` 分支中的 `RiskEngine.java` 为准。源码文件：[RiskEngine.java](https://github.com/Donaldhan/exchange-core/blob/master/src/main/java/exchange/core2/core/processors/RiskEngine.java?utm_source=chatgpt.com)。

构造函数主要完成五件事：

1. 校验并初始化用户分片。
2. 创建本地持仓对象池。
3. 根据 Snapshot 恢复或初始化风控状态。
4. 创建二进制管理命令处理器。
5. 加载风控模式和保证金交易配置。

下面按源码执行顺序拆解。

## **一、构造函数签名与依赖**

```
public RiskEngine(
    final int shardId,
    final long numShards,
    final ISerializationProcessor serializationProcessor,
    final SharedPool sharedPool,
    final ExchangeConfiguration exchangeConfiguration)
```

| 参数                       | 作用                  |
| ------------------------ | ------------------- |
| `shardId`                | 当前 RiskEngine 的分片编号 |
| `numShards`              | RiskEngine 总分片数     |
| `serializationProcessor` | 负责 Snapshot 的加载与持久化 |
| `sharedPool`             | 共享对象池，供二进制命令处理等组件使用 |
| `exchangeConfiguration`  | 交易所初始化、风控、日志、报表等配置  |

注意：RiskEngine 按 **用户 UID** 分片，而 MatchingEngineRouter 按 **Symbol ID** 分片。两套分片维度不同，后续通过命令处理和事件处理协同工作。

## **二、第一步：校验分片数量**

```
if (Long.bitCount(numShards) != 1) {
    throw new IllegalArgumentException(
        "Invalid number of shards " + numShards
        + " - must be power of 2");
}
```

`Long.bitCount(numShards)` 统计二进制中 `1` 的数量。

只有 2 的幂次方才满足条件：

| `numShards` | 二进制  | 是否通过 |
| ----------- | ---- | ---- |
| 1           | 0001 | 是    |
| 2           | 0010 | 是    |
| 4           | 0100 | 是    |
| 8           | 1000 | 是    |
| 3           | 0011 | 否    |
| 6           | 0110 | 否    |

随后：

```
this.shardId = shardId;
this.shardMask = numShards - 1;
```

后续通过：

```
public boolean uidForThisHandler(final long uid) {
    return (shardMask == 0)
        || ((uid & shardMask) == shardId);
}
```

判断用户属于哪个风控分片。

例如：

- `numShards = 4`
- `shardMask = 3`
- `uid = 10001`
- `10001 & 3 = 1`

那么 UID 为 `10001` 的用户归属于 `shardId = 1`。

**设计目的：** 相同 UID 的账户和持仓状态始终由同一个 RiskEngine 分片处理，避免多个风控线程同时修改同一用户的账户余额和持仓。

注意，这不是普通的取模运算，而是利用分片数为 2 的幂次方，通过位运算完成分配。

## **三、第二步：初始化基础配置**

```
final InitialStateConfiguration initStateCfg =
    exchangeConfiguration.getInitStateCfg();

this.exchangeId = initStateCfg.getExchangeId();

this.folder = Paths.get(
    DiskSerializationProcessorConfiguration.DEFAULT_FOLDER);

this.serializationProcessor = serializationProcessor;
```

这里做了三件事：

- `initStateCfg`：读取初始化状态配置，包括 Snapshot ID、Exchange ID 等。
- `exchangeId`：保存交易所标识。
- `folder`：初始化默认持久化目录路径。
- `serializationProcessor`：保存状态持久化处理器。

值得注意的是：

```
private final String exchangeId; // TODO validate
private final Path folder;
```

在当前构造函数中，`exchangeId` 和 `folder` 被赋值，但并没有参与后续 Snapshot 加载逻辑。真正执行 Snapshot 加载的是 `serializationProcessor`。

## **四、第三步：创建本地 ObjectsPool**

```
final HashMap<Integer, Integer> objectsPoolConfig =
    new HashMap<>();

objectsPoolConfig.put(
    ObjectsPool.SYMBOL_POSITION_RECORD,
    1024 * 256);

this.objectsPool = new ObjectsPool(objectsPoolConfig);
```

这里仅配置了一种对象：

```
ObjectsPool.SYMBOL_POSITION_RECORD
```

预设容量为：

\\[ 1024 \times 256 = 262144 \\]

也就是最多缓存约 26 万个 `SymbolPositionRecord` 对象。

### **为什么需要对象池？**

`SymbolPositionRecord` 用来记录用户在某个合约交易品种上的持仓状态。

例如：

```
UserProfile
  ├── uid
  ├── accounts
  └── positions
       ├── BTC-USDT position
       ├── ETH-USDT position
       └── ...
```

当用户首次进行合约交易时，可能需要创建一个新的持仓记录：

```
position = objectsPool.get(
    ObjectsPool.SYMBOL_POSITION_RECORD,
    SymbolPositionRecord::new);
```

当持仓归零、记录被移除时：

```
objectsPool.put(
    ObjectsPool.SYMBOL_POSITION_RECORD,
    record);
```

这样可以重复利用对象，减少频繁创建和回收对象带来的 GC 压力。

这里有两个值得注意的设计点：

- 该对象池属于当前 RiskEngine 实例，不是所有 RiskEngine 共享一个池。
- 对象池容量不是最大持仓数量限制。池中没有可复用对象时，仍然可以创建新对象。

源码还有一个 TODO：

```
// TODO move to perf config
```

说明作者原本考虑将对象池容量配置迁移到性能配置中，而不是直接硬编码。

## **五、第四步：初始化风控 Debug 日志**

```
this.logDebug =
    exchangeConfiguration.getLoggingCfg()
        .getLoggingLevels()
        .contains(
            LoggingConfiguration.LoggingLevel.LOGGING_RISK_DEBUG);
```

这里根据日志配置决定是否开启风控 Debug 日志。

后续下单风控中，例如资金冻结金额计算、账户余额检查，会根据 `logDebug` 决定是否输出详细信息。

它只影响日志输出，不改变风控计算结果。

## **六、第五步：判断是否从 Snapshot 恢复**

这是构造函数中最重要的部分。

```
if (ISerializationProcessor.canLoadFromSnapshot(
        serializationProcessor,
        initStateCfg,
        shardId,
        MODULE_RE)) {
```

其中：

```
public static final ISerializationProcessor.SerializedModuleType MODULE_RE =
    ISerializationProcessor.SerializedModuleType.RISK_ENGINE;
```

这里表示当前加载的是 RiskEngine 模块的 Snapshot。

判断逻辑需要结合：

- 当前初始化配置；
- Snapshot ID；
- 当前模块类型 `RISK_ENGINE`；
- 当前分片 ID。

如果可以恢复，则进入 Snapshot 恢复流程；否则创建一套全新的风控状态。

### **6.1 Snapshot 加载**

```
final State state = serializationProcessor.loadData(
    initStateCfg.getSnapshotId(),
    MODULE_RE,
    shardId,
    bytesIn -> {
        ...
    });
```

这里有三个重要参数：

| 参数           | 含义                 |
| ------------ | ------------------ |
| `snapshotId` | 要恢复的 Snapshot 标识   |
| `MODULE_RE`  | 当前恢复模块为 RiskEngine |
| `shardId`    | 当前恢复的风控分片          |

`loadData()` 从持久化存储中读取指定分片的状态，并通过 Lambda 完成反序列化。

### **6.2 校验分片信息**

```
if (shardId != bytesIn.readInt()) {
    throw new IllegalStateException("wrong shardId");
}

if (shardMask != bytesIn.readLong()) {
    throw new IllegalStateException("wrong shardMask");
}
```

为什么要校验？

因为 Snapshot 中保存的是特定分片拓扑下的状态。

假设之前是：

```
RiskEngine 0
RiskEngine 1
RiskEngine 2
RiskEngine 3
```

现在启动时改成：

```
RiskEngine 0
RiskEngine 1
```

那么原来的用户分片归属关系可能已经发生变化。

直接将原分片状态恢复到新的拓扑中，可能造成用户数据归属错误。

因此，代码通过 `shardId` 和 `shardMask` 检查当前分片配置是否与 Snapshot 一致。

**架构意义：Snapshot 恢复不仅要保证数据完整，还要保证分片拓扑兼容。**

### **6.3 恢复 SymbolSpecificationProvider**

```
final SymbolSpecificationProvider
    symbolSpecificationProvider =
        new SymbolSpecificationProvider(bytesIn);
```

该组件负责维护交易品种定义。

例如：

- BTC/USDT 现货交易对；
- ETH/USDT 现货交易对；
- BTC/USDT 永续合约；
- 合约类型；
- 基础币种和计价币种；
- 精度、手续费率等交易参数。

RiskEngine 在下单风控时，需要根据 Symbol 获取对应的交易品种规格。

例如：

```
final CoreSymbolSpecification spec =
    symbolSpecificationProvider
        .getSymbolSpecification(cmd.symbol);
```

没有品种规格，就无法正确计算订单需要冻结的资金或合约保证金。

### **6.4 恢复 UserProfileService**

```
final UserProfileService userProfileService =
    new UserProfileService(bytesIn);
```

这是 RiskEngine 最核心的状态管理组件之一。

它维护用户信息，包括：

```
UserProfileService
  ├── UserProfile
  │    ├── uid
  │    ├── accounts
  │    ├── positions
  │    └── status
  └── ...
```

其中：

- `accounts`：用户各币种账户余额。
- `positions`：用户合约持仓。
- `status`：用户状态，例如正常、冻结等。

下单风控、余额调整、成交结算，都需要访问或修改这里的数据。

### **6.5 恢复 BinaryCommandsProcessor**

```
final BinaryCommandsProcessor binaryCommandsProcessor =
    new BinaryCommandsProcessor(
        this::handleBinaryMessage,
        this::handleReportQuery,
        sharedPool,
        exchangeConfiguration.getReportsQueriesCfg(),
        bytesIn,
        shardId);
```

这个组件主要处理二进制管理命令和报表查询。

两个回调非常关键：

| 回调                          | 作用        |
| --------------------------- | --------- |
| `this::handleBinaryMessage` | 处理二进制管理消息 |
| `this::handleReportQuery`   | 处理报表查询    |

例如，后续管理命令可能包括：

- 批量添加交易品种；
- 批量添加用户及初始账户余额。

报表查询则通过：

```
private <R extends ReportResult>
Optional<R> handleReportQuery(ReportQuery<R> reportQuery) {
    return reportQuery.process(this);
}
```

将查询交给具体的 ReportQuery 实现处理。

这里使用了 `sharedPool`，意味着 BinaryCommandsProcessor 可以使用共享对象池中的资源。

### **6.6 恢复 LastPriceCache**

```
final IntObjectHashMap<LastPriceCacheRecord>
    lastPriceCache =
        SerializationUtils.readIntHashMap(
            bytesIn,
            LastPriceCacheRecord::new);
```

`lastPriceCache` 保存每个交易品种最近的买一价和卖一价。

对应的数据结构：

```
public static class LastPriceCacheRecord {
    public long askPrice = Long.MAX_VALUE;
    public long bidPrice = 0L;
}
```

其中：

| 字段         | 含义    |
| ---------- | ----- |
| `askPrice` | 最近卖一价 |
| `bidPrice` | 最近买一价 |

它主要用于合约保证金和浮动盈亏计算。

例如：

```
position.estimateProfit(
    spec,
    lastPriceCache.get(recSymbol));
```

如果没有最新行情数据，就可能影响持仓盈亏和可用保证金的估算。

### **6.7 恢复费用及调整统计**

```
final IntLongHashMap fees =
    SerializationUtils.readIntLongHashMap(bytesIn);

final IntLongHashMap adjustments =
    SerializationUtils.readIntLongHashMap(bytesIn);

final IntLongHashMap suspends =
    SerializationUtils.readIntLongHashMap(bytesIn);
```

这三个 Map 分别维护：

| 字段            | 含义               |
| ------------- | ---------------- |
| `fees`        | 各币种累计手续费         |
| `adjustments` | 各币种累计余额调整统计      |
| `suspends`    | 各币种累计冻结/暂停相关调整统计 |

注意，这些是统计数据，不等同于用户账户余额。

例如，用户账户余额存储在 `UserProfileService` 中，而手续费累计统计在 `fees` 中。

### **6.8 组装 State**

```
return new State(
    symbolSpecificationProvider,
    userProfileService,
    binaryCommandsProcessor,
    lastPriceCache,
    fees,
    adjustments,
    suspends);
```

最后将恢复的状态包装成 `State` 对象。

构造函数再将其赋值给当前 RiskEngine：

```
this.symbolSpecificationProvider =
    state.symbolSpecificationProvider;

this.userProfileService =
    state.userProfileService;

this.binaryCommandsProcessor =
    state.binaryCommandsProcessor;

this.lastPriceCache =
    state.lastPriceCache;

this.fees = state.fees;
this.adjustments = state.adjustments;
this.suspends = state.suspends;
```

可以理解为：

**Snapshot 恢复的不是一个简单的账户余额文件，而是整个 RiskEngine 分片的运行状态。**

## **七、第六步：没有 Snapshot 时初始化全新状态**

如果：

```
ISerializationProcessor.canLoadFromSnapshot(...)
```

返回 `false`，则进入 `else` 分支。

```
this.symbolSpecificationProvider =
    new SymbolSpecificationProvider();

this.userProfileService =
    new UserProfileService();
```

创建全新的交易品种管理器和用户状态管理器。

然后：

```
this.binaryCommandsProcessor =
    new BinaryCommandsProcessor(
        this::handleBinaryMessage,
        this::handleReportQuery,
        sharedPool,
        exchangeConfiguration.getReportsQueriesCfg(),
        shardId);
```

创建新的二进制命令处理器。

最后初始化几个空集合：

```
this.lastPriceCache = new IntObjectHashMap<>();
this.fees = new IntLongHashMap();
this.adjustments = new IntLongHashMap();
this.suspends = new IntLongHashMap();
```

此时：

- 没有用户账户数据；
- 没有持仓数据；
- 没有交易品种数据；
- 没有历史行情缓存；
- 没有手续费统计数据。

这些状态会通过后续的初始化命令逐渐建立。

例如 `BatchAddAccountsCommand` 和 `BatchAddSymbolsCommand`。

## **八、第七步：读取风控和保证金交易配置**

构造函数最后：

```
final OrdersProcessingConfiguration ordersProcCfg =
    exchangeConfiguration.getOrdersProcessingCfg();

this.cfgIgnoreRiskProcessing =
    ordersProcCfg.getRiskProcessingMode()
        == OrdersProcessingConfiguration.RiskProcessingMode
            .NO_RISK_PROCESSING;

this.cfgMarginTradingEnabled =
    ordersProcCfg.getMarginTradingMode()
        == OrdersProcessingConfiguration.MarginTradingMode
            .MARGIN_TRADING_ENABLED;
```

这里初始化两个非常重要的开关。

### **8.1 是否跳过风控**

```
cfgIgnoreRiskProcessing
```

如果配置为：

```
RiskProcessingMode.NO_RISK_PROCESSING
```

则下单时会跳过实际资金预留检查。

不过要注意：这不代表完全不检查用户和交易品种。

从 `placeOrderRiskCheck()` 的执行顺序可以看到：

```
final UserProfile userProfile =
    userProfileService.getUserProfile(cmd.uid);

if (userProfile == null) {
    return CommandResultCode.AUTH_INVALID_USER;
}

final CoreSymbolSpecification spec =
    symbolSpecificationProvider.getSymbolSpecification(cmd.symbol);

if (spec == null) {
    return CommandResultCode.INVALID_SYMBOL;
}

if (cfgIgnoreRiskProcessing) {
    return CommandResultCode.VALID_FOR_MATCHING_ENGINE;
}
```

也就是说：

1. 仍然检查用户是否存在。
2. 仍然检查交易品种是否存在。
3. 跳过实际资金和保证金检查。

这是一个重要区别。

### **8.2 是否开启保证金交易**

```
cfgMarginTradingEnabled
```

决定是否支持合约保证金交易。

它会影响：

- 是否允许添加非现货交易品种；
- 是否允许合约下单；
- 是否创建和维护持仓记录；
- 是否计算合约保证金；
- 是否使用持仓浮动盈亏；
- 是否更新行情价格缓存。

例如：

```
if (!cfgMarginTradingEnabled) {
    return CommandResultCode.RISK_MARGIN_TRADING_DISABLED;
}
```

当用户提交合约订单时，如果没有开启保证金交易，会直接拒绝。

## **九、构造函数整体流程图**

**RiskEngine 构造函数**

校验 `numShards` 是否为 2 的幂次方

初始化 `shardId`、`shardMask`、`exchangeId`、序列化处理器

创建 `SYMBOL_POSITION_RECORD` 对象池

**判断是否存在可恢复的 RiskEngine Snapshot**

**有 Snapshot**

校验分片信息

恢复 SymbolSpecificationProvider

恢复 UserProfileService

恢复 BinaryCommandsProcessor

恢复 LastPriceCache

恢复 fees / adjustments / suspends

**无 Snapshot**

创建空状态

新建 SymbolSpecificationProvider

新建 UserProfileService

新建 BinaryCommandsProcessor

初始化空行情缓存

初始化空统计 Map

**读取风控配置**

cfgIgnoreRiskProcessing / cfgMarginTradingEnabled

**RiskEngine 初始化完成**

## **十、构造完成后，RiskEngine 在交易链路中做什么？**

理解构造函数，还需要把它放回整个交易命令执行链路中。

从职责上看，RiskEngine 的工作可以分成两个阶段：

**R1：下单前风控与资金预留**

1. 检查用户是否存在。
2. 检查交易品种是否存在。
3. 计算订单需要冻结的资金或保证金。
4. 检查余额或可用保证金。
5. 预留资金或增加持仓 pending hold。
6. 允许或拒绝订单进入撮合阶段。

**MatchingEngine：撮合**

处理订单簿、撮合成交，生成 MatcherTradeEvent 和市场数据。

**R2：成交后资金与持仓处理**

1. 处理成交事件、撤单事件和拒绝事件。
2. 释放未成交订单预留的资金。
3. 结算买卖双方账户余额。
4. 更新合约持仓、手续费和盈亏。
5. 根据最新市场数据更新价格缓存。

这里需要特别理解：**R1 和 R2 不是两个不同的 RiskEngine 类。** 它们是同一个 RiskEngine 实例承担的两个不同处理阶段。

构造函数创建的是风控分片实例，后续通过 `preProcessCommand()` 和 `handlerRiskRelease()` 分别完成这两类工作。RiskEngine 的公开方法和职责也可以在其 API 文档中交叉验证。

[image](https://www.google.com/s2/favicons?domain=https://www.javadoc.io\&sz=32)

javadoc.io+1



## **十一、关键设计点总结**

| 设计点                     | 核心作用                   | 架构价值         |
| ----------------------- | ---------------------- | ------------ |
| UID 分片                  | 同一用户固定归属一个 RiskEngine  | 避免账户状态并发冲突   |
| Snapshot 恢复             | 恢复完整风控状态               | 支持故障恢复       |
| 分片校验                    | 检查 shardId 和 shardMask | 防止错误拓扑恢复     |
| 对象池                     | 复用持仓记录                 | 降低 GC 压力     |
| UserProfileService      | 管理账户和持仓                | 风控核心状态       |
| LastPriceCache          | 缓存买一卖一价                | 支持浮动盈亏和保证金计算 |
| BinaryCommandsProcessor | 处理管理命令和报表查询            | 支持运行期管理与查询   |
| 风控配置                    | 控制风控和保证金功能             | 适配不同运行模式     |

**我认为这段构造函数最重要的三个设计思想是：**

1. **状态分片隔离：** RiskEngine 按 UID 分片，确保一个用户的账户和持仓状态由单个风控实例管理。
2. **状态可恢复：** 不仅恢复账户余额，还恢复品种配置、持仓、行情缓存和统计信息，保证恢复后的风控状态具有连续性。
3. **风控与撮合分离：** 下单前完成资金预留，撮合后完成资金释放和结算，形成交易处理的两个阶段。

另外，RiskEngine 中的 `UserProfileService` 和 `accounts` 是 exchange-core 内部的内存状态模型，不能直接等同于真实交易所的独立资金账本或持久化 Ledger。真实生产系统还需要处理数据库持久化、幂等、审计和对账等问题。

## **十二、建议下一步分析**

建议下一步深入：

`RiskEngine#preProcessCommand()`

它是 R1 风控阶段的入口，可以逐个分析：

- `PLACE_ORDER`：下单风控和资金预留。
- `ADD_USER`：用户初始化。
- `BALANCE_ADJUSTMENT`：余额调整。
- `SUSPEND_USER / RESUME_USER`：用户状态变更。
- `BINARY_DATA_COMMAND`：批量管理命令。
- `PERSIST_STATE_RISK`：风控状态持久化。

随后再分析 `placeOrderRiskCheck()`、`placeExchangeOrder()` 和 `canPlaceMarginOrder()`，就能完整理解现货与合约的资金预留机制。