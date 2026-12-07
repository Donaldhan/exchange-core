这个测试的核心目的，是在多交易对、大规模预置订单簿的环境下，测量大单 IOC Taker 对撮合引擎造成的延迟压力。

它和普通的 PerfLatencyCommands#testLatencyMultiSymbolHuge 有一个重要区别：普通测试主要关注常规命令的逐条处理延迟，而这个 Avalanche 测试专门构造“大额 IOC 吃单”，让一笔订单可能连续消耗多个价格档位、匹配多个 Maker 订单，从而放大单条命令的撮合工作量。

测试入口使用 individualLatencyTest()，不是持续 TPS 阶梯压测；它采用逐条提交、等待完成的方式测量单条命令延迟。源码注释也明确说明了这一点。

GitHub+1

1. 测试入口：参数逐项拆解
   源码：
   @Test
   public void testLatencyMultiSymbolLargeAvalancheIOC() {
   individualLatencyTest(
   PerformanceConfiguration.latencyPerformanceBuilder()
   .ringBufferSize(64 * 1024)
   .matchingEnginesNum(1)
   .riskEnginesNum(4)
   .msgsInGroupLimit(256)
   .build(),
   TestDataParameters.largeBuilder()
   .numSymbols(5_000)
   .avalancheIOC(true)
   .build(),
   InitialStateConfiguration.CLEAN_TEST);
   }



GitHub
参数	配置	含义
RingBuffer	65,536	Disruptor 环形缓冲区容量
Matching Engine	1	所有 5,000 个交易对共用一个撮合引擎
Risk Engine	4	4 个风控引擎分担用户风险处理
msgsInGroupLimit	256	消息分组处理上限
symbols	5,000	交易对数量
avalancheIOC	true	开启大额 IOC 订单生成模式
Initial State	CLEAN_TEST	干净状态启动

这里有个值得注意的设计：4 个 Risk Engine，但只有 1 个 Matching Engine。

这意味着风控处理可以分散到多个引擎，但撮合阶段集中在一个引擎上。测试因此能够观察大量交易对共享一个 Matching Engine 时，大额 IOC 订单会给撮合处理带来多大压力。
2. 实际测试规模
   这个测试调用：
   TestDataParameters.largeBuilder()
   .numSymbols(5_000)
   .avalancheIOC(true)
   .build();


注意：它覆盖了 largeBuilder() 的 numSymbols，所以最终不是 50,000 个交易对，而是 5,000 个。

largeBuilder() 其余参数保持不变：
参数	最终值
Benchmark Commands	3,000,000
预填充订单目标数量	3,000,000
Currency Accounts	10,000,000
Symbols	5,000
交易类型	现货 + 期货
预填充模式	ORDERS_NUMBER

这里的 1,000 万是 Currency Accounts 数量，不是 1,000 万个用户。源码注释描述的规模约为 300 万用户、1,000 万个币种账户。

GitHub

所以测试运行时，大致面对的是：
- 5,000 个交易对。
- 300 万笔预填充订单。
- 1,000 万个币种账户。
- 300 万笔 Benchmark Commands。
- 其中包含专门构造的大额 IOC 订单。
3. Avalanche IOC 是怎么生成的？
   这是整个测试最值得深入理解的部分。

核心逻辑位于：

TestOrdersGenerator#generateRandomInstantOrder()

关键代码：
if (session.avalancheIOC) {

    // just match with available liquidity
    orderType = OrderType.IOC;
    priceOrBudget = priceLimit;
    reserveBidPrice = action == OrderAction.BID
            ? session.maxPrice : 0;

    final long availableVolume =
            action == OrderAction.ASK
                    ? session.lastTotalVolumeAsk
                    : session.lastTotalVolumeBid;

    long bigRand = rand.nextLong();
    bigRand = bigRand < 0 ? -1 - bigRand : bigRand;

    size = 1 + bigRand % (availableVolume + 1);
}



GitHub
3.1 普通 IOC 和 Avalanche IOC 的区别
普通 IOC 的下单数量是：
size = 1
+ rand.nextInt(6)
* rand.nextInt(6)
* rand.nextInt(6);


它的数量相对较小，主要用于模拟普通交易请求。

而 Avalanche IOC 的数量是：
size = 1 + bigRand % (availableVolume + 1);


也就是说：
\[
1 \leq size \leq availableVolume+1
\]

订单数量直接与当前订单簿的可用深度相关。

例如，假设某个方向的可用深度为 100,000 LOT，那么生成的 IOC 数量可能从 1 LOT 到 100,001 LOT。

这就有可能形成一笔需要连续消耗大量 Maker 订单的大额 Taker 订单。
3.2 为什么叫 Avalanche？
假设卖盘如下：
价格	Maker 订单数量	累计数量
100	100	100
101	200	300
102	300	600
103	400	1,000
104	500	1,500

现在提交一个：
BID IOC
price = 104
size  = 1,200


撮合过程：
1. 先吃掉 100@100。
2. 再吃掉 200@101。
3. 再吃掉 300@102。
4. 再吃掉 400@103。
5. 最后吃掉 200@104。
   最终：
- 成交数量：1,200 LOT。
- 涉及 5 个价格档位。
- 消耗多个 Maker 订单。
- 最后一个价格档位的 Maker 订单剩余 300 LOT。
  这是一笔 IOC 命令，但其内部可能产生多条 MatcherTradeEvent。

这正是 Avalanche 测试想要制造的压力：一条 Taker 命令触发大量连续撮合，而不是一条命令只匹配一个 Maker。
4. 订单簿深度是如何维护的？
   生成器在构造测试命令时，并不是随便生成订单数量，而是维护了订单簿的深度信息。

关键字段：
public long lastTotalVolumeAsk = 0;
public long lastTotalVolumeBid = 0;


在 updateOrderBookSizeStat() 中：
if (session.avalancheIOC) {
session.lastTotalVolumeAsk =
l2MarketDataSnapshot.totalOrderBookVolumeAsk();

    session.lastTotalVolumeBid =
            l2MarketDataSnapshot.totalOrderBookVolumeBid();
}


也就是说，它通过 L2 快照取得订单簿两侧的总挂单数量，再用这些数量辅助生成大额 IOC。

GitHub+1

不过，这里有一个值得你特别注意的源码细节。

generateRandomInstantOrder() 中：
final long availableVolume =
action == OrderAction.ASK
? session.lastTotalVolumeAsk
: session.lastTotalVolumeBid;


按照通常的撮合语义：
- ASK 主动卖出，应该消耗 BID 买盘。
- BID 主动买入，应该消耗 ASK 卖盘。
  因此，这里选择的深度方向看起来是反过来的。

另外，后面的更新代码：
if (action == OrderAction.ASK) {
session.lastTotalVolumeAsk =
Math.max(session.lastTotalVolumeAsk - size, 0);
} else {
session.lastTotalVolumeBid =
Math.max(session.lastTotalVolumeAsk - size, 0);
}


第二个分支也使用了 lastTotalVolumeAsk，而不是 lastTotalVolumeBid。

这两处都值得怀疑，可能是生成器中的方向处理错误。它们影响的是生成器估算下一笔 IOC 数量时使用的深度数据，不代表真正撮合时会使用错误的买卖盘。实际撮合仍然由 Exchange Core 的订单簿逻辑决定。

因此，不能仅凭 availableVolume 就认定每笔 Avalanche IOC 一定能够完全成交。
5. 并不是所有 Benchmark Commands 都是大额 IOC
   这个地方很容易误解。

虽然测试名叫：
testLatencyMultiSymbolLargeAvalancheIOC


但它不是简单地生成 300 万笔大额 IOC。

generateRandomOrder() 仍然会根据随机条件生成不同命令：
- GTC 下单
- IOC 下单
- Cancel
- Reduce
- Move
  其中，avalancheIOC=true 主要改变 generateRandomInstantOrder() 的生成行为。

当生成器选择即时订单时，才会进入大额 IOC 分支。

当订单簿还需要补充挂单时，生成器会优先生成 GTC 订单；订单簿达到目标规模后，才更多地进入即时订单、撤单、减量和改单等操作。

GitHub+1

因此，实际测试是一个包含常规订单簿维护操作和大额 IOC 的混合工作负载，而不是纯 IOC 压测。
6. individualLatencyTest() 如何测量延迟？
   这部分和你之前看的 PerfLatencyCommands#testLatencyMultiSymbolHuge 是一样的测试框架。

核心代码：
for (int i = 0; i < submittedNs.length; i++) {

    submittedNs[i] = System.nanoTime();

    api.submitCommand(apiCommandsBenchmark.get(i));

    while (orderProgressCounter.get() != i + 1) {
        // spin until command is processed
    }
}


每笔命令的流程：
提交一笔 Benchmark Command


记录 submittedNs[i]


api.submitCommand()


Risk Engine → Matching Engine → 结果回调

更新 orderProgressCounter


下一笔命令才允许提交

回调中计算：
final long latency =
System.nanoTime() - submittedNs[i];


并且统计：
MatcherTradeEvent matcherEvent = cmd.matcherEvent;

while (matcherEvent != null) {
matcherEvent = matcherEvent.nextEvent;
matcherEvents[i]++;
}


这里统计的是一笔命令产生的 MatcherEvent 数量。

例如：
命令	MatcherEvent 数量	含义
IOC 无成交	0 或包含拒绝事件	没有产生实际成交
IOC 成交一个 Maker	1	一条成交事件
IOC 成交多个 Maker	多条	连续撮合多个 Maker
IOC 部分成交	成交事件 + 剩余处理事件	剩余量被取消或拒绝

需要注意，测试中的 matcherEvents 是事件链表节点数量，不是成交 LOT 数量。
32 轮测试与最小延迟
源码：
final int[] minLatencies =
new int[testDataParameters.totalTransactionsNumber];

Arrays.fill(minLatencies, Integer.MAX_VALUE);


每轮结束后：
final int minLatency =
Math.min(minLatencies[i], latency);

minLatencies[i] = minLatency;


最终：
container.executeTestingThread(
() -> IntStream.range(0, 32)
.mapToObj(testIteration::apply)
.allMatch(x -> x)
);


因此：
- 一共执行 32 轮。
- 每轮执行 300 万条 Benchmark Commands。
- 每笔命令记录 32 轮中的最小延迟。
- 最终使用最小延迟构造 HDR Histogram。
  这个结果更接近于每条命令在多轮测试中观察到的较理想延迟，而不是 P99 意义上的实际尾延迟。

它也不是持续并发提交的吞吐量测试，因为每次提交后都会等待该命令完成。

GitHub

7. 这个测试验证了什么？
   我把它分成三个层面：
   维度	是否覆盖	说明
   多交易对	覆盖	5,000 个交易对
   大规模账户	覆盖	1,000 万 Currency Accounts
   大规模订单簿	覆盖	目标预填充 300 万订单
   多 Maker 连续撮合	重点覆盖	大额 IOC 消耗多个 Maker
   多 Matching Engine 并行	不覆盖	只有 1 个 ME
   持续并发吞吐量	不覆盖	单条命令完成后才提交下一条
   真实网络延迟	不覆盖	不包含网络网关和外部 IPC
   完整资金正确性	不完整	主要检查订单簿最终 L2 快照

最后一项也值得注意：individualLatencyTest() 检查命令的 resultCode 是否为 SUCCESS，并且统计 MatcherEvent 数量，但它没有在这个测试中完整核对所有余额、持仓和事件结果。源码中还有 TODO compare events, balances, positions。

GitHub

8. 和之前几个性能测试的区别
   测试	主要目的	工作负载特点
   PerfLatencyCommands#testLatencyMultiSymbolHuge	超大规模下的常规命令延迟	10 万交易对、逐条等待
   PerfLatencyCommandsAvalanche#testLatencyMultiSymbolLargeAvalancheIOC	大额 IOC 撮合延迟	5,000 交易对、大额 Taker
   PerfLatencyJournaling#testLatencyMultiSymbolLargeJournaling	Journal 开启时的延迟	磁盘 Journal、TPS 阶梯
   PerfThroughput	最大吞吐能力	持续提交命令，关注 TPS

我的理解：这个 Avalanche 测试主要是在验证 Matching Engine 面对大额 Taker 订单时的单笔处理能力，而不是验证交易所整体 TPS。

从真实 CEX 架构的角度，它对应一个非常重要的场景：普通 IOC 可能只成交一个或几个 Maker，但在行情剧烈波动、流动性稀薄或者大额市价单进入时，一笔 Taker 订单可能扫过大量价格档位，产生大量成交事件，进而放大撮合线程的执行时间。

建议你下一步重点看 OrderBookDirectImpl#newOrderPlaceIoc 和它调用的撮合循环，追踪一笔大额 IOC 如何逐档消费 Maker、生成 MatcherTradeEvent，以及剩余数量如何产生 REJECT 事件。这样就能把这个性能测试和实际撮合代码对应起来。