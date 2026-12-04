# ITExchangeCoreIntegrationStress 解析：百万命令压测与最终状态一致性

> 分析对象：[ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java)
> 目标：说明该测试如何生成 100 万+ 条混合命令，异步灌入真实 `ExchangeCore`，等待全部到达 E 阶段后，用「订单簿快照」和「资金总量不变」两个维度验证引擎状态的一致性。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. 抽象基类含 2 个 `@Test`：`manyOperationsMargin`（`SYMBOLSPEC_EUR_USD`，期货）与 `manyOperationsExchange`（`SYMBOLSPEC_ETH_XBT`，现货），均 `@Timeout(60)`。
2. 每个用例生成 **1,001,000 条命令**：`targetOrderBookOrders=1000` 条用于建簿，`numOrders=1,000,000` 条用于压测。见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L64-L119)。
3. 命令由 `TestOrdersGenerator` 用固定种子 `288379917` 生成；**参照模型是一棵 `OrderBookNaiveImpl`**，逐条应用命令后得到「最终订单簿快照」。测试最后要求真实引擎的 `L2MarketData` 与该快照**完全相等**。
4. 生成器只负责价格/数量/订单类型，不模拟风控；因此该用例隐含验证了「所有生成的命令都能通过真实 RiskEngine」。
5. 资金侧使用两个不变量：提交前与提交后，`clientsBalancesSum` 对 base/quote 两个货币都等于 `1e9 × 1000`（1000 个用户，每人每币 10 亿）。
6. 完成信号来自 E 阶段的 `resultsConsumer`：每条命令回调一次并 `CountDownLatch.countDown()`；`await()` 无超时，依赖 `@Timeout(60)` 兜底。
7. `ITExchangeCoreIntegrationStressLatency` 覆盖 `getPerformanceConfiguration()` 时返回的是 `PerformanceConfiguration.DEFAULT`，**并未使用 latency/Direct 配置**；疑似复制粘贴遗留，见第 7 节。

---

## 2. 测试类结构

```java
public abstract class ITExchangeCoreIntegrationStress {
    public abstract PerformanceConfiguration getPerformanceConfiguration();

    @Test @Timeout(60) public void manyOperationsMargin()   { manyOperations(SYMBOLSPEC_EUR_USD); }
    @Test @Timeout(60) public void manyOperationsExchange() { manyOperations(SYMBOLSPEC_ETH_XBT); }
}
```

见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L44-L62)。

| 子类 | 配置 | 订单簿 |
| --- | --- | --- |
| `ITExchangeCoreIntegrationStressBasic` | `PerformanceConfiguration.DEFAULT` | `OrderBookNaiveImpl` |
| `ITExchangeCoreIntegrationStressLatency` | 实际也是 `DEFAULT`（见第 7 节） | `OrderBookNaiveImpl` |

---

## 3. `manyOperations` 的完整流程

### 3.1 初始化

```java
try (ExchangeTestContainer container = ExchangeTestContainer.create(cfg)) {
    container.initBasicSymbols();     // EUR_USD + ETH_XBT
    ExchangeApi api = container.getApi();
```

- `initBasicSymbols()` 会注册两个符号，但每个用例只使用其中一个。
- 容器构造时使用 `AffinityThreadFactory`（按物理核绑核），`PerformanceConfiguration.DEFAULT` 为：ringBuffer 16K、1 个 ME、1 个 RE、`BLOCKING` 等待策略、`OrderBookNaiveImpl`。见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L130)。

### 3.2 生成命令

```java
int numOrders = 1_000_000;
int targetOrderBookOrders = 1000;
int numUsers = 1000;

GenResult genResult = TestOrdersGenerator.generateCommands(
        numOrders, targetOrderBookOrders, numUsers,
        UID_PLAIN_MAPPER, symbolSpec.getSymbolId(),
        false, false,                                   // slidingPrice, avalancheIOC
        TestOrdersGenerator.createAsyncProgressLogger(numOrders),
        288379917);                                     // 固定种子

List<ApiCommand> apiCommands = TestOrdersGenerator.convertToApiCommand(genResult);
```

见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L70-L86) 与 [TestOrdersGenerator.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L173-L260)。

生成器内部：

1. **参照簿是固定的 Naive 实现**：`new OrderBookNaiveImpl(SYMBOLSPEC_EUR_USD, ...)`，与目标符号无关（[L185](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L185)）。命令里只改 `cmd.symbol`，撮合行为本身与 symbol spec 无关（价格/数量优先逻辑一致），因此可复用同一套参照簿。
2. `targetOrderBookOrders/2` 作为单侧目标深度（[L191](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L191)）。
3. 前 1000 条是 `generateRandomGtcOrder`（建簿），其余 100 万条是 `generateRandomOrder`（GTC/IOC/FOK_BUDGET/撤单/改价/减量混合）。
4. 每条命令都应用到参照簿并消费 `matcherEvent`（[L226-L233](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L226-L233)）。
5. 最终取 `orderBook.getL2MarketDataSnapshot(Integer.MAX_VALUE)` 作为期望快照（[L252-L259](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L252-L259)）。
6. 初始价格由种子决定：`10^(3.3 + rand*1.5 + rand*1.5)`，最大偏离为 `min(5% 价格, 10_000)`，见 [TestOrdersGeneratorSession.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGeneratorSession.java#L105-L112)。固定种子保证可复现。

`convertToApiCommand` 把 `OrderCommand` 转成 `ApiPlaceOrder / ApiCancelOrder / ApiMoveOrder / ApiReduceOrder`，其中 `reserveBidPrice` 映射为 `reservePrice`，见 [TestOrdersGenerator.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L563-L600)。

### 3.3 初始化用户与资金

```java
Set<Integer> allowedCurrencies = {symbolSpec.quoteCurrency, symbolSpec.baseCurrency};
container.usersInit(numUsers, allowedCurrencies);

Consumer<IntLongHashMap> balancesValidator = balances -> allowedCurrencies.forEach(
        cur -> assertThat(balances.get(cur), is(10_0000_0000L * numUsers)));
balancesValidator.accept(container.totalBalanceReport().getClientsBalancesSum());
```

见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L88-L99)。

- `usersInit(1000, currencies)` 为 uid 1..1000 各建用户，并给每个货币入金 `10_0000_0000L = 1,000,000,000`，见 [ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L266-L282)。
- 它用 `api.submitCommand(...)` 异步提交，随后用 `ApiNop` 的 `join()` 作为屏障，确保初始化完成。
- 因此期望值 = 1e9 × 1000 = `1e12`，对 base 和 quote 两个货币都成立。

### 3.4 异步提交与等待

```java
CountDownLatch ordersLatch = new CountDownLatch(apiCommands.size());
container.setConsumer((cmd, seq) -> ordersLatch.countDown());
for (ApiCommand cmd : apiCommands) {
    cmd.timestamp = System.currentTimeMillis();
    api.submitCommand(cmd);      // fire-and-forget
}
ordersLatch.await();
```

见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L101-L108)。

- `submitCommand` 不创建 future、不等待结果，只把命令发布到 RingBuffer。
- consumer 在 **E 阶段** 被 `ResultsHandler` 调用（[ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L198-L208)），所以 latch 归零意味着 1,001,000 条命令都已通过 ME 并完成结果回调。
- latch 数量 = `apiCommands.size()` = 1000 + 1,000,000；`GROUPING_CONTROL` 等内部命令不会进入该 consumer（GroupingProcessor 只处理 API 发布的命令），因此不会被误计数。

### 3.5 最终一致性校验

```java
L2MarketData l2MarketData = container.requestCurrentOrderBook(symbolSpec.getSymbolId());
assertEquals(genResult.getFinalOrderBookSnapshot(), l2MarketData);
assertThat(l2MarketData.askSize, greaterThan(10));
assertThat(l2MarketData.bidSize, greaterThan(10));
balancesValidator.accept(container.totalBalanceReport().getClientsBalancesSum());
```

见 [ITExchangeCoreIntegrationStress.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStress.java#L110-L118)。

- `requestOrderBookAsync(symbol, -1)` 返回**全深度**订单簿；比较使用 `L2MarketData.equals`，逐档比较价格、总量、订单数，见 [L2MarketData.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/L2MarketData.java#L122-L141)。
- `askSize/bidSize > 10` 是「簿没有被撮空」的健全性检查。
- 资金断言保持不变：两个符号的费率都是 0，交易只是资金在账户间转移；期货的已实现盈亏在用户之间零和，也不改变总量。

---

## 4. 为什么最终簿应当完全相等

1. **单写者模型**：同一 symbol 的所有命令由同一个 ME 分片处理（`DEFAULT` 只有 1 个 ME），RingBuffer 全局 FIFO，因此真实引擎与参照簿看到的是**同一顺序**的命令序列。
2. **参照簿与真实簿语义一致**：`OrderBookNaiveImpl` 与 `OrderBookDirectImpl` 的价格-时间优先、IOC/FOK_BUDGET/撤单/改价语义一致；本测试在 `DEFAULT` 配置下真实簿也是 Naive，语义差异风险最小。
3. **生成器不做风控**：若某条命令被真实 RiskEngine 拒绝（例如余额/保证金不足），真实簿会与参照簿不同，最终快照必然不等。因此该断言同时覆盖了「风控不误杀有效命令」。
4. **种子固定**：相同 seed 生成完全相同命令流与参照快照，便于回归定位。

---

## 5. 线程模型与时序

```text
测试线程
  └─ api.submitCommand × 1,001,000  ──►  RingBuffer
                                          │
                     G(GroupingProcessor) │ 分配 eventsGroup、清理 matcherEvent/marketData
                                          ▼
                     R1(RiskEngine.preProcessCommand)   ← 风控冻结/保证金检查
                                          ▼
                     ME(MatchingEngineRouter → IOrderBook) ← 撮合
                                          ├──────────────► R2(RiskEngine.handlerRiskRelease) 结算
                                          └──────────────► E(ResultsHandler + api.processResult) → latch.countDown()
```

- 测试线程只做「发布 + 等待」，真正的处理全在 Disruptor 线程。
- E 与 R2 并列；latch 只保证「已到达 E」，不保证 R2 已结算。
- 之后的 `requestCurrentOrderBook` 是一条新命令，ME 按 FIFO 处理，因此簿快照一定包含此前所有撮合结果。
- `totalBalanceReport()` 是 `BINARY_DATA_QUERY`，其 RE 段在 R1 处理；R1 在 `eventsGroup` 边界会等待 R2 追平（`TwoStepMasterProcessor` → `TwoStepSlaveProcessor.handlingCycle`），因此报告能看到结算后的余额。见 [TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L98-L163)、[TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L87-L114)。
- `container.totalBalanceReport()` 还会校验 `openInterestLong == openInterestShort`，不相等直接抛异常（[ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L310-L321)）。

---

## 6. 两个用例的差异

| 项 | `manyOperationsMargin` | `manyOperationsExchange` |
| --- | --- | --- |
| 符号 | `SYMBOLSPEC_EUR_USD`（id 5991） | `SYMBOLSPEC_ETH_XBT`（id 9269） |
| 类型 | `FUTURES_CONTRACT` | `CURRENCY_EXCHANGE_PAIR` |
| 资金币种 | USD / EUR | XBT / ETH |
| 风控路径 | `placeOrder` → `canPlaceMarginOrder` + `pendingHold` | `placeOrder` → `placeExchangeOrder` 冻结 |
| 费用 | maker/taker = 0 | maker/taker = 0 |
| 持仓 | 有 `position`（`openVolume/profit`） | 无持仓，只有账户余额 |

两个符号的规格见 [TestConstants.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestConstants.java#L133-L169)。

---

## 7. 注意点与不确定项

1. **`ITExchangeCoreIntegrationStressLatency` 使用的是 `DEFAULT`**：其 `getPerformanceConfiguration()` 返回 `PerformanceConfiguration.DEFAULT`，因此名为 Latency 却跑 Naive 配置，`OrderBookDirectImpl` 未被该压测覆盖。判断依据是源码，见 [ITExchangeCoreIntegrationStressLatency.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationStressLatency.java#L5-L10)。是否为有意设计无法从代码确认（标注为不确定）。
2. **时长不可控**：`ordersLatch.await()` 没有超时参数，只能依赖 `@Timeout(60)` 中断；在慢机器上百万命令 + 每 10 秒一次的 L2 请求可能接近上限。
3. **生成器不是独立模型**：参照簿用的是 `OrderBookNaiveImpl` 和固定的 `SYMBOLSPEC_EUR_USD`，而不是按被测符号重建；它验证的是撮合顺序一致性，而不是「两个不同 spec 的引擎结果」。
4. **E 阶段先于 R2**：latch 归零不代表 R2 结算完成。最终余额断言依赖 R1 的组边界同步；严格来说这属于对实现的静态推演，未做运行时插桩验证。
5. **`setConsumer` 在 `usersInit` 之后**：初始化命令不会触发 latch；`ApiNop` 的完成依赖其 `join()`，与 consumer 无关。
6. 生成器会把 `cmd.matcherEvent` 置空后再转成 API 命令（[TestOrdersGenerator.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestOrdersGenerator.java#L226-L233)），所以真实引擎不会收到参照簿的事件对象。

---

## 8. 运行方式

```bash
mvn -Pit -Dtest=ITExchangeCoreIntegrationStressBasic test
mvn -Pit -Dtest=ITExchangeCoreIntegrationStressLatency test
```

（命令未实际执行；`-Pit` 是 `**/IT*.java` 生效的前提，见 [pom.xml](file:///System/Volumes/Data/resource/github/exchange-core/pom.xml#L414-L438)。）
