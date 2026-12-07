这个用例与前面分析的 `PerfLatencyCommands`、`PerfLatencyCommandsAvalanche` 有本质区别：它关注的不是单条命令的响应延迟，而是 **Exchange Core 在多交易对、中等规模数据集下，持续处理命令时能够达到的吞吐量（TPS）**。

分析时要特别区分三个指标：

- **提交速率**：测试程序向 Exchange Core 投递命令的速度。
- **处理吞吐量**：Exchange Core 实际完成处理的命令数 ÷ 测量时间。
- **单笔延迟**：一条命令从提交到完成回调的耗时。

`PerfThroughput` 的核心是第二项。下面结合测试配置和执行流程拆开看。

## **1. 测试入口与配置**

源码：

```
@Test
public void testThroughputMultiSymbolMedium() {
    ThroughputTestsModule.throughputTestImpl(
            PerformanceConfiguration.throughputPerformanceBuilder().build(),
            TestDataParameters.mediumBuilder().build(),
            InitialStateConfiguration.CLEAN_TEST,
            SerializationConfiguration.DEFAULT,
            25);
}
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

这里没有像前面几个测试那样覆盖性能配置，而是直接使用 `throughputPerformanceBuilder()` 的默认配置。

### **1.1 性能配置**

`PerformanceConfiguration.throughputPerformanceBuilder()`：

```
public static PerformanceConfigurationBuilder throughputPerformanceBuilder() {
    return builder()
            .ringBufferSize(64 * 1024)
            .matchingEnginesNum(4)
            .riskEnginesNum(2)
            .msgsInGroupLimit(4_096)
            .maxGroupDurationNs(4_000_000)
            .sendL2ForEveryCmd(false)
            .l2RefreshDepth(8)
            .threadFactory(new AffinityThreadFactory(
                    AffinityThreadFactory.ThreadAffinityMode
                        .THREAD_AFFINITY_ENABLE_PER_LOGICAL_CORE))
            .waitStrategy(CoreWaitStrategy.BUSY_SPIN)
            .binaryCommandsLz4CompressorFactory(
                    () -> LZ4Factory.fastestInstance().highCompressor())
            .orderBookFactory(
                    (IOrderBook.ConfiguredOrderBookFactory) OrderBookDirectImpl::new);
}
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

| 参数                 | 配置                    | 作用                |
| ------------------ | --------------------- | ----------------- |
| RingBuffer         | 65,536                | Disruptor 环形缓冲区容量 |
| Matching Engine    | 4                     | 4 个撮合引擎           |
| Risk Engine        | 2                     | 2 个风控引擎           |
| msgsInGroupLimit   | 4,096                 | 消息分组处理上限          |
| maxGroupDurationNs | 4ms                   | 消息分组最大时间参数        |
| sendL2ForEveryCmd  | false                 | 不为每条成功命令发送 L2     |
| l2RefreshDepth     | 8                     | 常规 L2 更新深度        |
| Wait Strategy      | BUSY_SPIN             | 忙等待               |
| Thread Factory     | AffinityThreadFactory | 线程亲和性             |
| OrderBook          | DirectImpl            | 使用高性能订单簿          |

几个配置值得重点理解。

**第一，4 个 ME + 2 个 RE。**

这意味着测试不是单撮合引擎的单交易对场景，而是通过多个 Matching Engine 和 Risk Engine 分担工作。

**第二，BUSY_SPIN。**

线程在等待任务时持续自旋，而不是阻塞休眠。

优点是降低线程唤醒和上下文切换带来的延迟；缺点是持续消耗 CPU。因此运行时需要给测试留出足够的 CPU 资源。

**第三，msgsInGroupLimit=4096。**

相比延迟测试中较小的分组上限，这里提高到 4096，目的是让 Pipeline 能够积累和批量处理更多消息，从而提高吞吐量。

**第四，DirectImpl。**

使用 `OrderBookDirectImpl`，而不是偏重简单实现的 `OrderBookNaiveImpl`。

这也是吞吐量测试的重要前提：使用性能优化后的订单簿实现。

## **2. 测试数据规模：Medium 到底有多大？**

`TestDataParameters.mediumBuilder()`：

```
public static TestDataParametersBuilder mediumBuilder() {
    return TestDataParameters.builder()
            .totalTransactionsNumber(3_000_000)
            .targetOrderBookOrdersTotal(1_000_000)
            .numAccounts(3_300_000)
            .currenciesAllowed(TestConstants.ALL_CURRENCIES)
            .numSymbols(10_000)
            .allowedSymbolTypes(ExchangeTestContainer.AllowedSymbolTypes.BOTH)
            .preFillMode(TestOrdersGeneratorConfig.PreFillMode.ORDERS_NUMBER);
}
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

**Medium 测试数据规模**

# **10,000**

交易对 Symbols

# **3,300,000**

Currency Accounts

# **1,000,000**

预填充挂单目标数量

# **3,000,000**

Benchmark Commands

约 100 万用户、330 万个币种账户，现货与期货混合工作负载。

具体解释：

| 参数                         | 含义             |
| -------------------------- | -------------- |
| totalTransactionsNumber    | 300 万条基准命令     |
| targetOrderBookOrdersTotal | 目标预填充 100 万笔挂单 |
| numAccounts                | 330 万个币种账户     |
| numSymbols                 | 10,000 个交易对    |
| currenciesAllowed          | 所有测试币种         |
| allowedSymbolTypes         | 现货 + 期货        |
| preFillMode                | 按订单数量预填充       |

这里需要区分：

- `numAccounts=3_300_000` 是币种账户规模，不是用户数量。
- 300 万条 `Benchmark Commands` 是测试命令数，不代表 300 万笔都是真实成交。
- 100 万是订单簿预填充目标，不是最终订单簿永远固定有 100 万笔挂单。

源码注释也将这个场景描述为约 100 万用户、330 万个币种账户、100 万笔挂单和 1 万个交易对。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **3. 测试执行流程**

真正的测试逻辑不在 `PerfThroughput`，而在：

`ThroughputTestsModule#throughputTestImpl`

源码核心逻辑：

```
public static void throughputTestImpl(
        final PerformanceConfiguration performanceCfg,
        final TestDataParameters testDataParameters,
        final InitialStateConfiguration initialStateCfg,
        final SerializationConfiguration serializationCfg,
        final int iterations) {

    final ExchangeTestContainer.TestDataFutures testDataFutures =
            ExchangeTestContainer.prepareTestDataAsync(testDataParameters, 1);

    try (final ExchangeTestContainer container =
                 ExchangeTestContainer.create(
                         performanceCfg, initialStateCfg, serializationCfg)) {

        final float avgMt = container.executeTestingThread(
                () -> (float) IntStream.range(0, iterations)
                        .mapToObj(j -> {

                            container.loadSymbolsUsersAndPrefillOrdersNoLog(
                                    testDataFutures);

                            final float perfMt = container.benchmarkMtps(
                                    testDataFutures.getGenResult()
                                            .join()
                                            .apiCommandsBenchmark.join());

                            log.info("{} MT/s", perfMt);

                            assertTrue(container.totalBalanceReport()
                                    .isGlobalBalancesAllZero());

                            testDataFutures.coreSymbolSpecifications.join()
                                    .forEach(symbol ->
                                            assertEquals(
                                                testDataFutures.getGenResult()
                                                    .join()
                                                    .getGenResults()
                                                    .get(symbol.symbolId)
                                                    .getFinalOrderBookSnapshot(),
                                                container.requestCurrentOrderBook(
                                                    symbol.symbolId)));

                            container.resetExchangeCore();
                            System.gc();

                            return perfMt;
                        })
                        .mapToDouble(x -> x)
                        .average()
                        .orElse(0));

        log.info("Average: {} MT/s", avgMt);
    }
}
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

可以把整体流程理解为：

**准备测试数据（异步）**

生成 Symbols、Users、Accounts、订单和基准命令

**启动 Exchange Core**

CLEAN_TEST + DEFAULT Serialization

**循环执行 25 轮**

每轮重新加载测试状态

① 加载 10,000 个交易对

② 初始化用户和币种账户

③ 预填充约 100 万笔订单

④ 提交 300 万条 Benchmark Commands

⑤ 统计吞吐量 MT/s

⑥ 检查余额和订单簿状态

⑦ Reset Exchange Core + GC

**计算 25 轮平均吞吐量**

注意：测试数据只生成一次，之后重复使用；但每轮会重新初始化交易所状态、用户账户和订单簿。

## **4. 核心指标：MT/s 是怎么计算的？**

这是理解这个测试最重要的代码。

`ExchangeTestContainer#benchmarkMtps()`：

```
public float benchmarkMtps(
        final List<ApiCommand> apiCommandsBenchmark) {

    final long tStart = System.currentTimeMillis();

    getApi().submitCommandsSync(apiCommandsBenchmark);

    final long tDuration =
            System.currentTimeMillis() - tStart;

    return apiCommandsBenchmark.size()
            / (float) tDuration
            / 1000.0f;
}
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

公式：

\\[ MT/s = \frac{N}{T\_{ms}\times 1000} \\]

其中：

- \\(N\\)：基准命令数量。
- \\(T\_{ms}\\)：整个批次处理完成所花费的毫秒数。
- MT/s：Million Transactions per Second，这里的 transactions 实际上按命令数量统计。

举个例子：

假设 300 万条命令耗时 2,000ms：

\\[ MT/s=\frac{3,000,000}{2,000\times1000} =1.5 \\]



1.5 MT/s

&#x20;即每秒约处理 150 万条命令。



再看几组假设数据：

| 300 万命令耗时 | 吞吐量      |
| --------- | -------- |
| 1,000ms   | 3.0 MT/s |
| 1,500ms   | 2.0 MT/s |
| 2,000ms   | 1.5 MT/s |
| 3,000ms   | 1.0 MT/s |
| 5,000ms   | 0.6 MT/s |

**这里的计时包括&#x20;**`submitCommandsSync()`**&#x20;的同步提交和等待处理完成的过程。**

所以它不是简单统计 API 方法的执行速度，而是测量一批命令经过 Exchange Core 后完成处理的整体速度。

另外，这里使用 `System.currentTimeMillis()`，时间粒度是毫秒，不是纳秒级。

## **5. 为什么每轮都要检查余额和订单簿？**

这段代码非常重要：

```
assertTrue(
    container.totalBalanceReport().isGlobalBalancesAllZero()
);
```

以及：

```
testDataFutures.coreSymbolSpecifications.join()
        .forEach(symbol ->
                assertEquals(
                    expectedFinalOrderBook,
                    container.requestCurrentOrderBook(symbol.symbolId)
                ));
```

它实际上是在防止性能测试只追求速度，却没有保证撮合正确性。

### **5.1 检查全局余额**

`isGlobalBalancesAllZero()` 检查的是全局余额守恒。

也就是说：

\\[ \text{所有账户余额} +\text{订单冻结资金} +\text{手续费} +\text{调整项} +\text{其他统计项}=0 \\]

这不是要求每个用户的余额为零，而是检查整个系统的资产总量是否平衡。

### **5.2 检查所有交易对的最终订单簿**

每个交易对都有预先生成的预期最终 L2 快照。

执行完 300 万条命令后，再读取实际订单簿：

```
container.requestCurrentOrderBook(symbol.symbolId)
```

与预期结果比较。

这可以检查：

- GTC 挂单是否正确。
- Cancel 是否正确移除订单。
- Move 是否正确改变价格位置。
- Reduce 是否正确减少订单数量。
- 成交之后订单簿剩余数量是否正确。

但有个边界：源码注释明确写着：

```
// TODO compare events, balances, positions
```

因此，它并没有完整验证每条命令产生的事件、每个用户余额和每个期货持仓的逐项正确性。

这是一种有价值的性能测试正确性检查，但不能把它等同于完整的业务一致性测试。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **6. 为什么要执行 25 轮？**

测试入口传入：

```
25
```

因此：

```
IntStream.range(0, iterations)
```

会执行 25 次。

每轮：

1. 重建 Symbols、用户账户和订单簿状态。
2. 执行相同的 300 万条基准命令。
3. 统计本轮 MT/s。
4. 校验余额和订单簿。
5. Reset Exchange Core。
6. 触发 `System.gc()`。

最终：

```
.mapToDouble(x -> x)
.average()
.orElse(0)
```

得到 25 轮的算术平均值。

这里没有取最小值，也没有计算 P50、P99 或 P99.9。

与前面延迟测试不同，这里并不关心每一笔命令的耗时分布，而是关心每一轮整体处理速度。

## **7. 和之前几个性能测试的区别**

把你目前看的几个测试放在一起比较：

| 测试                                                                     | 规模                        | 主要测试目标                 | 测量方式         |
| ---------------------------------------------------------------------- | ------------------------- | ---------------------- | ------------ |
| `PerfLatencyCommands#testLatencyMultiSymbolHuge`                       | 10 万 Symbols、3,000 万预填充订单 | 超大状态下的单条命令延迟           | 逐条提交、逐条等待    |
| `PerfLatencyCommandsAvalanche#testLatencyMultiSymbolLargeAvalancheIOC` | 5,000 Symbols、大额 IOC      | 大额 IOC 撮合延迟            | 逐条提交、逐条等待    |
| `PerfLatencyJournaling#testLatencyMultiSymbolLargeJournaling`          | 5 万 Symbols、磁盘 Journal    | Journal 场景下的延迟和 TPS 阶梯 | 按目标 TPS 连续提交 |
| `PerfThroughput#testThroughputMultiSymbolMedium`                       | 1 万 Symbols、100 万预填充订单    | 多交易对整体吞吐量              | 批量提交、等待完成    |

还有一个很重要的差异：

`PerfThroughput` 使用：

```
submitCommandsSync(apiCommandsBenchmark)
```

一次性提交整个命令集合，并等待全部处理完成。

它没有像之前的延迟测试一样，每条命令完成后才允许提交下一条，也没有对每条命令单独记录 latency。

因此，这个测试更接近持续批量负载下的系统处理能力。

## **8. 这个测试的局限性**

从真实交易所架构的角度，我认为有四个地方需要特别注意。

**第一，测的是命令吞吐量，不是成交吞吐量。**

300 万条命令可能包含：

- GTC 下单
- IOC 下单
- Cancel
- Reduce
- Move

一条命令可能不产生成交，也可能产生多笔成交。

所以不能将 MT/s 直接理解为每秒撮合成交的订单数量。

**第二，不包含真实网络和业务网关开销。**

测试从 Exchange Core API 开始，不包含：

- REST / WebSocket / FIX 网关
- 用户鉴权
- 网络传输
- API 限流
- 外部资产服务
- 外部行情推送

因此它主要反映 Exchange Core 内部命令处理能力。

**第三，批量提交会影响吞吐量。**

它一次提交大量命令，能够让 Pipeline 有足够的任务处理空间，但这不完全等于真实交易所客户端随机到达的流量模式。

**第四，没有测量尾延迟。**

吞吐量高并不意味着 P99 延迟一定低。

比如一个系统可能平均每秒处理 200 万条命令，但部分命令因为撮合拥塞而出现较高延迟。

因此需要结合 `PerfLatency`、`PerfHiccups` 等测试一起判断。

## **9. 我建议你重点理解的源码链路**

如果从交易所架构师的角度研究这个测试，我建议重点看下面几个方法：

| 优先级 | 源码位置                                       | 研究重点                |
| --- | ------------------------------------------ | ------------------- |
| 1   | `ThroughputTestsModule#throughputTestImpl` | 测试循环和校验逻辑           |
| 2   | `ExchangeTestContainer#benchmarkMtps`      | 批量提交与吞吐量计算          |
| 3   | `ExchangeApi#submitCommandsSync`           | 批量命令如何进入 Disruptor  |
| 4   | `ExchangeCore`                             | Pipeline 如何组织多个处理阶段 |
| 5   | `GroupingProcessor`                        | 消息分组、批量处理机制         |
| 6   | `RiskEngine`                               | 多个 RE 如何处理用户风险      |
| 7   | `MatchingEngineRouter`                     | 多个 ME 如何分配交易对       |
| 8   | `OrderBookDirectImpl`                      | 订单簿热路径性能            |

**最值得研究的是&#x20;**`msgsInGroupLimit=4096`**&#x20;与&#x20;**`maxGroupDurationNs=4_000_000`**&#x20;的配合，以及 4 个 Matching Engine 如何分担 10,000 个交易对。**

这两个问题能帮助你理解 Exchange Core 为什么可以通过 Pipeline 分阶段处理和批量化提高吞吐量。

运行命令：

```
mvn "-Dtest=PerfThroughput#testThroughputMultiSymbolMedium" test
```

源码参考：[PerfThroughput.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/test/java/exchange/core2/tests/perf/PerfThroughput.java?utm_source=chatgpt.com)、[ThroughputTestsModule.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/test/java/exchange/core2/tests/util/ThroughputTestsModule.java?utm_source=chatgpt.com)、[PerformanceConfiguration.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java?utm_source=chatgpt.com)、[ExchangeTestContainer.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java?utm_source=chatgpt.com)。