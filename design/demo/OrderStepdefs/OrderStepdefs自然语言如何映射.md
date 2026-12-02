## 一句话定位

[OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L41-L50) 不是 JUnit 测试类，而是 Cucumber-JVM 的 **Java8 Lambda Glue 类**：它没有 `@Test` 方法，所有 `Given/When/Then` 都在**构造器里**通过 lambda 注册；Cucumber 每个 Scenario 实例化它一次，然后把 feature 文本逐条匹配到这些闭包，闭包再去驱动 `ExchangeTestContainer`，最终把命令投进 Exchange Core 的 RingBuffer。

---

## 1. 谁把 OrderStepdefs 跑起来

```
mvn test
 └─ surefire 默认匹配 **/*Tests.java
     └─ RunCukeNaiveTests（@Suite）
         └─ cucumber engine（@IncludeEngines("cucumber")）
             └─ @SelectClasspathResources → basic.feature / risk.feature
                 └─ 每个 Scenario: 新建 OrderStepdefs → 执行 step
```

关键点：

- 依赖是 `cucumber-java8` + `cucumber-junit-platform-engine` 7.2.3，见 [pom.xml](file:///System/Volumes/Data/resource/github/exchange-core/pom.xml#L245-L260)。
- 入口 [RunCukeNaiveTests.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/RunCukeNaiveTests.java#L19-L27)：`@Suite` + `@IncludeEngines("cucumber")` + 两个 feature 资源。
- **glue 没有显式配置**。Cucumber 7.2.3 的 `CucumberEngineOptions.getGlue()` 默认值是 `classpath:`（我在 `~/.m2` 里反编译确认），所以会扫描整个测试 classpath，因此不在 feature 同包的 `exchange.core2.tests.steps.OrderStepdefs` 也能被发现。
- `@Suite` 只负责把 feature 交给 cucumber 引擎；JUnit Jupiter **不会**参与 glue 类的生命周期。

---

## 2. 构造器就是“注册表”

Cucumber 的 `Java8Backend.buildWorld()` 对每个 Scenario 调用 `ObjectFactory.getInstance(OrderStepdefs.class)`，构造器体执行时通过 `LambdaGlueRegistry`（ThreadLocal）把定义登记进当前 Scenario 的 Glue。所以构造器里的四类声明就是运行时的全部行为：

### 2.1 自定义参数类型

[OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L73-L80)

```java
ParameterType("symbol", "EUR_USD|ETH_XBT", symbolSpecificationMap::get);
ParameterType("user",   "Alice|Bob|Charlie", users::get);
```

- `{user}` 匹配到 `Alice | Bob | Charlie` 后，由 `Map<String,Long>` 转成 `Long uid`（1440001/2/3）。
- `{symbol}` 转成 `CoreSymbolSpecification`，值来自 [TestConstants.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestConstants.java#L133-L169) 里的 `SYMBOLSPEC_EUR_USD` / `SYMBOLSPEC_ETH_XBT`。
- `{word}`、`{long}` 是 Cucumber 内置类型；`\\(` 用来转义字面量括号。

### 2.2 DataTable → L2MarketDataHelper

[OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L82-L102)

- 这里注册的是 `DataTableDefinitionBody<L2MarketDataHelper>`，目标类型由 lambda 返回类型推断。于是 `Then("An {symbol} order book is:")` 的 DataTable 参数会被自动转成 `L2MarketDataHelper`。
- `table.rows(0)` **不是只取第 0 行**：Cucumber 的 `DataTable.rows(int)` 等价于 `rows(fromRow, height())`，即“从该行到末尾”。所以它先是整表拷贝，发现首行首列是 `bid` 才用 `rows(1)` 跳表头。
- 每行：第 0 列非空 → `addBid(price, volume)`；否则 → `addAsk(price, 第 2 列)`。`L2MarketDataHelper` 每行固定 `orders = 1`，不合并同价档，见 [L2MarketDataHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/L2MarketDataHelper.java#L195-L207)。

### 2.3 真正的生命周期 Hook

[OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L104-L112)

```java
Before(... -> { container = ExchangeTestContainer.create(testPerformanceConfiguration); container.initBasicSymbols(); });
After(...  -> { if (container != null) container.close(); });
```

注意：类上还标了 `@BeforeEach` / `@AfterEach`（[L53-L64](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L53-L64)），但 **Cucumber 不处理 JUnit 生命周期注解**，这两个方法实际不会被执行，是冗余代码。真正生效的是构造器里注册的 `Before/After`。

### 2.4 每个 Step 闭包

`Given("New client {user} has a balance:")`、`When("A client {user} places ...")`、`Then("The order {long} is partly matched...")` 等，都是“闭包 = 断言/操作实现”。

---

## 3. 每个 Scenario 的状态隔离

字段全部挂在实例上（[L43-L51](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L43-L51)）：

| 字段 | 作用 |
|---|---|
| `container` | 整个 Scenario 共享的 Exchange 实例 |
| `orders` | `orderId -> ApiPlaceOrder`，供后续 move/cancel 取 symbol/uid/action |
| `matcherEvents` | **最近一次**下单/move 命令返回的事件链 |

Cucumber 的 `DefaultObjectFactory` 在 Scenario 开始时 `start()`、结束时 `stop()`（`stop()` 清空缓存），所以每个 Scenario 拿到新实例，字段天然重置；`Before` 再新建 ExchangeCore，`After` 关闭。这就是为什么 `basic.feature` 的 Background 在每个 Scenario 都能重新创建 Alice/Bob 的账户。

---

## 4. 一条 Step 的完整执行链

### 4.1 入金

[L114-L134](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L114-L134)

构造 `ApiAddUser` + 每条余额一个 `ApiAdjustUserBalance`，然后 `container.getApi().submitCommandsSync(cmds)`。

[ExchangeApi.submitCommandsSync](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L175-L182) 的实现是：前 n-1 条 `submitCommand` 异步投递，最后一条 `submitCommandAsync(...).join()`。由于 RingBuffer 是全局 FIFO，等待最后一条在 ResultsHandler 完成，就等价于前面全部处理完。

### 4.2 下单（最核心）

[L136-L147](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L136-L147) → [aClientPassAnOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L277-L306)

```java
ApiPlaceOrder order = builder.build();
orders.put(orderId, order);                       // 先记录，供后续 move/cancel
container.getApi()
    .submitCommandAsyncFullResponse(order)        // 返回完整 OrderCommand
    .thenAccept(cmd -> { ...断言 resultCode/回显字段...; matcherEvents = cmd.extractEvents(); })
    .join();
```

底层链路：

1. `submitCommandAsyncFullResponse` → `NEW_ORDER_TRANSLATOR` + `ringBuffer.publishEvent`，并把 `future` 放进 `promises[seq]`，见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L198-L211)。
2. 处理器 DAG：`G(Grouping) → R1(Risk) → ME(Matching) → (R2(RiskRelease) ∥ E(ResultsHandler))`，见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L165-L208)。
3. E 线程执行 `resultsHandler.onEvent(...)` 后调用 `api.processResult(seq, cmd)`（[L205-L208](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L205-L208)），`processResult` 从 `promises` 取出 consumer 并 `complete`（[L64-L73](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L64-L73)）。
4. `thenAccept` 的断言体因此在 **E 线程**上同步执行；抛出的异常被包进 dependent future，最终由 Cucumber 线程的 `.join()` 以 `CompletionException` 重新抛出。
5. `extractEvents()` 只是遍历 `matcherEvent -> nextEvent` 链（[OrderCommand.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/cmd/OrderCommand.java#L129-L147)）。

### 4.3 成交断言

[theOrderIsMatched](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L308-L321)

```java
evt.matchedOrderId        == orderId      // 被撮合方（maker）的订单号
evt.matchedOrderUid       == maker.uid
evt.matchedOrderCompleted == completed    // maker 是否被吃完
evt.size == lastQty; evt.price == lastPx
evt.bidderHoldPrice == ...                // maker 为 BID 时的冻结价
```

所以 BDD 里写 `Then The order 101 is partially matched...` 出现在“Bob 下 BID 201”之后——这条断言读的是 **Bob 的 taker 命令响应**里、指向 maker 101 的事件。`No trade events` 则断言 `matcherEvents.size() == 0`。

顺带一个源码约束：BID 的 `reservePrice` 在这里不是可选项。[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L452-L472) 要求 `reserveBidPrice >= price`，否则返回 `RISK_INVALID_RESERVE_BID_PRICE`，这就是 feature 里所有 BID 都带 `reservePrice` 的原因。

### 4.4 订单簿断言

[L175-L178](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L175-L178)

`container.requestCurrentOrderBook(symbolId)` → [ExchangeApi.requestOrderBookAsync(symbol, -1)](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L694-L711)：发 `ORDER_BOOK_REQUEST`，ME 把快照写进 `cmd.marketData`，Future 取 `marketData`。比较用 `L2MarketData.equals`，逐档比较价格/量/笔数（[L2MarketData.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/L2MarketData.java#L122-L141)），所以表格必须与真实档位完全一致。

### 4.5 余额 / 挂单断言

- [A balance of a client...](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L188-L197)：`getUserProfile(uid)` → `processReport(new SingleUserReportQuery(uid))`。
- 报告是 `BINARY_DATA_QUERY`，在 ME 和 RE 各算一段再合并：
    - ME 段：`SingleUserReportQuery.process(MatchingEngineRouter)` 遍历订单簿 `findUserOrders(uid)`；
    - RE 段：`process(RiskEngine)` 取 `UserProfile.accounts`；
    - 见 [SingleUserReportQuery.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/api/reports/SingleUserReportQuery.java#L63-L107) 和 [BinaryCommandsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/BinaryCommandsProcessor.java#L121-L130)。
- [A client ... orders:](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L199-L235) 用 `profile.fetchIndexedOrders()` 拿 ME 侧 `Order`，逐字段比对。

### 4.6 move / cancel

- move：[moveOrder](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L323-L336) → `submitCommandSync(move, validator)` → `submitCommandAsyncFullResponse(...).join()`；同时把 `matcherEvents` 换成 MOVE 命令产生的事件（所以 move 后可以断言“202 被完全成交”）。
- cancel：[L252-L274](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L252-L274) 断言响应里有一条 `REDUCE` 事件且 size 等于撤销量。

---

## 5. 线程与时序要点

1. `.join()` 只等到 **E（ResultsHandler）**，不保证 R2 已结算。但 R2 是在 R1 线程处理下一条命令前同步驱动的，而随后的余额查询会作为新命令进入 R1，所以“下一条命令的 R1 阶段”一定发生在“前一条命令的 R2”之后，余额断言是确定性的。
2. 断言代码运行在 E 线程（`thenAccept` 在 `future.complete()` 的调用线程执行），Cucumber 线程只是 `.join()` 等待并在失败时重抛。
3. `matcherEvents` / `orders` 是实例字段，Scenario 间隔离；但 **同一 Scenario 内** `matcherEvents` 只保留最后一次命令的事件，所以 Then 必须紧跟在对应的 When 之后。
4. `container.close()` → `exchangeCore.shutdown(3000, MILLISECONDS)`（[ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L451-L454)），每个 Scenario 都会重建/销毁 Disruptor 线程。

---

## 6. 三个 Runner 的差异只是配置

| Runner | `testPerformanceConfiguration` | 订单簿实现 |
|---|---|---|
| [RunCukeNaiveTests](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/RunCukeNaiveTests.java#L31-L39) | `baseBuilder()` | `OrderBookNaiveImpl` |
| [RunCukesDirectLatencyTests](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/RunCukesDirectLatencyTests.java#L31-L40) | `latencyPerformanceBuilder()` | `OrderBookDirectImpl` |
| [RunCukesDirectThroughputTests](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/RunCukesDirectThroughputTests.java#L31-L40) | `throughputPerformanceBuilder()` | `OrderBookDirectImpl`，4 ME / 2 RE |

配置通过 `PLUGIN_PROPERTY_NAME` 注册的 `EventListener` 在 `TestRunStarted` 时写入静态字段，`TestRunFinished` 时置空。这是一个“全局侧信道”，因为 glue 类无法从外部注入构造参数。配置默认值见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L146)。

---

## 7. 如何验证 / 阅读建议

```bash
mvn -Dtest=RunCukeNaiveTests test
```

建议的阅读顺序：

1. [basic.feature](file:///System/Volumes/Data/resource/github/exchange-core/src/test/resources/exchange/core2/tests/features/basic.feature#L13-L50) —— 先看业务语义；
2. 本类的 `aClientPassAnOrder` / `theOrderIsMatched` —— 看断言到底读的是谁的视角；
3. [ExchangeTestContainer](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L126-L159) —— 看测试脚手架如何 build/startup；
4. [ExchangeApi.submitCommandAsync](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L198-L211) + [ExchangeCore 的 E 阶段](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L199-L208) —— 看 `.join()` 究竟等到哪一步。

几个容易踩的坑：

- `@BeforeEach/@AfterEach` 是无效代码，不要以为它在管理容器；
- `{word}` 是大小写敏感的字面量，`BID/ASK/GTC/IOC` 写错会在 `OrderAction.valueOf`/`OrderType.valueOf` 处抛异常而不是断言失败；
- `An {symbol} order book is:` 的表头只在首行首列为 `bid` 时才跳过；
- `assertEquals(orderBook.build(), ...)` 要求你给出的档位与真实订单簿**逐档完全一致**（多一档、少一档都会失败）；
- 所有 BID 必须带 `reservePrice` 且 `>= price`，否则被风控拒绝。