`exchange.core2.core.ExchangeCore#ExchangeCore` 是整个交易撮合核心的**组装入口**。它最重要的工作不是执行订单撮合，而是根据配置创建各类引擎和处理器，并将它们组织成一条基于 Disruptor 的多阶段并行处理流水线。

先说明源码范围：目前能够读取到的是 `exchange-core/exchange-core` 上游仓库的 `ExchangeCore.java`，其构造函数结构完整可见；此前提到的 `Donaldhan/exchange-core` fork 无法直接核实。因此，下面按可读取的这份实现分析，不把 fork 的潜在改动当成已经确认的事实。源码入口：[ExchangeCore.java](https://github.com/exchange-core/exchange-core/blob/master/src/main/java/exchange/core2/core/ExchangeCore.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://gitextract.com\&sz=32)

GitExtract



## **一、构造函数整体做了什么？**

从源码看，构造函数主要完成以下 10 件事情：

输入

**ExchangeConfiguration + resultsConsumer**

**1. 读取配置**

Performance / Serialization

**2. 创建 Disruptor**

RingBuffer / WaitStrategy

**3. 创建 ExchangeApi**

对外命令入口

**4. 创建序列化处理器**

Journal / Snapshot

**5. 创建 SharedPool**

对象复用

**6. 创建异常处理器**

DisruptorExceptionHandler

**7. 创建 MatchingEngine**

撮合引擎分片

**8. 创建 RiskEngine**

风险引擎分片

**9. 组装 Disruptor 处理流水线**

Grouping → Journal / Risk R1 → Matching → Risk R2 → Results

**10. 关联 R1 / R2，关闭引擎加载线程池**

完成核心组件装配，等待 startup()

## **二、逐段源码解析**

### **1. 读取性能配置**

```
this.exchangeConfiguration = exchangeConfiguration;

final PerformanceConfiguration perfCfg =
        exchangeConfiguration.getPerformanceCfg();

final int ringBufferSize = perfCfg.getRingBufferSize();
final ThreadFactory threadFactory = perfCfg.getThreadFactory();

final CoreWaitStrategy coreWaitStrategy = perfCfg.getWaitStrategy();
```

首先保存总配置对象，然后提取性能配置。

这里重点获取三个参数：

| 配置               | 作用               |
| ---------------- | ---------------- |
| `ringBufferSize` | Disruptor 环形队列容量 |
| `threadFactory`  | 创建处理线程           |
| `waitStrategy`   | 消费线程等待新事件的策略     |

**关键点：** 这些参数直接影响命令入口的缓冲能力、线程创建方式以及处理器的 CPU 等待行为。

### **2. 创建 Disruptor 和 RingBuffer**

```
this.disruptor = new Disruptor<>(
        OrderCommand::new,
        ringBufferSize,
        threadFactory,
        ProducerType.MULTI,
        coreWaitStrategy.getDisruptorWaitStrategyFactory().get());

this.ringBuffer = disruptor.getRingBuffer();
```

这是整个构造函数最基础的设施。

几个关键参数：

- `OrderCommand::new`：RingBuffer 中每个槽位使用 `OrderCommand` 对象。
- `ringBufferSize`：环形队列容量。
- `threadFactory`：创建 Disruptor 消费线程。
- `ProducerType.MULTI`：支持多个生产者并发提交命令。
- `WaitStrategy`：决定消费者如何等待可处理的事件。

为什么使用 `MULTI`？

因为交易系统可能有多个 Gateway 或业务线程同时提交订单、撤单、用户管理等命令。

RingBuffer 的主要作用是承接这些并发命令，再由后续处理器按照序列号消费。

**需要注意：** RingBuffer 不是撮合引擎，也不是订单簿，它只是命令事件的传递和缓冲设施。

### **3. 创建 ExchangeApi**

```
this.api = new ExchangeApi(
        ringBuffer,
        perfCfg.getBinaryCommandsLz4CompressorFactory().get());
```

这里创建对外 API。

ExchangeApi 的核心职责是：

1. 接收外部调用的交易命令。
2. 将命令转换为 `OrderCommand`。
3. 发布到 RingBuffer。
4. 通过命令序列号管理异步结果回调。

例如：

```
placeNewOrder()
      |
      v
构建 OrderCommand
      |
      v
RingBuffer.publishEvent()
      |
      v
Disruptor 处理流水线
```

另外，这里传入了 LZ4 压缩器工厂，用于二进制命令相关处理。

**关键点：ExchangeApi 是命令生产端，ExchangeCore 构建的处理器是命令消费端。**

### **4. 创建序列化处理器**

```
final SerializationConfiguration serializationCfg =
        exchangeConfiguration.getSerializationCfg();

serializationProcessor =
        serializationCfg.getSerializationProcessorFactory()
                .apply(exchangeConfiguration);
```

这里根据序列化配置创建实际的序列化处理器。

它主要涉及：

- Journal：记录命令事件。
- Snapshot：持久化某一时刻的核心状态。
- Journal Replay：通过历史日志恢复状态。

这里有一个重要的设计点：

**构造函数只创建序列化处理器，并没有在这里执行 Journal Replay。**

真正的恢复逻辑放在后面的 `startup()` 中。

### **5. 创建 SharedPool 对象池**

```
final int poolInitialSize =
        (matchingEnginesNum + riskEnginesNum) * 8;

final int chainLength = EVENTS_POOLING ? 1024 : 1;

final SharedPool sharedPool =
        new SharedPool(
                poolInitialSize * 4,
                poolInitialSize,
                chainLength);
```

这里创建共享对象池，供 MatchingEngine、RiskEngine 等组件复用对象。

参数计算：

\\[ poolInitialSize=(M+R)\times 8 \\]

其中：

- \\(M\\)：MatchingEngine 数量。
- \\(R\\)：RiskEngine 数量。

当前源码：

```
public static final boolean EVENTS_POOLING = false;
```

因此：

```
chainLength = 1;
```

这里需要注意：`poolInitialSize` 是按照引擎数量计算的，不是订单数量，也不是 RingBuffer 容量。

对象池的目的主要是减少频繁创建对象带来的 GC 压力。

### **6. 创建 Disruptor 异常处理器**

```
final DisruptorExceptionHandler<OrderCommand> exceptionHandler =
        new DisruptorExceptionHandler<>("main", (ex, seq) -> {
            log.error("Exception thrown on sequence={}", seq, ex);

            ringBuffer.publishEvent(SHUTDOWN_SIGNAL_TRANSLATOR);

            disruptor.shutdown();
        });

disruptor.setDefaultExceptionHandler(exceptionHandler);
```

这里给 Disruptor 设置默认异常处理器。

当处理器执行命令发生异常时：

1. 记录异常及对应的 sequence。
2. 向 RingBuffer 发布 `SHUTDOWN_SIGNAL`。
3. 调用 `disruptor.shutdown()`。

为什么要这么做？

因为交易核心对状态一致性要求非常高。

如果某条命令在处理过程中发生未预期异常，不能简单地忽略异常后继续处理后续命令，否则可能导致风险状态和订单状态不一致。

这里的异常处理体现了一个重要原则：

**核心处理链路发生严重异常时，优先停止处理，而不是带着不确定的状态继续运行。**

### **7. 创建 MatchingEngine 和 RiskEngine**

这是构造函数中非常重要的一段。

先创建加载线程池：

```
final ExecutorService loaderExecutor =
        Executors.newFixedThreadPool(
                matchingEnginesNum + riskEnginesNum,
                threadFactory);
```

线程池大小：

\\[ Threads=M+R \\]

接着异步创建 MatchingEngine：

```
final Map<Integer, CompletableFuture<MatchingEngineRouter>>
        matchingEngineFutures =
        IntStream.range(0, matchingEnginesNum)
                .boxed()
                .collect(Collectors.toMap(
                        shardId -> shardId,
                        shardId -> CompletableFuture.supplyAsync(
                                () -> new MatchingEngineRouter(
                                        shardId,
                                        matchingEnginesNum,
                                        serializationProcessor,
                                        orderBookFactory,
                                        sharedPool,
                                        exchangeConfiguration),
                                loaderExecutor)));
```

每个 MatchingEngineRouter 都有一个 `shardId`。

例如：

```
matchingEnginesNum = 4

MatchingEngineRouter
  ├── shardId = 0
  ├── shardId = 1
  ├── shardId = 2
  └── shardId = 3
```

每个 MatchingEngineRouter 负责相应的交易对分片。

接着创建 RiskEngine：

```
final Map<Integer, CompletableFuture<RiskEngine>>
        riskEngineFutures =
        IntStream.range(0, riskEnginesNum)
                .boxed()
                .collect(Collectors.toMap(
                        shardId -> shardId,
                        shardId -> CompletableFuture.supplyAsync(
                                () -> new RiskEngine(
                                        shardId,
                                        riskEnginesNum,
                                        serializationProcessor,
                                        sharedPool,
                                        exchangeConfiguration),
                                loaderExecutor)));
```

例如：

```
riskEnginesNum = 2

RiskEngine
  ├── shardId = 0
  └── shardId = 1
```

RiskEngine 主要负责用户账户、资金风险检查及成交后的账户处理。

随后通过：

```
CompletableFuture::join
```

等待所有引擎创建完成，并提取实际对象。

这里需要区分两个概念：

- **构造引擎对象**：在 `loaderExecutor` 中并行完成。
- **引擎处理命令**：后续由 Disruptor 的事件处理线程执行。

也就是说，`loaderExecutor` 是初始化阶段使用的线程池，并不是实际撮合线程池。

### **8. 创建 MatchingEngine 事件处理器**

```
final EventHandler<OrderCommand>[] matchingEngineHandlers =
        matchingEngineFutures.values().stream()
                .map(CompletableFuture::join)
                .map(mer -> (EventHandler<OrderCommand>)
                        (cmd, seq, eob) -> mer.processOrder(seq, cmd))
                .toArray(ExchangeCore::newEventHandlersArray);
```

这里将 MatchingEngineRouter 包装成 Disruptor 的 `EventHandler`。

处理逻辑非常简单：

```
mer.processOrder(seq, cmd);
```

但有一个重要细节：

**多个 MatchingEngineRouter 会作为多个事件处理器参与同一条 RingBuffer 消费链。**

每个引擎内部根据自己的分片逻辑决定是否处理当前命令。

不是每个撮合引擎都独立接收一份生产者命令，也不是一个订单会被所有引擎重复撮合。

### **9. 组装 Disruptor 核心处理流水线**

这是整个构造函数最值得深入理解的地方。

源码将命令处理拆成多个阶段：

```
GroupingProcessor
       |
       +----------------------+
       |                      |
       v                      v
 Journal                 Risk R1
       |                      |
       |                      v
       |                 MatchingEngine
       |                      |
       +----------------------+
                              |
                              v
                           Risk R2
                              |
                              v
                           Results
```

上面是概念示意，下面按照源码实际依赖关系展开。

**第一阶段：Grouping Processor**

```
final EventHandlerGroup<OrderCommand> afterGrouping =
        disruptor.handleEventsWith(
                (rb, bs) -> new GroupingProcessor(
                        rb,
                        rb.newBarrier(bs),
                        perfCfg,
                        coreWaitStrategy,
                        sharedPool));
```

GroupingProcessor 是流水线的第一个处理阶段。

它负责命令分组相关的处理，为后续阶段提供分组信息。

这里要注意：它不是撮合引擎，也不是风险引擎。

**第二阶段：Journal 和 Risk R1 并行**

Journal：

```
boolean enableJournaling = serializationCfg.isEnableJournaling();

final EventHandler<OrderCommand> jh =
        enableJournaling
                ? serializationProcessor::writeToJournal
                : null;

if (enableJournaling) {
    afterGrouping.handleEventsWith(jh);
}
```

如果开启 Journal，就在 Grouping 之后添加日志处理器。

Risk R1：

```
riskEngines.forEach((idx, riskEngine) ->
        afterGrouping.handleEventsWith(
                (rb, bs) -> {
                    final TwoStepMasterProcessor r1 =
                            new TwoStepMasterProcessor(
                                    rb,
                                    rb.newBarrier(bs),
                                    riskEngine::preProcessCommand,
                                    exceptionHandler,
                                    coreWaitStrategy,
                                    "R1_" + idx);

                    procR1.add(r1);
                    return r1;
                }));
```

Risk R1 执行：

```
riskEngine.preProcessCommand
```

主要负责撮合前风险处理，例如：

- 用户及交易权限相关检查。
- 资金可用性检查。
- 订单所需资金预留。
- 保证金及风险检查。

为什么叫 R1？

因为风险处理被拆成两个阶段：

| 阶段 | 主要职责             |
| -- | ---------------- |
| R1 | 撮合前风险检查、资金预处理    |
| R2 | 撮合后的风险处理、资金释放或结算 |

这样做可以将风险处理与撮合处理组合成有明确依赖关系的流水线。

**第三阶段：MatchingEngine**

```
disruptor.after(procR1.toArray(
        new TwoStepMasterProcessor[0]))
        .handleEventsWith(matchingEngineHandlers);
```

这里是整个流水线非常关键的依赖关系：

MatchingEngine 必须等待所有 Risk R1 处理器完成。

也就是说：

```
Grouping
   |
   v
Risk R1
   |
   v
MatchingEngine
```

为什么？

因为订单进入撮合之前，必须先完成对应的风险检查和资金预处理。

否则可能出现订单已经成交，但资金预留尚未完成的情况。

**第四阶段：Risk R2**

```
final EventHandlerGroup<OrderCommand> afterMatchingEngine =
        disruptor.after(matchingEngineHandlers);

riskEngines.forEach((idx, riskEngine) ->
        afterMatchingEngine.handleEventsWith(
                (rb, bs) -> {
                    final TwoStepSlaveProcessor r2 =
                            new TwoStepSlaveProcessor(
                                    rb,
                                    rb.newBarrier(bs),
                                    riskEngine::handlerRiskRelease,
                                    exceptionHandler,
                                    "R2_" + idx);

                    procR2.add(r2);
                    return r2;
                }));
```

R2 依赖 MatchingEngine 完成。

具体处理方法：

```
riskEngine.handlerRiskRelease
```

它负责撮合完成后的风险处理，包括根据撮合结果处理预留资金、释放剩余资金等。

这一点非常重要：

**R1 处理的是撮合前风险，R2 处理的是撮合后风险，两者不是重复执行同一份逻辑。**

**第五阶段：ResultsHandler**

```
final EventHandlerGroup<OrderCommand> mainHandlerGroup =
        enableJournaling
                ? disruptor.after(arraysAddHandler(
                        matchingEngineHandlers, jh))
                : afterMatchingEngine;

final ResultsHandler resultsHandler =
        new ResultsHandler(resultsConsumer);

mainHandlerGroup.handleEventsWith((cmd, seq, eob) -> {
    resultsHandler.onEvent(cmd, seq, eob);
    api.processResult(seq, cmd);
});
```

这里创建最终结果处理器。

它主要负责：

- 调用外部传入的 `resultsConsumer`。
- 处理命令执行结果。
- 将结果通知给 ExchangeApi。
- 完成相关异步回调。

注意一个容易忽略的细节：

ResultsHandler 的依赖是 MatchingEngine 和 Journal（开启时），**源码没有把 R2 作为它的直接前置依赖**。

因此不能简单地认为整个流水线是严格串行的：

```
R1 → ME → R2 → Results
```

实际情况是：

```
                         +----> R2
                         |
Grouping → R1 → ME ------+
                         |
                         +----> Results
                                  ^
                                  |
                         Journal（开启时）
```

R2 和 ResultsHandler 在 Disruptor 的依赖关系中可以并行执行。

这是分析交易核心时特别值得注意的设计细节：**事件处理器的依赖图，才是真正决定执行先后关系的依据，而不是代码书写顺序。**

### **10. 关联 R1 / R2，关闭加载线程池**

```
IntStream.range(0, riskEnginesNum)
        .forEach(i -> procR1.get(i)
                .setSlaveProcessor(procR2.get(i)));
```

这里将同一个 RiskEngine 对应的 R1 和 R2 处理器关联起来。

```
RiskEngine[0]
   ├── R1[0]
   └── R2[0]

RiskEngine[1]
   ├── R1[1]
   └── R2[1]
```

为什么要关联？

因为 TwoStepMasterProcessor 和 TwoStepSlaveProcessor 是一组配合工作的处理器。

R1 是 Master，R2 是 Slave，两者需要协调两阶段风险处理。

最后关闭加载线程池：

```
loaderExecutor.shutdown();
loaderExecutor.awaitTermination(1, TimeUnit.SECONDS);
```

此时 MatchingEngine、RiskEngine 等组件已经创建完成，不再需要初始化线程池。

注意，关闭的是 `loaderExecutor`，不是 Disruptor 的消费线程。

## **三、构造函数和 startup() 的边界**

这一点需要特别强调。

构造函数完成的是**组件创建和流水线装配**，并不意味着交易核心已经正式开始处理命令。

源码中：

```
public synchronized void startup() {
    if (!started) {
        log.debug("Starting disruptor...");
        disruptor.start();
        started = true;

        serializationProcessor
            .replayJournalFullAndThenEnableJouraling(
                exchangeConfiguration.getInitStateCfg(),
                api);
    }
}
```

可以分成两个步骤：

| 步骤                                          | 行为                       |
| ------------------------------------------- | ------------------------ |
| `disruptor.start()`                         | 启动处理器线程                  |
| `replayJournalFullAndThenEnableJouraling()` | 根据初始化配置恢复历史状态并处理 Journal |

因此，完整生命周期是：

```
ExchangeCore.builder().build()
             |
             v
       ExchangeCore 构造
             |
             v
      创建引擎和处理器
             |
             v
       组装处理流水线
             |
             v
          startup()
             |
             v
       启动 Disruptor
             |
             v
       Snapshot / Journal 恢复
             |
             v
       进入正常交易处理
```

源码还提供 `getApi()`，用于获取同一个 ExchangeApi 实例。

[image](https://www.google.com/s2/favicons?domain=https://gitextract.com\&sz=32)

GitExtract



## **四、关键设计点总结**

| 设计点                    | 关键意义                |
| ---------------------- | ------------------- |
| Disruptor + RingBuffer | 高性能命令事件传递           |
| MULTI Producer         | 支持多个 Gateway 并发提交命令 |
| MatchingEngine 分片      | 多交易对并行处理            |
| RiskEngine 分片          | 用户账户及风险处理并行化        |
| SharedPool             | 减少对象分配及 GC 压力       |
| Journal                | 支持事件持久化及恢复          |
| GroupingProcessor      | 命令分组与处理协调           |
| Risk R1 / R2           | 将撮合前风险处理与撮合后风险处理拆开  |
| ResultsHandler         | 汇总处理结果并通知外部         |
| startup()              | 真正启动处理线程并恢复状态       |

**我认为这段构造函数最值得掌握的是三个架构思想：**

1. **引擎分片：** MatchingEngine 和 RiskEngine 都可以配置多个实例，通过分片实现多核并行处理。
2. **流水线并行：** Journal、Risk、Matching、Results 不是简单串行执行，而是通过 Disruptor 的依赖关系组织并行处理。
3. **风险两阶段处理：** R1 负责撮合前的风险检查和资金预处理，R2 负责撮合后的风险处理，保证交易状态和资金状态能够按照正确顺序衔接。

对交易所核心架构而言，`ExchangeCore` 本身更像一个**交易引擎容器和流水线装配器**。真正值得继续深挖的，是 `RiskEngine#preProcessCommand`、`MatchingEngineRouter#processOrder`、`RiskEngine#handlerRiskRelease` 三个方法之间的资金状态流转关系。

建议下一步沿着这三个方法，逐步解析一笔限价单从资金预留、订单撮合到成交后资金处理的完整过程。