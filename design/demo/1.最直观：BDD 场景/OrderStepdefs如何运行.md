`exchange.core2.tests.steps.OrderStepdefs` 可以理解为 **Exchange Core 的 BDD（Behavior-Driven Development，行为驱动开发）测试适配层**。

它本身通常不实现撮合算法，也不直接实现资金冻结逻辑，而是负责把 `.feature` 文件中的自然语言测试步骤，转换成 Exchange Core 的 Java API 调用，再验证执行结果。

你可以把它理解为：

**basic.feature 描述业务场景 → OrderStepdefs 翻译成 Java 操作 → ExchangeApi 提交命令 → ExchangeCore 执行 → OrderBook / RiskEngine 处理 → 测试断言结果。**

这也是阅读 Exchange Core 源码非常好的入口，因为它把业务行为和底层撮合实现连接起来。

# **一、先理解整体运行架构**

**1. basic.feature / risk.feature**

Gherkin：Given / When / Then

**2. Cucumber Test Runner**

解析 Feature，匹配 Step Definition

**3. OrderStepdefs.java**

将业务步骤转换为 Java 方法调用

**4. ExchangeApi**

提交下单、改单、撤单等命令

**5. ExchangeCore / Disruptor**

事件队列、命令处理、事件串行化

**OrderBook**

撮合、改单、撤单

**RiskEngine**

余额校验、冻结、结算

**6. Events / Reports / Assertions**

收集成交事件、订单簿和账户余额，验证预期结果

这里最重要的是区分两个角色：

- Cucumber 负责测试流程的组织和执行。
- Exchange Core 负责真实的交易业务处理。

`OrderStepdefs` 是两者之间的桥梁。

# **二、OrderStepdefs 的源码结构**

源码位置：

[OrderStepdefs.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java?utm_source=chatgpt.com)

当前仓库的实现有几个关键成员：

```
public class OrderStepdefs implements En {

    private ExchangeTestContainer container;

    private List<MatcherTradeEvent> matcherEvents;

    private final Map<Long, ApiPlaceOrder> orders =
        new HashMap<>();

    final Map<String, CoreSymbolSpecification>
        symbolSpecificationMap = new HashMap<>();

    final Map<String, UUID> users = new HashMap<>();

    private AtomicLong uniqueIdCounterLong =
        new AtomicLong();

}
```

逐个理解：

| 成员                       | 作用                             |
| ------------------------ | ------------------------------ |
| `container`              | 测试用的交易所实例容器                    |
| `matcherEvents`          | 保存最近一次订单操作产生的撮合事件              |
| `orders`                 | 保存测试订单 ID 与下单请求的映射             |
| `symbolSpecificationMap` | 将 EUR_USD、ETH_XBT 映射到交易对定义     |
| `users`                  | 将 Alice、Bob、Charlie 映射到内部用户 ID |
| `uniqueIdCounterLong`    | 生成唯一的资金调整交易 ID                 |

这里有一个值得注意的设计：

`OrderStepdefs` 并没有直接持有 `OrderBook` 或 `RiskEngine`，而是持有 `ExchangeTestContainer`。

这意味着它测试的是完整交易所执行链路，而不是单独测试撮合算法。

# **三、它是如何被 Cucumber 加载和运行的？**

这是理解整个类的关键。

## **1. 从 Runner 开始**

入口类：

`RunCukeNaiveTests.java`

核心代码：

```
@Suite
@IncludeEngines("cucumber")
@SelectClasspathResources({
    @SelectClasspathResource(
        "exchange/core2/tests/features/basic.feature"),
    @SelectClasspathResource(
        "exchange/core2/tests/features/risk.feature"),
    @SelectClasspathResource(
        "exchange/core2/tests/features/account.feature")
})
public class RunCukeNaiveTests {
}
```

这里涉及三个概念：

- `@Suite`：通过 JUnit Platform 启动测试套件。
- `@IncludeEngines("cucumber")`：指定由 Cucumber Test Engine 执行。
- `@SelectClasspathResources`：指定要加载的 Feature 文件。

因此，它不是通过 `OrderStepdefs.main()` 启动的，也不是直接调用某个测试方法。

真正的运行关系是：

```
JUnit Platform
    |
    v
RunCukeNaiveTests
    |
    v
Cucumber Test Engine
    |
    v
扫描 Feature 文件
    |
    v
加载 Step Definitions
    |
    v
执行 Scenario
```

Runner 还通过 `CukeNaiveLifeCycleHandler` 在测试开始时设置：

```
OrderStepdefs.testPerformanceConfiguration =
    PerformanceConfiguration.baseBuilder().build();
```

这样 Stepdefs 创建交易所时，就知道采用哪种性能配置。

测试结束后将它恢复为 null。

源码：[RunCukeNaiveTests.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/RunCukeNaiveTests.java?utm_source=chatgpt.com)。

## **2. 为什么 OrderStepdefs 实现 En？**

```
public class OrderStepdefs implements En
```

`En` 是 Cucumber Java 8 的 Lambda DSL 接口。

普通 Cucumber 写法可能是：

```
@When("用户提交买单")
public void placeBuyOrder() {
    // ...
}
```

而这里采用 Lambda 注册：

```
When(
    "A client {user} places an {word} order ...",
    (UUID clientId, String side, ...) -> {
        // ...
    }
);
```

也就是说：

**OrderStepdefs 的构造函数负责向 Cucumber 注册所有 Given、When、Then 的匹配规则。**

Cucumber 解析 Feature 文件时，会根据步骤文本匹配这些规则，并调用相应 Lambda。

这与 Spring 的 Controller 映射有一点类似：

| Spring MVC        | Cucumber               |
| ----------------- | ---------------------- |
| `@RequestMapping` | `Given / When / Then`  |
| HTTP URL          | Feature 步骤文本           |
| Controller 方法     | Lambda Step Definition |
| HTTP 参数绑定         | Cucumber ParameterType |
| HTTP 请求执行         | Scenario Step 执行       |

Cucumber 官方文档也明确说明，Step Definition 就是将 Gherkin 步骤与实际执行方法连接起来的机制。

[image](https://www.google.com/s2/favicons?domain=https://cucumber.io\&sz=32)

Cucumber+1



# **四、构造函数具体做了什么？**

这是整个 `OrderStepdefs` 最重要的部分之一。

我们分四块看。

## **1. 注册交易对**

```
symbolSpecificationMap.put(
    "EUR_USD", SYMBOLSPEC_EUR_USD);

symbolSpecificationMap.put(
    "ETH_XBT", SYMBOLSPEC_ETH_XBT);
```

这里维护测试使用的交易对。

例如 Feature 中：

```
When A client Alice places an ASK order 101
at 1600@7 (type: GTC, symbol: EUR_USD)
```

Cucumber 看到 `{symbol}` 后，会匹配：

```
ParameterType(
    "symbol",
    "EUR_USD|ETH_XBT",
    symbolSpecificationMap::get
);
```

最终将字符串：

```
EUR_USD
```

转换为：

```
CoreSymbolSpecification
```

所以 Lambda 接收到的不是字符串，而是交易对对象。

## **2. 注册用户**

```
users.put("Alice", TestConstants.UID_1);
users.put("Bob", TestConstants.UID_2);
users.put("Charlie", TestConstants.UID_3);
```

然后：

```
ParameterType(
    "user",
    "Alice|Bob|Charlie",
    users::get
);
```

Feature 中：

```
A client Alice places an ASK order
```

最终会将 Alice 转换为内部 UUID。

这相当于测试环境中的用户身份映射。

## **3. 注册 DataTableType**

这段代码很值得研究：

```
DataTableType((DataTable table) -> {

    DataTable subTable = table.rows(0);

    if (table.row(0).get(0) != null
        && table.row(0).get(0).trim().equals("bid")) {

        subTable = table.rows(1);
    }

    final L2MarketDataHelper l2helper =
        new L2MarketDataHelper();

    for (int i = 0; i < subTable.height(); i++) {

        List<String> row = subTable.row(i);

        int price = Integer.parseInt(row.get(1));

        String bid = row.get(0);

        if (bid != null && bid.length() > 0) {
            l2helper.addBid(
                price, Integer.parseInt(bid));
        } else {
            l2helper.addAsk(
                price, Integer.parseInt(row.get(2)));
        }
    }

    return l2helper;
});
```

为什么需要它？

因为 Feature 使用自然语言表格描述订单簿：

```
Then An EUR_USD order book is:
  | bid | price | ask |
  |     | 1600  | 7   |
  | 4   | 1550  |     |
```

Cucumber 默认只知道这是一个 `DataTable`。

而这里通过 `DataTableType` 把它转换成：

```
L2MarketDataHelper
```

其含义：

```
ASK:
  price = 1600
  volume = 7

BID:
  price = 1550
  volume = 4
```

后面就可以直接与 Exchange Core 返回的真实 L2 订单簿比较。

这是一个很典型的测试适配器设计：

**把业务可读的测试数据，转换为系统能够理解的领域对象。**

## **4. 注册 Before / After**

```
Before((HookNoArgsBody) -> {
    container =
        ExchangeTestContainer.create(
            testPerformanceConfiguration);

    container.initBasicSymbols();
});

After((HookNoArgsBody) -> {
    if (container != null) {
        container.close();
    }
});
```

这两段决定了每个 Scenario 的生命周期。

**Scenario 生命周期**

1. **Before**

   创建 `ExchangeTestContainer`。
2. **初始化交易所**

   创建 ExchangeCore，启动 Disruptor，注册 EUR_USD、ETH_XBT。
3. **执行 Background**

   创建测试用户，初始化用户资金。
4. **执行 Scenario**

   下单、撮合、改单、查询订单簿、断言。
5. **After**

   关闭 ExchangeCore，释放测试资源。

注意，`Before` 和 `After` 是 Cucumber 的 Scenario Hooks，不是这里导入的 JUnit `@BeforeEach` 和 `@AfterEach`。

因此每个 Scenario 都有独立的交易所测试容器，不应该把前一个 Scenario 的订单簿状态带到下一个 Scenario。

# **五、以 basic.feature 为例：一条 Gherkin 是如何执行的？**

源码：

[basic.feature](https://github.com/exchange-core/exchange-core/blob/master/src/test/resources/exchange/core2/tests/features/basic.feature?utm_source=chatgpt.com)

我们选择其中的第一条订单操作。

Feature：

```
When A client Alice places an ASK order 101
at 1600@7 (type: GTC, symbol: <symbol>)
```

对应 `OrderStepdefs`：

```
When(
    "A client {user} places an {word} order {long} at {long}@{long} \\(type: {word}, symbol: {symbol})",
    (UUID clientId,
     String side,
     Long orderId,
     Long price,
     Long size,
     String orderType,
     CoreSymbolSpecification symbol) -> {

        aClientPassAnOrder(
            clientId,
            side,
            orderId,
            price,
            size,
            orderType,
            symbol,
            0,
            CommandResultCode.SUCCESS);
    });
```

这里发生了参数绑定：

| Feature 参数 | Java 参数     | 转换结果                    |
| ---------- | ----------- | ----------------------- |
| Alice      | `clientId`  | Alice 对应的 UUID          |
| ASK        | `side`      | 字符串 ASK                 |
| 101        | `orderId`   | Long 101                |
| 1600       | `price`     | Long 1600               |
| 7          | `size`      | Long 7                  |
| GTC        | `orderType` | 字符串 GTC                 |
| EUR_USD    | `symbol`    | CoreSymbolSpecification |

然后调用：

```
aClientPassAnOrder(...)
```

这才是真正进入 Exchange Core API 的地方。

## **1. aClientPassAnOrder：构造下单命令**

核心代码：

```
private void aClientPassAnOrder(
    UUID clientId,
    String side,
    long orderId,
    long price,
    long size,
    String orderType,
    CoreSymbolSpecification symbol,
    long reservePrice,
    CommandResultCode resultCode) {

    ApiPlaceOrder.ApiPlaceOrderBuilder builder =
        ApiPlaceOrder.builder()
            .uid(clientId)
            .orderId(TestConstants.orderIdOf(orderId))
            .price(price)
            .size(size)
            .action(OrderAction.valueOf(side))
            .orderType(OrderType.valueOf(orderType))
            .symbol(symbol.symbolId);

    if (reservePrice > 0) {
        builder.reservePrice(reservePrice);
    }

    final ApiPlaceOrder order = builder.build();

    orders.put(orderId, order);

    // ...
}
```

这里的核心是：

```
ApiPlaceOrder
```

它把 Feature 中描述的订单转换为 Exchange Core 的 API 命令。

例如：

```
Alice
ASK
OrderId = 101
Price = 1600
Size = 7
GTC
EUR_USD
```

转换成：

```
ApiPlaceOrder.builder()
    .uid(aliceUid)
    .orderId(orderId)
    .price(1600)
    .size(7)
    .action(OrderAction.ASK)
    .orderType(OrderType.GTC)
    .symbol(symbolId)
    .build();
```

另外：

```
orders.put(orderId, order);
```

为什么要保存？

因为后续改单、撤单、成交验证，都需要知道原始订单的用户、交易对和其他属性。

## **2. submitCommandAsyncFullResponse：提交命令并获取完整结果**

接下来：

```
container.getApi()
    .submitCommandAsyncFullResponse(order)
    .thenAccept(cmd -> {

        assertThat(
            cmd.getOrderId(),
            is(TestConstants.orderIdOf(orderId)));

        assertThat(
            cmd.resultCode,
            is(resultCode));

        assertThat(
            cmd.getUid(),
            is(clientId));

        assertThat(cmd.price, is(price));
        assertThat(cmd.size, is(size));

        assertThat(
            cmd.action,
            is(OrderAction.valueOf(side)));

        assertThat(
            cmd.orderType,
            is(OrderType.valueOf(orderType)));

        assertThat(cmd.symbol, is(symbol.symbolId));

        OrderStepdefs.this.matcherEvents =
            cmd.extractEvents();

    }).join();
```

这里是整个测试中非常重要的一段。

它做了三件事：

**第一：提交命令。**

```
submitCommandAsyncFullResponse(order)
```

调用 ExchangeApi，将 API 命令转换并提交给交易所内部处理流程。

**第二：获取完整命令结果。**

与只返回 `CommandResultCode` 不同，`submitCommandAsyncFullResponse` 可以取得完整的 `OrderCommand` 响应，包括撮合事件等信息。

**第三：等待执行完成。**

```
.join();
```

这里非常重要。

虽然 API 是异步提交，但测试通过 `join()` 等待结果返回。

因此下一条 Gherkin 步骤执行时，可以依赖上一条命令已经处理完成的状态。

这使得：

```
When Alice places an ASK order
Then The order book is ...
```

能够按照预期顺序执行。

## **3. 那么 matcherEvents 是什么？**

```
OrderStepdefs.this.matcherEvents =
    cmd.extractEvents();
```

这里保存的是订单操作生成的撮合事件。

例如：

```
订单进入订单簿，但没有成交：

matcherEvents = []

订单与对手盘成交：

matcherEvents = [
    MatcherTradeEvent(TRADE, ...)
]
```

因此，后续的：

```
Then The order 101 is partially matched.
```

不是重新执行撮合，而是检查上一步执行后留下来的撮合结果。

这点要记住：

**When 负责执行操作，Then 负责验证操作的结果。**

# **六、The order is matched：如何验证成交？**

对应方法：

```
private void theOrderIsMatched(
    long orderId,
    long lastPx,
    long lastQty,
    boolean completed,
    Long bidderHoldPrice) {

    assertThat(matcherEvents.size(), is(1));

    MatcherTradeEvent evt = matcherEvents.get(0);

    assertThat(
        evt.getMatchedOrderId(),
        is(TestConstants.orderIdOf(orderId)));

    assertThat(
        evt.getMatchedOrderUid(),
        is(orders.get(orderId).uid));

    assertThat(
        evt.matchedOrderCompleted,
        is(completed));

    assertThat(
        evt.eventType,
        is(MatcherEventType.TRADE));

    assertThat(evt.size, is(lastQty));

    assertThat(evt.price, is(lastPx));

    if (bidderHoldPrice != null) {
        assertThat(
            evt.bidderHoldPrice,
            is(bidderHoldPrice));
    }
}
```

这个方法特别值得你从交易系统角度理解。

它验证的不是订单是否提交成功，而是撮合引擎产生的实际成交结果。

例如 Feature：

```
Then The order 101 is partially matched.
LastPx: 1600, LastQty: 2
```

对应断言：

| 断言                               | 含义             |
| -------------------------------- | -------------- |
| `matcherEvents.size() == 1`      | 产生一条撮合事件       |
| `matchedOrderId == 101`          | 对手方订单 ID 是 101 |
| `matchedOrderUid`                | 对手方用户是 Alice   |
| `eventType == TRADE`             | 事件类型为成交        |
| `size == 2`                      | 成交数量为 2        |
| `price == 1600`                  | 成交价格为 1600     |
| `matchedOrderCompleted == false` | 对手方订单没有完全成交    |

这里有个细节：

`matchedOrderId` 指向的是被动方订单，也就是订单簿中原来存在的订单。

所以这笔交易中：

```
Bob：主动买入，Taker
Alice：原有卖单，Maker

MatcherTradeEvent:
    matchedOrderId = Alice 的 101
    matchedOrderUid = Alice
    price = 1600
    size = 2
```

这也是为什么测试可以通过 `orders.get(orderId)` 找到被动方订单的用户信息。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1

# **七、改单是如何从 Stepdefs 进入 OrderBook 的？**

Feature：

```
When A client Alice moves a price to 1580
of the order 101
```

对应：

```
When(
    "A client {user} moves a price to {long} of the order {long}",
    (UUID clientId, Long newPrice, Long orderId) -> {
        moveOrder(
            clientId,
            newPrice,
            orderId,
            CommandResultCode.SUCCESS);
    });
```

继续调用：

```
private void moveOrder(
    UUID clientId,
    long newPrice,
    long orderId,
    CommandResultCode resultCode2) {

    ApiPlaceOrder initialOrder = orders.get(orderId);

    final ApiMoveOrder moveOrder =
        ApiMoveOrder.builder()
            .symbol(initialOrder.symbol)
            .uid(clientId)
            .orderId(TestConstants.orderIdOf(orderId))
            .newPrice(newPrice)
            .build();

    container.submitCommandSync(moveOrder, cmd -> {
        assertThat(cmd.resultCode, is(resultCode2));
        assertThat(cmd.getOrderId(),
            is(TestConstants.orderIdOf(orderId)));
        assertThat(cmd.getUid(), is(clientId));

        matcherEvents = cmd.extractEvents();
    });
}
```

这里的逻辑是：

1. 通过原始订单找到交易对。
2. 构建 `ApiMoveOrder`。
3. 提交改单命令。
4. 等待处理完成。
5. 验证命令结果。
6. 保存改单产生的撮合事件。

特别注意：

```
matcherEvents = cmd.extractEvents();
```

为什么改单也要提取撮合事件？

因为改单可能触发立即撮合。

在我们的案例中：

```
Alice 原始 ASK：1600 @ 5
Bob 原始 BID：1583 @ 4

Alice 修改为：1580 @ 5
```

改单触发撮合：

```
成交：1583 @ 4
剩余：1580 @ 1
```

因此，后续的：

```
Then The order 202 is fully matched.
LastPx: 1583, LastQty: 4
```

实际上验证的是刚才 `moveOrder()` 产生的撮合事件。

# **八、订单簿断言是如何实现的？**

Feature：

```
Then An EUR_USD order book is:
  |   | 1580 | 1 |
  | 4 | 1550 |   |
```

对应：

```
Then(
    "An {symbol} order book is:",
    (CoreSymbolSpecification symbol,
     L2MarketDataHelper orderBook) -> {

        assertEquals(
            orderBook.build(),
            container.requestCurrentOrderBook(
                symbol.symbolId));
    });
```

这里有两步：

**第一步：构建预期订单簿。**

`DataTableType` 已经把 Gherkin 表格转换成 `L2MarketDataHelper`。

```
orderBook.build()
```

生成预期的 `L2MarketData`。

**第二步：查询实际订单簿。**

```
container.requestCurrentOrderBook(symbol.symbolId)
```

最终调用：

```
api.requestOrderBookAsync(symbol, -1).join();
```

获取 Exchange Core 当前真实的 L2 订单簿。

最后比较：

```
assertEquals(expected, actual);
```

这意味着测试不只是检查成交事件，还检查撮合完成后整个订单簿是否正确。

这两种验证非常重要：

- 成交事件验证：成交价格和数量是否正确。
- L2 验证：订单簿剩余挂单是否正确。

# **九、Background 和 Scenario Outline 是如何工作的？**

这是很多人第一次看 Cucumber 时容易忽略的地方。

当前 `basic.feature`：

```
Background:
  Given Users and their balances:
    | user  | asset | balance   |
    | Alice | USD   | 1000000   |
    | Alice | XBT   | 100000000 |
    | Alice | ETH   | 100000000 |
    | Bob   | USD   | 2000000   |
    | Bob   | XBT   | 100000000 |
    | Bob   | ETH   | 100000000 |

Scenario Outline: basic full cycle test
    ...
Examples:
  | symbol  |
  | EUR_USD |
  | ETH_XBT |
```

这里有两个重要机制。

**1. Background**

每次执行 Scenario 前，先执行 Background。

对应：

```
Given("Users and their balances:", ...)
```

实现中会：

```
cmds.add(ApiAddUser.builder().uid(uid).build());

cmds.add(ApiAdjustUserBalance.builder()
    .uid(uid)
    .transactionId(...)
    .currency(key)
    .amount(value)
    .build());

container.getApi().submitCommandsSync(cmds);
```

也就是说：

- 创建用户。
- 给用户充值。
- 等待这些命令执行完成。

**2. Scenario Outline**

`Scenario Outline` 配合 `Examples`，相当于参数化测试。

当前案例会执行两次：

| 执行次数 | symbol  |
| ---- | ------- |
| 第一次  | EUR_USD |
| 第二次  | ETH_XBT |

两次执行分别创建测试容器、初始化用户资金、执行撮合流程、关闭容器。

因此它不仅验证一个交易对，还验证同一套撮合行为适用于不同的交易对规格。

# **十、把整个运行过程串起来**

现在把源码中的关键方法整理成一张调用链。

## **OrderStepdefs 完整执行调用链**

**RunCukeNaiveTests**

JUnit Platform 启动 Cucumber Engine

**OrderStepdefs 构造函数**

注册 Given / When / Then / ParameterType / DataTableType

**Before**

`ExchangeTestContainer.create()`

`initBasicSymbols()`

**Background**

`Users and their balances`

创建用户、初始化余额

**When：下单**

`aClientPassAnOrder()`

→ `ApiPlaceOrder`

→ `submitCommandAsyncFullResponse()`

**Exchange Core 内部执行**

ExchangeApi → Disruptor → RiskEngine / MatchingEngineRouter → OrderBook

**Then：验证结果**

`theOrderIsMatched()`

`requestCurrentOrderBook()`

校验成交事件和订单簿

**After**

`container.close()`

关闭 ExchangeCore

这里的 `RiskEngine / MatchingEngineRouter / OrderBook` 才是交易所核心业务逻辑。`OrderStepdefs` 只负责组织测试和检查结果。

# **十一、从源码学习角度，我建议重点掌握这几个方法**

| 优先级 | 类 / 方法                                         | 你应该理解什么             |
| --- | ---------------------------------------------- | ------------------- |
| 1   | `OrderStepdefs.aClientPassAnOrder()`           | Feature 如何转换为下单 API |
| 2   | `ExchangeTestContainer.submitCommandSync()`    | 如何同步等待命令执行          |
| 3   | `ExchangeApi.submitCommandAsyncFullResponse()` | API 命令如何提交、返回完整结果   |
| 4   | `ExchangeCore`                                 | Disruptor 如何组织处理流水线 |
| 5   | `RiskEngine`                                   | 下单资金校验和冻结           |
| 6   | `MatchingEngineRouter`                         | 用户分片与撮合引擎之间如何协作     |
| 7   | `OrderBookDirectImpl`                          | 真正的价格匹配、部分成交、改单     |
| 8   | `MatcherTradeEvent`                            | 撮合结果如何表达            |
| 9   | `OrderStepdefs.theOrderIsMatched()`            | 如何验证成交结果            |

## **十二、一个容易忽略的版本问题**

我查阅的是当前 GitHub `master` 分支的源码。这个版本的 `OrderStepdefs` 使用 `UUID` 作为用户 ID，而你之前的 `ITCoreExample` 使用的是 `long uid`。

说明不同版本或分支可能存在 API 变化。

所以你在本地阅读时，应以自己 Checkout 的版本为准，尤其注意：

- `OrderStepdefs` 的用户 ID 类型。
- `ExchangeTestContainer` 的初始化逻辑。
- `ExchangeApi` 的异步提交方法。
- Cucumber 的版本和依赖。

相关源码：

- [OrderStepdefs.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java?utm_source=chatgpt.com)
- [ExchangeTestContainer.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java?utm_source=chatgpt.com)
- [RunCukeNaiveTests.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/RunCukeNaiveTests.java?utm_source=chatgpt.com)
- [Cucumber Step Definitions 官方文档](https://cucumber.io/docs/cucumber/step-definitions/?utm_source=chatgpt.com)

**最后给你一个源码阅读建议：**

你现在不要花太多时间研究 Cucumber 框架本身。理解 `OrderStepdefs` 的注册机制和调用方式就足够了。

真正值得深入的是下面这条链路：

```
ApiPlaceOrder
      |
      v
ExchangeApi
      |
      v
Disruptor RingBuffer
      |
      v
RiskEngine
      |
      v
MatchingEngineRouter
      |
      v
OrderBookDirectImpl
      |
      v
MatcherTradeEvent
      |
      v
RiskEngine 处理成交结果
      |
      v
OrderCommand 返回
      |
      v
OrderStepdefs 断言
```

尤其是 **RiskEngine → MatchingEngineRouter → OrderBook → RiskEngine** 这一段。

它能帮助你把之前研究的订单冻结、Maker/Taker、手续费、部分成交、改单、撤单全部串联起来。这才是 Exchange Core 最值得研究的核心业务流程。