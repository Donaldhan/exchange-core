`PerfLatencyJournaling#testLatencyMultiSymbolLargeJournaling` 的核心目的，是：

**在多交易对、大规模账户和订单簿状态下，开启磁盘 Journal，测量 Exchange Core 在不同命令提交速率下的处理延迟。**

它和刚才分析的 `PerfLatencyCommands#testLatencyMultiSymbolHuge` 有一个关键区别：

- `testLatencyMultiSymbolHuge`：重点观察超大规模状态下，逐条命令串行提交时的延迟。
- `testLatencyMultiSymbolLargeJournaling`：重点观察开启磁盘日志后，在持续输入命令的情况下，系统的延迟表现如何随 TPS 增长而变化。

因此，这个测试不仅考察撮合和风控，还把 Journal 持久化链路纳入了测试范围。

源码入口：[PerfLatencyJournaling.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/perf/PerfLatencyJournaling.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **1. 测试配置：4 个 ME、2 个 RE**

测试方法的核心代码：

```
@Test
public void testLatencyMultiSymbolLargeJournaling() {
    latencyTestImpl(
        PerformanceConfiguration.latencyPerformanceBuilder()
            .ringBufferSize(32 * 1024)
            .matchingEnginesNum(4)
            .riskEnginesNum(2)
            .msgsInGroupLimit(256)
            .build(),
        TestDataParameters.largeBuilder().build(),
        InitialStateConfiguration.cleanStartJournaling(
            ExchangeTestContainer.timeBasedExchangeId()
        ),
        SerializationConfiguration.DISK_JOURNALING,
        3
    );
}
```

逐项解释：

| 参数                       | 配置         | 作用                 |
| ------------------------ | ---------- | ------------------ |
| `ringBufferSize`         | 32,768     | Disruptor 环形缓冲区大小  |
| `matchingEnginesNum`     | 4          | 4 个撮合引擎            |
| `riskEnginesNum`         | 2          | 2 个风险引擎            |
| `msgsInGroupLimit`       | 256        | 消息分组上限             |
| `largeBuilder()`         | Large      | 使用大规模测试数据          |
| `cleanStartJournaling()` | 全新 Journal | 从干净状态启动并启用 Journal |
| `DISK_JOURNALING`        | 磁盘日志       | 开启磁盘持久化            |
| `warmupCycles`           | 3          | 正式测试前预热 3 轮        |

这里最关键的是最后两个持久化配置：

```
InitialStateConfiguration.cleanStartJournaling(...)
SerializationConfiguration.DISK_JOURNALING
```

它们共同决定测试不是普通内存模式，而是以磁盘 Journal 模式启动 Exchange Core。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **2. Large 数据规模：不是 Huge，但已经相当大**

`largeBuilder()` 的定义如下：

```
public static TestDataParametersBuilder largeBuilder() {
    return TestDataParameters.builder()
        .totalTransactionsNumber(3_000_000)
        .targetOrderBookOrdersTotal(3_000_000)
        .numAccounts(10_000_000)
        .currenciesAllowed(TestConstants.ALL_CURRENCIES)
        .numSymbols(50_000)
        .allowedSymbolTypes(ExchangeTestContainer.AllowedSymbolTypes.BOTH)
        .preFillMode(TestOrdersGeneratorConfig.PreFillMode.ORDERS_NUMBER);
}
```

数据规模：

| 参数                           | 数量     | 含义                |
| ---------------------------- | ------ | ----------------- |
| `totalTransactionsNumber`    | 300 万  | 每轮 benchmark 命令数量 |
| `targetOrderBookOrdersTotal` | 300 万  | 初始预填充挂单目标数量       |
| `numAccounts`                | 1000 万 | 币种账户数量            |
| `numSymbols`                 | 5 万    | 交易品种数量            |
| `currenciesAllowed`          | ALL    | 使用允许的全部币种         |
| `allowedSymbolTypes`         | BOTH   | 现货 + 期货合约         |

注意：这里的 `numAccounts` 是 Currency Account 数量，不是用户数量。测试数据生成器注释中说明，大约对应 300 万用户、1000 万币种账户。

这也意味着测试开始前，已经构建了一个有 5 万个交易品种、300 万笔初始挂单的大型交易所状态。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **3. 核心执行方法：latencyTestImpl()**

真正的压测逻辑在：

`LatencyTestsModule#latencyTestImpl()`

源码：[LatencyTestsModule.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/util/LatencyTestsModule.java?utm_source=chatgpt.com)。

它与上一题的 `individualLatencyTest()` 有很大区别。

### **3.1 初始化 Journal 模式的 Exchange Core**

```
final ExchangeTestContainer container =
    ExchangeTestContainer.create(
        performanceCfg,
        initialStateCfg,
        serializationCfg
    );
```

传入的三个配置分别控制：

- `performanceCfg`：引擎数量、Ring Buffer 等性能参数。
- `initialStateCfg`：启动时的初始状态。
- `serializationCfg`：序列化与持久化模式。

这里的 `DISK_JOURNALING` 表示使用磁盘 Journal。

Exchange Core 的 Journal 主要承担命令事件记录和恢复能力：在系统恢复时，可以结合 Snapshot 和 Journal 重放恢复状态。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



### **3.2 设置目标 TPS**

```
final int targetTps = 200_000;
final int targetTpsStep = 100_000;

final int warmupTps = 1_000_000;
```

这里设置了两个不同的阶段：

- 预热阶段：1,000,000 TPS。
- 正式测试：从 200,000 TPS 开始，每轮增加 100,000 TPS。

正式测试速率大致如下：

正式压测的目标提交速率，单位为 TPS；实际测试在中位延迟达到停止条件时提前结束。

030万60万90万120万200K300K400K500K600K700K800K900K1M

正式测试并不是固定只运行到 1M TPS，而是继续每轮增加 100K，直到触发中位延迟停止条件。

## **4. 每轮压测的具体过程**

这是理解整个测试的核心。

### **阶段一：加载初始状态**

```
container.loadSymbolsUsersAndPrefillOrdersNoLog(testDataFutures);

final TestOrdersGenerator.MultiSymbolGenResult genResult =
    testDataFutures.genResult.join();
```

这里将生成的交易品种、账户、初始余额、挂单加载进 Exchange Core。

接着取出 300 万条 benchmark 命令：

```
final List<ApiCommand> benchmarkCommands =
    genResult.getApiCommandsBenchmark().join();
```

这些命令不是在这一刻才随机生成的，而是由测试数据生成器提前准备好。

### **阶段二：注册完成回调**

```
final CountDownLatch latchBenchmark =
    new CountDownLatch(genResult.getBenchmarkCommandsSize());

final long[] plannedNs =
    new long[benchmarkCommands.size()];

final MutableInteger received =
    new MutableInteger(0);

container.setConsumer((cmd, seq) -> {
    final long latency =
        System.nanoTime() - plannedNs[received.value++];

    hdrRecorder.recordValue(
        Math.min(latency, Integer.MAX_VALUE)
    );

    latchBenchmark.countDown();
});
```

这段代码负责记录每一条命令的延迟。

有两个细节值得关注：

**第一，延迟从计划提交时间开始计算。**

```
System.nanoTime() - plannedNs[received.value++]
```

这里使用的是 `plannedNs`，而不是 Exchange Core 内部给命令设置的 `cmd.timestamp`。

所以它的测量包含：

- 计划提交时间到实际提交时间之间的调度偏差；
- 命令进入 Exchange Core 后的排队等待；
- 风控、撮合和 Journal 相关处理；
- 完成回调返回之前的处理时间。

因此这不是单纯的 Matcher 执行时间。

**第二，使用 CountDownLatch 等待所有命令完成。**

```
latchBenchmark.countDown();
```

主压测线程发送完 300 万条命令后：

```
latchBenchmark.await();
```

等待所有命令完成回调，再进行统计。

### **阶段三：按照固定间隔提交命令**

```
final int nanosPerCmd = 1_000_000_000 / tps;

long plannedTimestamp = System.nanoTime();

for (int i = 0; i < plannedNs.length; i++) {

    while (System.nanoTime() < plannedTimestamp) {
        // spin until its time to send next command
    }

    plannedNs[i] = plannedTimestamp;

    api.submitCommand(benchmarkCommands.get(i));

    plannedTimestamp += nanosPerCmd;
}
```

这里是该测试与上一题最大的差别。

假设目标 TPS 是 200,000：

\\[ \text{nanosPerCmd}=\frac{1,000,000,000}{200,000} =5,000ns \\]

即每隔 5 微秒提交一条命令。

当目标 TPS 为 1,000,000：

\\[ \text{nanosPerCmd}=1,000ns \\]

即每隔 1 微秒提交一条命令。

## **提交节奏示意**

以 200K TPS 为例，每 5 微秒计划提交一条命令

**C1**

+0μs

**C2**

+5μs

**C3**

+10μs

**C4**

+15μs

**C5**

+20μs

实际执行中，命令可能尚未完成，下一条命令就已经提交。因此会形成并发在途命令和处理队列。

这一点非常重要：

**它不是一条命令完成后再发送下一条，而是按照目标 TPS 持续发送。**

所以当系统处理速度跟不上提交速度时，排队等待时间就会逐渐增加，最终反映在延迟直方图中。

这也是它能观察持续负载下延迟退化的原因。

## **5. Journal 对延迟究竟有什么影响？**

这才是该测试与普通 `PerfLatency` 最值得比较的地方。

普通模式：

```
SerializationConfiguration.DEFAULT
```

Journal 模式：

```
SerializationConfiguration.DISK_JOURNALING
```

可以将处理链路概括为：

**API Command**

**Disruptor Pipeline**

**Journal / 风控与撮合处理阶段**

按实际 Pipeline 配置执行持久化记录与业务处理

**Command Completion Consumer**

需要特别纠正一个容易产生的误解：

**开启 DISK_JOURNALING，不等于每一条命令都同步等待磁盘 fsync 完成后才返回。**

README 对 Journal 的说明是批量写入磁盘。命令结果可能已经返回，而对应日志仍在 Journal 缓冲区中；如果此时进程异常退出，尚未刷盘的命令可能丢失。正常执行 `ExchangeCore.shutdown()` 会刷新待写入的 Journal 缓冲区。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub+1



所以这个测试测量的是开启 Journal 后的命令处理性能，而不是每条命令的同步持久化确认延迟。

对于真实交易所来说，这个区别非常重要：

- 命令被处理成功；
- 命令日志进入 Journal 缓冲区；
- 命令日志写入操作系统或磁盘；
- 命令日志达到应用要求的持久化确认级别；

这些不是同一个时刻。

## **6. 如何判断系统已经达到性能极限？**

每轮压测完成后：

```
final Histogram histogram =
    hdrRecorder.getIntervalHistogram();

log.info("{} {}",
    tag,
    LatencyTools.createLatencyReportFast(histogram));
```

这里使用 HDR Histogram 统计延迟分布。

例如可以关注：

| 指标    | 含义             |
| ----- | -------------- |
| P50   | 50% 命令延迟低于该值   |
| P90   | 90% 命令延迟低于该值   |
| P99   | 99% 命令延迟低于该值   |
| P99.9 | 99.9% 命令延迟低于该值 |
| Max   | 最大观测延迟         |

正式测试的停止条件：

```
return warmup ||
    histogram.getValueAtPercentile(50.0) < 10_000_000;
```

其中：

\\[ 10,000,000ns=10ms \\]

即正式测试时，如果 P50 达到或超过 10ms，就停止继续提高 TPS。

这意味着它是一个逐渐提高输入速率，观察延迟何时明显恶化的测试。

注意：停止条件使用的是 P50，而不是 P99。

## **7. 每轮结束还会做什么？**

```
// Check the final L2 order book for each symbol.
testDataFutures.coreSymbolSpecifications.join().forEach(
    symbol -> assertEquals(
        testDataFutures.getGenResult().join()
            .getGenResults().get(symbol.symbolId)
            .getFinalOrderBookSnapshot(),
        container.requestCurrentOrderBook(symbol.symbolId)
    )
);
```

这一段很重要。

它不仅记录性能，还检查每个交易品种最终的 L2 订单簿是否与测试数据生成器预期的最终状态一致。

也就是说，测试希望确认：

- 开启 Journal 后命令仍然按预期执行；
- 撮合状态没有偏离预期；
- 最终订单簿状态正确。

但源码也有两个明确的 TODO：

```
// TODO validate each command's result code.

// TODO compare events, balances, positions
```

因此不要把它理解成完整的资金、持仓和成交事件一致性测试。当前明确校验的是最终订单簿快照。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



每轮结束后还会：

```
container.resetExchangeCore();

System.gc();
Thread.sleep(500);
```

重置引擎、请求 GC，并等待 500ms，再开始下一轮。

## **8. 和上一题 Huge 测试的对比**

这是两种测试最重要的区别：

| 对比维度         | Huge Latency Commands | Large Latency Journaling |
| ------------ | --------------------- | ------------------------ |
| 主要目的         | 大规模状态下的单命令延迟          | 开启 Journal 后的持续负载延迟      |
| 初始挂单         | 3000 万                | 300 万                    |
| 账户           | 3300 万                | 1000 万                   |
| 交易品种         | 10 万                  | 5 万                      |
| Benchmark 命令 | 1000 万                | 300 万                    |
| RE           | 2                     | 2                        |
| ME           | 4                     | 4                        |
| Journal      | 默认关闭                  | 开启                       |
| 命令提交         | 一条完成再提交下一条            | 按目标 TPS 定时提交             |
| 重复次数         | 32 轮                  | 预热 3 轮，之后按 TPS 递增        |
| 结束条件         | 完成所有轮次                | P50 达到 10ms 或测试结束        |

## **9. 运行方式**

```
mvn "-Dtest=PerfLatencyJournaling#testLatencyMultiSymbolLargeJournaling" test
```

这个测试有较高的内存和磁盘 I/O 要求，尤其需要关注 Journal 目录所在磁盘的写入延迟、吞吐能力和剩余空间。

## **10. 从 CEX 架构角度，我认为最值得关注的三个问题**

1. **Journal 写入是否成为 Pipeline 的瓶颈？** 随 TPS 提高，磁盘写入、批量聚合和 Journal 线程调度会不会导致延迟明显上升？
2. **Journal 与业务处理之间的持久化边界在哪里？** 命令返回 SUCCESS 时，日志究竟处于缓冲区、操作系统页缓存，还是已经完成磁盘持久化？需要结合 Journal 实现追踪，不能只从这个测试推断。
3. **高负载下系统是否仍然保持状态一致性？** 测试校验了最终 L2 订单簿，但没有完整校验成交事件、余额、持仓和 Journal 重放结果。

**我建议下一步直接分析&#x20;**`DiskSerializationProcessor`**&#x20;和 Journal 写入线程。** 这样可以把这个测试中的延迟数据与实际的 Journal 批量写入、缓冲区刷新、命令完成时机联系起来，理解 Exchange Core 的持久化机制究竟如何影响交易延迟。