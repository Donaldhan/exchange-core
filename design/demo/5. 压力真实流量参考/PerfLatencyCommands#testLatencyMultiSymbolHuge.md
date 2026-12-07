`PerfLatencyCommands#testLatencyMultiSymbolHuge` 是 Exchange Core 的**超大规模、多交易对场景下的单命令延迟压测**。

它与之前看到的 `PerfThroughput` 不同：这里不是尽可能连续提交命令来测最大吞吐量，而是一次只让一条命令处于执行中，重点观察在庞大的用户、账户、交易对和订单簿状态下，单条命令经过风险处理与撮合处理需要多长时间。

源码注释明确写了：每轮 300 万条 benchmark commands、one command in flight at a time；配置为 2 个 Risk Engine、4 个 Matching Engine。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **1. 压测规模：Huge 到底有多大？**

`testLatencyMultiSymbolHuge()` 调用的是：

```
individualLatencyTest(
    PerformanceConfiguration.latencyPerformanceBuilder()
        .ringBufferSize(64 * 1024)
        .matchingEnginesNum(4)
        .riskEnginesNum(2)
        .msgsInGroupLimit(256)
        .build(),
    TestDataParameters.hugeBuilder().build(),
    InitialStateConfiguration.CLEAN_TEST
);
```

其中 `hugeBuilder()` 定义了以下数据规模：

| 参数                           | 配置值            | 含义                       |
| ---------------------------- | -------------- | ------------------------ |
| `totalTransactionsNumber`    | 10,000,000     | 每轮生成 1000 万条压测命令         |
| `targetOrderBookOrdersTotal` | 30,000,000     | 预填充 3000 万笔挂单            |
| `numAccounts`                | 33,000,000     | 3300 万个 Currency Account |
| `numSymbols`                 | 100,000        | 10 万个交易对/合约              |
| `currenciesAllowed`          | ALL_CURRENCIES | 使用全部允许的币种集合              |
| `allowedSymbolTypes`         | BOTH           | 现货交易对和期货合约               |
| `preFillMode`                | ORDERS_NUMBER  | 按目标订单数量预填充               |

这意味着测试不是只创建 10 万个交易对，而是要构造一个包含数千万账户、数千万活动订单的交易所状态，再在这个状态上测量命令延迟。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **2. 引擎配置：2 个 RE + 4 个 ME**

## **PerformanceConfiguration**

# **2**

**Risk Engines**

账户和风险处理分片

# **4**

**Matching Engines**

交易对撮合分片

# **65,536**

**Ring Buffer**

Disruptor 环形缓冲区容量

# **256**

**msgsInGroupLimit**

消息分组上限配置

这里的 RE 是 Risk Engine，ME 是 Matching Engine。

可以这样理解：

- 2 个 RE：账户相关的风险处理分布在两个风险引擎中。
- 4 个 ME：10 万个交易品种的订单簿分配到四个撮合引擎中。
- Ring Buffer 65536：为 Disruptor 消息传递提供更大的缓冲空间。
- `msgsInGroupLimit(256)`：限制消息分组大小，避免单个处理批次无限增长。

**注意：4 个 ME 不代表每个 ME 固定负责 2.5 万个交易对。** 具体路由和分片由 Exchange Core 的配置与分片逻辑决定，不能简单假设平均分配。

## **3. 真正的压测入口：individualLatencyTest()**

这是整个测试最重要的部分。

`PerfLatencyCommands` 只是配置入口，真正的压测过程在：

```
LatencyTestsModule.individualLatencyTest(...)
```

源码：[LatencyTestsModule.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/util/LatencyTestsModule.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



我把它拆成六个阶段。

### **阶段一：异步生成压测数据**

```
final TestDataFutures testDataFutures =
    ExchangeTestContainer.prepareTestDataAsync(
        testDataParameters, 1
    );
```

这里开始准备测试数据，包括：

- 交易品种定义；
- 用户及币种账户；
- 初始账户余额；
- 预填充订单簿的订单；
- 后续用于测量延迟的命令序列。

传入的 `1` 是测试数据准备任务使用的线程参数，不是交易引擎数量。

然后创建 Exchange Core：

```
try (final ExchangeTestContainer container =
    ExchangeTestContainer.create(
        performanceConfiguration,
        initialStateConfiguration,
        SerializationConfiguration.DEFAULT
    )) {
```

`CLEAN_TEST` 表示使用干净的初始测试状态，而不是恢复已有交易所快照。

### **阶段二：预填充交易所状态**

每一轮压测开始前，都会执行：

```
container.loadSymbolsUsersAndPrefillOrdersNoLog(testDataFutures);
```

这个方法非常关键。

它不是简单地生成 3000 万个 Java 对象，而是将测试数据真正加载进 Exchange Core：

1. 加载交易品种。
2. 创建用户及币种账户。
3. 初始化账户余额。
4. 预填充各个交易品种的订单簿。

这里的 3000 万笔订单是压测前的初始状态，并不是 1000 万条 benchmark commands。

两者不要混淆：

| 数据                 | 数量     | 作用          |
| ------------------ | ------ | ----------- |
| 初始挂单               | 3000 万 | 构造庞大的订单簿状态  |
| Benchmark Commands | 1000 万 | 真正用于测量延迟的命令 |

也就是说，测试希望回答的是：

> 当交易所已经拥有 100000 个交易品种、3000 万笔挂单和 3300 万个账户时，处理一条新命令的延迟是多少？

### **阶段三：注册命令完成回调**

```
final int[] latencies =
    new int[apiCommandsBenchmark.size()];

final int[] matcherEvents =
    new int[apiCommandsBenchmark.size()];

MutableInteger counter = new MutableInteger(0);

final AtomicLong orderProgressCounter = new AtomicLong(0);

container.setConsumer((cmd, seq) -> {
    orderProgressCounter.lazySet(cmd.timestamp);

    final long latency = System.nanoTime() - cmd.timestamp;

    long lat = Math.min(latency, Integer.MAX_VALUE);

    int i = counter.value++;

    latencies[i] = (int) lat;

    MatcherTradeEvent matcherEvent = cmd.matcherEvent;

    while (matcherEvent != null) {
        matcherEvent = matcherEvent.nextEvent;
        matcherEvents[i]++;
    }

    if (cmd.resultCode != CommandResultCode.SUCCESS) {
        throw new IllegalStateException();
    }
});
```

这里的 Consumer 是压测的测量点。

每条命令处理完成后：

1. 记录命令时间戳。
2. 计算命令提交至完成回调的耗时。
3. 保存该命令的延迟。
4. 遍历 `MatcherTradeEvent` 链表，统计事件数量。
5. 检查命令处理结果是否为 `SUCCESS`。

特别注意：

```
cmd.matcherEvent
```

它记录的是撮合事件链，而不是命令本身。

例如一笔 Move Order 可能触发：

- 0 个撮合事件；
- 1 个撮合事件；
- 2 个或更多撮合事件。

后续会按这些事件数量进一步分析延迟。

### **阶段四：一次只提交一条命令**

这是整个测试最值得理解的设计。

```
for (ApiCommand cmd : apiCommandsBenchmark) {
    long t = System.nanoTime();

    cmd.timestamp = t;

    api.submitCommand(cmd);

    while (orderProgressCounter.get() != t) {
        // spin until command is processed
    }
}
```

执行顺序如下：

## **单命令延迟测量过程**

1. **记录提交时间**

   `t = System.nanoTime()`
2. **提交命令**

   `api.submitCommand(cmd)`
3. **等待命令处理完成**

   当前线程通过 Spin Wait 等待 Consumer 更新 `orderProgressCounter`
4. **Consumer 计算延迟**

   `System.nanoTime() - cmd.timestamp`
5. **开始下一条命令**

   前一条命令完成后才继续提交

这意味着：

**同一时刻只有一条 benchmark 命令处于等待处理的状态，不会持续向引擎灌入大量未完成命令。**

这是一种比较接近单命令响应时间的测量方法。

但有一个重要区别：它测量的不是单纯的 `OrderBookDirectImpl` 方法执行时间，而是命令从提交到 Consumer 收到完成回调的整个处理链路。

其中包含命令提交、Disruptor 调度、风险处理、撮合处理以及响应阶段的耗时。

所以它更适合称为 Exchange Core 的命令处理延迟，而不是纯撮合算法耗时。

### **阶段五：重复 32 轮，计算每条命令的最低延迟**

```
container.executeTestingThread(
    () -> IntStream.range(0, 32)
        .mapToObj(testIteration::apply)
        .allMatch(x -> x)
);
```

每一轮都会重新加载测试数据、预填充订单簿，再执行整套 benchmark commands。

最值得注意的是：

```
final int minLatency = Math.min(
    minLatencies[i],
    latency
);

minLatencies[i] = minLatency;
```

它不是简单地把 32 轮的所有延迟混在一起计算平均值。

它会针对同一条命令，取 32 轮中的最小延迟。

举个例子：

| 命令        | 第 1 轮 | 第 2 轮 | 第 3 轮 | ... | 第 32 轮 | 最低延迟 |
| --------- | ----- | ----- | ----- | --- | ------ | ---- |
| Command A | 12μs  | 10μs  | 8μs   | ... | 9μs    | 8μs  |
| Command B | 18μs  | 15μs  | 17μs  | ... | 14μs   | 14μs |
| Command C | 5μs   | 7μs   | 6μs   | ... | 8μs    | 5μs  |

最终使用这些最低延迟样本构造 HDR Histogram。

因此，这里的统计结果代表的是：

**每条命令在重复执行过程中的最低观测延迟分布，而不是实际运行时的 P50、P99 延迟分布。**

这一点非常重要。不能直接拿这个结果当作生产环境的 P99 SLA。

### **阶段六：按命令类型分析延迟**

代码还会将命令按类型分类：

```
if (apiCommand instanceof ApiPlaceOrder) {
    if (((ApiPlaceOrder) apiCommand).orderType == OrderType.GTC) {
        placeGtcLatencies.recordValue(minLatency);
    } else {
        placeIocLatencies.recordValue(minLatency);
    }
} else if (apiCommand instanceof ApiMoveOrder) {
    if (matcherEventsNum == 0) {
        moveOrderEvts0.recordValue(minLatency);
    } else if (matcherEventsNum == 1) {
        moveOrderEvts1.recordValue(minLatency);
    } else {
        moveOrderEvts2.recordValue(minLatency);
    }
}
```

最终输出：

| 统计项           | 观察内容              |
| ------------- | ----------------- |
| Theoretical   | 每条命令最低延迟的总体分布     |
| ApiPlaceOrder | 下单命令延迟            |
| Place GTC     | GTC 下单延迟          |
| Place IOC     | IOC 下单延迟          |
| ApiMoveOrder  | 改价命令延迟            |
| Move 0 evt    | 改价没有产生撮合事件时的延迟    |
| Move 1 evt    | 改价产生一个撮合事件时的延迟    |
| Move 2+ evt   | 改价产生两个及以上撮合事件时的延迟 |

还会输出延迟最高的 100 条命令：

```
slowCommands.sort(COMPARATOR_LATENCY_DESC);

slowCommands.stream()
    .limit(100)
    .forEach(...);
```

这可以帮助定位：

- 哪种命令更慢；
- 哪些命令触发了较多撮合事件；
- 哪些具体订单操作是延迟热点。

这里的 `Theoretical` 也不是理论公式推导出来的延迟，而是代码对每条命令取 32 轮最低值后形成的统计结果。

## **4. 为什么每轮结束都 reset 和 GC？**

```
container.resetExchangeCore();

System.gc();

Thread.sleep(500);
```

原因是：

- `resetExchangeCore()`：清理当前轮的交易所运行状态，为下一轮重新加载数据做准备。
- `System.gc()`：尝试回收上一轮产生的临时对象。
- `Thread.sleep(500)`：给 GC 和系统状态恢复留出时间。

这个设计尽量减少上一轮测试对下一轮测试的影响。

但 `System.gc()` 是请求 JVM 执行 GC，不保证一定按调用者预期完成，也不代表所有 GC 影响都被完全排除。

## **5. 这个压测究竟验证什么？**

我认为可以从三个维度理解。

**第一，状态规模对延迟的影响。**

订单簿数量从 1000 万增长到 3000 万，账户数量达到 3300 万，交易品种达到 10 万，观察引擎是否仍能保持较低的单命令延迟。

**第二，多引擎分片的处理能力。**

通过 2 RE + 4 ME，观察大规模账户和交易品种分片下的命令处理表现。

**第三，不同操作路径的性能差异。**

通过 GTC、IOC、Move，以及 Move 触发不同数量的撮合事件，比较不同业务路径的延迟。

但这个测试有明确边界：

- 它不测网络接入延迟。
- 不代表真实客户端到交易所的完整端到端延迟。
- 不测高并发客户端持续提交时的吞吐量。
- 不代表订单簿的极端流动性冲击或大规模连续撮合性能。
- 不测持久化 Journal 的完整生产开销。

## **6. 如何运行这个测试？**

可以使用：

```
mvn "-Dtest=PerfLatencyCommands#testLatencyMultiSymbolHuge" test
```

需要特别注意，这个测试非常吃内存和初始化时间：3300 万账户、3000 万挂单、10 万个交易品种，再加上每轮 1000 万条命令和 32 轮重复执行。它并不是普通开发机器上适合频繁运行的单元测试。

README 也将这类性能测试与普通集成测试区分开来。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



## **7. 与前面学习的其他性能测试有什么区别？**

| 测试                                               | 主要目标        | 提交方式           |
| ------------------------------------------------ | ----------- | -------------- |
| `PerfLatencyCommands#testLatencyMultiSymbolHuge` | 大规模状态下单命令延迟 | 一条处理完成后再提交下一条  |
| `PerfLatency`                                    | 持续负载下的延迟分布  | 按目标 TPS 定时提交   |
| `PerfThroughput`                                 | 最大处理吞吐量     | 尽可能持续提交        |
| `PerfHiccups`                                    | 发现长时间处理停顿   | 持续负载并记录超过阈值的延迟 |

**对你研究 CEX 架构最重要的结论：**

这个 Huge 测试并不是为了证明 Exchange Core 能达到多少百万 TPS，而是试图证明：当交易所已经拥有千万级用户、千万级账户和数千万笔挂单时，单条命令的处理延迟是否仍然足够低。

建议接下来重点阅读 `TestOrdersGenerator`，尤其是 `MultiSymbolGenResult` 和 `ApiCommandsBenchmark` 的生成逻辑。因为目前我们已经知道压测规模和测量方法，但要进一步理解每条命令究竟是什么、如何分配到 10 万个交易品种、下单和改价比例是多少，还需要追踪命令生成器。