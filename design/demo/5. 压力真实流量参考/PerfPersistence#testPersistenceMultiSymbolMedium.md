这个测试的重点不是单纯测量磁盘快照写入速度，而是验证 Exchange Core 在大规模多交易对状态下，能否正确地把内存状态持久化到磁盘，并在重启后恢复出等价状态，同时保持接近原来的命令处理性能。

它实际上包含三个测试目标：
1. 快照写入：把预置好的交易所状态写入磁盘。
2. 快照恢复正确性：重启 Exchange Core，从磁盘加载快照，并比较恢复前后的 State Hash 和全局余额。
3. 恢复后性能：在恢复出来的状态上重新执行同一批交易命令，比较恢复前后的吞吐量。
   与刚刚分析的 PerfThroughput#testThroughputMultiSymbolMedium 相比，最大的区别是：Throughput 测试关注命令处理能力，而 Persistence 测试关注状态快照、恢复正确性以及恢复后的性能表现。
1. 测试入口：参数逐项拆解
   源码：
   @Test
   public void testPersistenceMultiSymbolMedium() throws Exception {
   PersistenceTestsModule.persistenceTestImpl(
   PerformanceConfiguration.throughputPerformanceBuilder()
   .ringBufferSize(32 * 1024)
   .matchingEnginesNum(4)
   .riskEnginesNum(2)
   .msgsInGroupLimit(1024)
   .build(),
   TestDataParameters.mediumBuilder()
   .allowedSymbolTypes(
   ExchangeTestContainer.AllowedSymbolTypes.BOTH)
   .preFillMode(
   TestOrdersGeneratorConfig.PreFillMode.ORDERS_NUMBER_PLUS_QUARTER)
   .build(),
   25);
   }



GitHub
配置	值	作用
RingBuffer	32,768	Disruptor 环形缓冲区
Matching Engine	4	4 个撮合引擎
Risk Engine	2	2 个风控引擎
msgsInGroupLimit	1,024	消息分组处理上限
测试轮数	25	重复执行 25 轮快照、恢复测试
Symbol Type	BOTH	现货 + 期货
Serialization	DISK_SNAPSHOT_ONLY	磁盘快照，不启用 Journal

这里有两个值得关注的配置。

第一，4 ME + 2 RE。

与前面 PerfThroughput#testThroughputMultiSymbolMedium 的引擎数量相同，但 RingBuffer 从 65,536 调整为 32,768，分组上限从 4,096 调整为 1,024。

第二，ORDERS_NUMBER_PLUS_QUARTER。

这个模式不是普通的 ORDERS_NUMBER。源码定义：
public enum PreFillMode {
ORDERS_NUMBER(TestOrdersGeneratorConfig::getTargetOrderBookOrdersTotal),

    ORDERS_NUMBER_PLUS_QUARTER(
        config -> config.targetOrderBookOrdersTotal * 5 / 4);
}


即预填充生成目标会乘以 1.25。

例如：
\[
1,000,000 \times \frac{5}{4}
=1,250,000
\]

源码注释说明，这个模式用于快照测试，以便保留一定的保证金持仓场景。需要注意，这个数字是预填充目标计算值，不应直接等同于最终订单簿中的挂单数量。

GitHub

2. 测试数据规模
   mediumBuilder() 的数据配置：
   public static TestDataParametersBuilder mediumBuilder() {
   return TestDataParameters.builder()
   .totalTransactionsNumber(3_000_000)
   .targetOrderBookOrdersTotal(1_000_000)
   .numAccounts(3_300_000)
   .currenciesAllowed(TestConstants.ALL_CURRENCIES)
   .numSymbols(10_000)
   .allowedSymbolTypes(
   ExchangeTestContainer.AllowedSymbolTypes.BOTH)
   .preFillMode(PreFillMode.ORDERS_NUMBER);
   }


测试入口将预填充模式覆盖成 ORDERS_NUMBER_PLUS_QUARTER。

GitHub+1

Medium 快照测试数据
10,000
交易对

3,300,000
币种账户

1,000,000
订单簿预填充基础目标

3,000,000
每次 Benchmark Commands



现货 + 期货混合场景，预填充使用 1.25 倍目标模式。

3. 核心逻辑：一次迭代到底做了什么？
   真正的测试逻辑在：

PersistenceTestsModule#persistenceTestImpl()

这里是整个用例最重要的代码。

我按照实际执行顺序拆解。
第一步：准备测试数据
final TestDataFutures testDataFutures =
ExchangeTestContainer.prepareTestDataAsync(
testDataParameters, iteration);


异步生成：
- 交易对规格；
- 用户及币种账户；
- 预填充订单；
- 300 万条 Benchmark Commands；
- 预期状态相关数据。
  这里每一轮使用不同的 iteration 作为数据生成参数。
  第二步：启动一个全新的 Exchange Core
  final String exchangeId =
  String.format("%012X", System.currentTimeMillis());

final InitialStateConfiguration firstStartConfig =
InitialStateConfiguration.cleanStart(exchangeId);


每一轮生成独立的 exchangeId，然后以干净状态启动交易所。
try (final ExchangeTestContainer container =
ExchangeTestContainer.create(
performanceConfiguration,
firstStartConfig,
SerializationConfiguration.DISK_SNAPSHOT_ONLY)) {


这里的 DISK_SNAPSHOT_ONLY 非常关键。

源码定义：
public static final SerializationConfiguration DISK_SNAPSHOT_ONLY =
SerializationConfiguration.builder()
.enableJournaling(false)
.serializationProcessorFactory(
exchangeCfg -> new DiskSerializationProcessor(
exchangeCfg,
DiskSerializationProcessorConfiguration.createDefaultConfig()))
.build();


即：
- 使用 DiskSerializationProcessor；
- 开启磁盘快照能力；
- 不启用 Journal。
  所以这个测试是纯快照恢复测试，不是快照 + Journal 重放测试。

GitHub

第三步：加载交易所初始状态
container.loadSymbolsUsersAndPrefillOrders(testDataFutures);


这一步将生成的数据装载到 Exchange Core：
1. 加载交易对；
2. 创建用户；
3. 初始化币种账户；
4. 预填充订单簿。
   到这里，内存中已经形成一个包含大量用户账户和订单簿的交易所状态。
   第四步：执行快照
   stateId = System.currentTimeMillis() * 1000 + iteration;

final ApiPersistState apiPersistState =
ApiPersistState.builder()
.dumpId(stateId)
.build();

final CommandResultCode resultCode =
container.getApi()
.submitCommandAsync(apiPersistState)
.get();

assertThat(resultCode, Is.is(CommandResultCode.SUCCESS));


这里做了三件事：
- 生成唯一的 stateId；
- 构造 ApiPersistState 命令；
- 提交给 Exchange Core，并等待命令结果。
  ApiPersistState 是一个专门用于触发持久化快照的命令。

返回 SUCCESS 表示快照命令成功执行。

注意：这里不是直接调用某个 Java 对象的 serialize() 方法，而是通过 Exchange Core 的命令处理链路触发快照操作。

快照实际写入由 DiskSerializationProcessor 完成。
4. DiskSerializationProcessor 如何写入快照？
   这部分是理解 Exchange Core 持久化机制的关键。

在：

DiskSerializationProcessor#storeData()

核心逻辑：
final Path path = resolveSnapshotPath(
snapshotId, type, instanceId);

try (final OutputStream os =
Files.newOutputStream(
path, StandardOpenOption.CREATE_NEW);
final OutputStream bos =
new BufferedOutputStream(os);
final LZ4FrameOutputStream lz4os =
new LZ4FrameOutputStream(
bos,
LZ4FrameOutputStream.BLOCKSIZE.SIZE_4MB,
-1,
lz4CompressorSnapshot,
XXHashFactory.fastestInstance().hash32(),
LZ4FrameOutputStream.FLG.Bits.BLOCK_INDEPENDENCE);
final WireToOutputStream2 wireToOutputStream =
new WireToOutputStream2(WireType.RAW, lz4os)) {

    final Wire wire = wireToOutputStream.getWire();

    wire.writeBytes(obj);

    wireToOutputStream.flush();
}



GitHub
可以拆成四个步骤：
1. 状态序列化

将模块状态通过 Chronicle Wire 写入序列化缓冲区。


2. LZ4 压缩

使用 LZ4 Frame 对快照数据进行压缩，块大小为 4MB。


3. 写入磁盘文件

通过 OutputStream 写入对应模块的快照文件。


4. 记录快照元信息

写入主日志，记录 snapshotId、模块类型、实例编号、sequence 等信息。


这里有一个重要的架构细节：

快照不是把整个 Exchange Core 当作一个 Java 对象一次性序列化。

Exchange Core 有多个 Risk Engine 和 Matching Engine 实例，各个模块有自己的状态数据。

快照写入时，会根据：
snapshotId
SerializedModuleType
instanceId


确定对应的快照文件。

这意味着快照恢复需要重新构建各个模块的状态，而不只是读取一个整体文件。

另外，storeData() 中的文件写入使用 LZ4 压缩，并没有在这段代码中显式调用 FileChannel.force() 或 fsync。因此，不应该仅凭 SUCCESS 就推断已经完成了操作系统层面的强制落盘。

GitHub

5. 快照之后，为什么还要执行 300 万条命令？
   快照完成后，代码继续执行：
   originalPrefillStateHash = container.requestStateHash();

originalPerfMt = container.executeTestingThreadPerfMtps(() -> {

    final List<ApiCommand> apiCommandsBenchmark =
            testDataFutures.genResult.get()
                    .getApiCommandsBenchmark()
                    .join();

    container.getApi()
            .submitCommandsSync(apiCommandsBenchmark);

    return apiCommandsBenchmark.size();
});


注意这里的执行顺序：
1. 完成初始状态预填充

   包含用户账户、订单簿和交易对。
2. 写入快照

   保存预填充后的状态。
3. 记录初始 State Hash

   保存快照对应的状态指纹。
4. 执行 300 万条 Benchmark Commands

   测量原始内存状态下的吞吐量。
5. 关闭第一个 Exchange Core

   结束本轮原始状态测试。
   这里最关键的是：

300 万条 Benchmark Commands 是在快照之后执行的。

所以快照中保存的是预填充后的初始状态，而不是执行完 300 万条命令后的状态。

为什么这么设计？

因为测试想比较：
- 原始内存初始化后的状态；
- 从磁盘快照恢复出来的状态。
  这两个状态都执行相同的 300 万条命令，比较性能是否存在明显差异。
6. 关闭原实例，再从快照恢复
   原始 Exchange Core 关闭后：
   System.gc();
   Thread.sleep(200);


然后创建恢复配置：
final InitialStateConfiguration fromSnapshotConfig =
InitialStateConfiguration.fromSnapshotOnly(
exchangeId, stateId, 0);


fromSnapshotOnly() 的实现：
public static InitialStateConfiguration fromSnapshotOnly(
String exchangeId,
long snapshotId,
long baseSeq) {

    return InitialStateConfiguration.builder()
            .exchangeId(exchangeId)
            .snapshotId(snapshotId)
            .snapshotBaseSeq(baseSeq)
            .throwIfSnapshotNotFound(true)
            .build();
}



GitHub
这几个参数很重要：
参数	值	含义
exchangeId	当前测试的 exchangeId	定位对应交易所数据目录
snapshotId	当前生成的 stateId	指定需要恢复的快照
baseSeq	0	快照基础序列号
throwIfSnapshotNotFound	true	快照不存在就抛出异常

尤其注意：

fromSnapshotOnly() 表示只从快照恢复，不执行 Journal 重放。

因此，这次恢复测试主要验证 Snapshot 本身能否完整恢复状态，而不是验证 Journal Replay 能否恢复快照之后的命令。

恢复代码：
try (final ExchangeTestContainer recreatedContainer =
ExchangeTestContainer.create(
performanceConfiguration,
fromSnapshotConfig,
SerializationConfiguration.DISK_SNAPSHOT_ONLY)) {


此时创建的是一个新的 Exchange Core 实例，而不是复用原来的实例。

这点很重要：它模拟了交易所进程退出后重新启动，从磁盘加载状态的场景。
7. 如何判断恢复成功？
   这里有三个检查。
   7.1 等待 Exchange Core 完成启动
   recreatedContainer.totalBalanceReport();


源码注释：
// simple sync query in order to wait until core is started to respond


这是一个同步查询，用于确保恢复后的 Core 已经能够正常响应请求。
7.2 比较 State Hash
final long restoredPrefillStateHash =
recreatedContainer.requestStateHash();

assertThat(
restoredPrefillStateHash,
is(originalPrefillStateHash));


这是本测试最重要的断言。
\[
Hash(Snapshot_{original})
=
Hash(Snapshot_{restored})
\]

含义：
- 原始状态计算一个 Hash；
- 恢复状态再计算一个 Hash；
- 两者必须一致。
  这能够发现序列化、反序列化过程中造成的状态差异。

需要注意，State Hash 是状态一致性检查手段，不是密码学意义上的完整性证明，也不能单独证明所有外部业务数据都被正确恢复。
7.3 检查全局余额
assertTrue(
recreatedContainer.totalBalanceReport()
.isGlobalBalancesAllZero());


检查全局资产守恒。

这里不是要求所有用户余额为零，而是要求系统内部各类资产统计项能够相互平衡。

所以：
- State Hash 检查状态是否一致；
- Total Balance Report 检查全局资产是否平衡。
  两者的检查目的不同。
8. 恢复之后，再跑一次 300 万条命令
   final float perfMt =
   recreatedContainer.executeTestingThreadPerfMtps(() -> {

            final List<ApiCommand> apiCommandsBenchmark =
                    testDataFutures.genResult.get()
                            .getApiCommandsBenchmark()
                            .join();

            recreatedContainer.getApi()
                    .submitCommandsSync(apiCommandsBenchmark);

            return apiCommandsBenchmark.size();
        });


这次使用的是和原始实例相同的 Benchmark Commands。

最终计算：
final float perfRatioPerc =
perfMt / originalPerfMt * 100f;


公式：
\[
PerformanceRatio =
\frac{RestoredThroughput}
{OriginalThroughput}
\times100\%
\]

例如，假设：
指标	假设数值
原始状态吞吐量	1.50 MT/s
恢复后吞吐量	1.44 MT/s
性能比例	96%

这说明恢复后的状态，在这批相同命令上的吞吐量约为原始状态的 96%。

但这里要特别注意：

源码只是打印性能比例，并没有设置一个必须达到的性能比例断言。

也就是说，恢复后吞吐量低一些，并不会因为性能比例低于某个阈值就自动判定测试失败。
9. 25 轮到底意味着什么？
   测试入口传入：
   25


所以 persistenceTestImpl() 执行 25 轮。

每一轮包含：
步骤	操作
1	异步生成测试数据
2	创建干净的 Exchange Core
3	加载交易对、用户、账户和订单
4	写入磁盘快照
5	记录初始 State Hash
6	原始状态执行 300 万条命令
7	检查全局余额
8	关闭原始实例
9	创建新实例并恢复快照
10	比较 State Hash
11	检查全局余额
12	恢复状态执行相同的 300 万条命令
13	记录吞吐量比例
14	关闭实例、GC、等待 200ms

因此，25 轮并不是只写入一次快照。

每轮都会生成一个新的 exchangeId 和 snapshotId，并独立写入一份快照。

源码中还记录了快照创建时间和恢复启动时间，但这些主要通过日志输出，并没有在这里做严格的性能阈值断言。

GitHub


10. 这个测试没有覆盖什么？
    这一部分很重要，特别是你正在研究完整交易所架构。

PersistenceTestsModule 中有一个明确的 TODO：
// TODO add explicit recovery checks for open futures positions,
// pending sizes and per-user balances


也就是说，作者明确承认当前测试还没有对以下内容做独立、显式的恢复验证：
1. 期货持仓是否完整恢复；
2. pendingBuySize 是否正确；
3. pendingSellSize 是否正确；
4. 每个用户的账户余额是否逐项一致。

GitHub
此外，这个测试还没有覆盖：
项目	是否覆盖
快照写入	覆盖
快照加载	覆盖
恢复前后 State Hash	覆盖
全局资产守恒	覆盖
恢复后的吞吐量	覆盖
Journal 重放	不覆盖
期货持仓逐项校验	未显式覆盖
用户余额逐项校验	未显式覆盖
故障中断、文件损坏恢复	不覆盖
跨版本快照兼容性	不覆盖

这里尤其要区分：
- DISK_SNAPSHOT_ONLY：快照恢复。
- DISK_JOURNALING：快照 + Journal。
- lastKnownStateFromJournal()：快照加载后再进行 Journal Replay。
  这三个场景不是一回事。
11. 和 Throughput、Journaling 测试的区别
    测试	核心目标	是否写磁盘快照	是否 Journal Replay
    PerfThroughput#testThroughputMultiSymbolMedium	测量批量命令吞吐量	否	否
    PerfPersistence#testPersistenceMultiSymbolMedium	快照持久化、恢复正确性和恢复后性能	是	否
    PerfLatencyJournaling#testLatencyMultiSymbolLargeJournaling	Journal 开启时的命令延迟和 TPS	不以快照恢复为核心	不以恢复为核心
    PerfJournaling	Journal 写入和重放相关性能	视具体测试配置	是相关测试重点

12. 运行方式与我的建议
    mvn "-Dtest=PerfPersistence#testPersistenceMultiSymbolMedium" test


运行时要留意：
- 磁盘空间：25 轮会反复创建快照文件；
- 磁盘读写性能：快照写入、LZ4 压缩和恢复读取都会消耗资源；
- JVM Heap：恢复大规模用户账户和订单簿需要较大内存；
- CPU：4 个 ME、2 个 RE，加上压缩和序列化线程，对 CPU 也有要求。
  从交易所后端架构师的角度，我认为这个测试最有价值的地方，是它展示了 Exchange Core 如何将分布式在多个 RE、ME 中的内存状态组织成一组磁盘快照，并在新的 Core 实例中重新构建状态。

接下来最值得深入的不是继续看性能数字，而是追踪以下三个源码链路：
1. ApiPersistState 如何经过 Pipeline，触发各个 Risk Engine 和 Matching Engine 的快照。
2. SerializedModuleType 如何区分不同模块，以及每个实例的状态文件如何命名。
3. ExchangeCore 启动时如何根据 InitialStateConfiguration.fromSnapshotOnly() 加载各个模块，并恢复到可以接受交易命令的状态。
   这三条链路弄清楚后，你就能把 Exchange Core 的 Snapshot 机制和真实 CEX 的交易所状态恢复架构联系起来。