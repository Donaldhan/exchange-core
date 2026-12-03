`ITExchangeCoreIntegration#basicFullCycleTest()` 是 Exchange Core 非常值得先读的一个集成测试。它把交易所最核心的订单生命周期串在一起：

**初始化交易环境 → 用户挂单 → 订单簿检查 → IOC 吃单 → 部分成交 → 新订单入簿 → 修改价格触发撮合 → 部分成交后撤单 → 全局资产守恒检查。**

它不仅测试撮合算法，还验证了 API 命令、RiskEngine、订单簿、成交事件、用户资产状态之间能否协同工作。

源码：[ITExchangeCoreIntegration.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegration.java?utm_source=chatgpt.com)

先注意一个结构细节：`basicFullCycleTest()` 本身是 `private` 方法，不是 JUnit 直接执行的测试入口。实际有两个测试方法调用它：

```
@Test
public void basicFullCycleTestMargin() {
    basicFullCycleTest(SYMBOLSPEC_EUR_USD);
}

@Test
public void basicFullCycleTestExchange() {
    basicFullCycleTest(SYMBOLSPEC_ETH_XBT);
}
```

所以相同的订单生命周期会分别在两个交易对上运行：

- `EUR_USD`：保证金交易类型（Margin）。
- `ETH_XBT`：现货兑换交易类型（Currency Exchange Pair）。

这也是这个测试设计得比较好的地方：用同一套交易流程验证不同交易类型的处理差异。

## **一、整体交易流程**

先看整个测试的订单变化：

1. **初始化交易环境**

   创建 ExchangeTestContainer，初始化交易对和用户。
2. **UID_1 提交两个 GTC 限价单**

   ASK 1600\@7、BID 1550\@4，价格没有交叉，不成交。
3. **UID_2 提交 IOC 买单**

   BID 1700\@2，吃掉 ASK 1600\@2，原卖单剩余 5。
4. **UID_2 再提交 GTC 买单**

   BID 1583\@4，没有立即成交，进入买盘。
5. **UID_1 修改原卖单价格**

   ASK 从 1600 改成 1580，与 BID 1583 交叉，成交 4，卖单剩余 1。
6. **验证最终订单簿和资产守恒**

   确认剩余订单状态正确，全局余额报告归零。

我们逐段看源码。

## **二、初始化：创建 ExchangeTestContainer**

源码：

```
private void basicFullCycleTest(final CoreSymbolSpecification symbolSpec) {
    try (final ExchangeTestContainer container =
                 ExchangeTestContainer.create(getPerformanceConfiguration())) {

        container.initBasicSymbols();
        container.initBasicUsers();

        // 后续交易测试
    }
}
```

这里有三个关键点：

**1. ExchangeTestContainer**

它是测试环境的封装，负责创建和管理 Exchange Core 实例，以及提交命令、查询订单簿、检查用户状态等。

它不是撮合引擎本身，而是测试代码与 Exchange Core 之间的适配层。

**2. initBasicSymbols()**

初始化基础交易对。这里传入的 `symbolSpec` 决定当前测试最终操作哪个交易对。

**3. initBasicUsers()**

初始化测试用户及其初始资产。

`try-with-resources` 保证测试结束后调用 `close()`，释放 Exchange Core 和相关资源。

## **三、阶段 1：UID_1 挂两个 GTC 限价单**

### **1. 提交 ASK 订单 101**

```
final ApiPlaceOrder order101 = ApiPlaceOrder.builder()
        .uid(UID_1)
        .orderId(101)
        .price(1600)
        .size(7)
        .action(ASK)
        .orderType(GTC)
        .symbol(symbolSpec.symbolId)
        .build();

container.submitCommandSync(order101, cmd -> {
    assertThat(cmd.resultCode, is(CommandResultCode.SUCCESS));
    assertThat(cmd.orderId, is(101L));
    assertThat(cmd.uid, is(UID_1));
    assertThat(cmd.price, is(1600L));
    assertThat(cmd.size, is(7L));
    assertThat(cmd.action, is(ASK));
    assertThat(cmd.orderType, is(GTC));
    assertThat(cmd.symbol, is(symbolSpec.symbolId));
    assertNull(cmd.matcherEvent);
});
```

订单含义：

| 字段        | 值     | 含义           |
| --------- | ----- | ------------ |
| uid       | UID_1 | 用户 1         |
| orderId   | 101   | 订单 ID        |
| price     | 1600  | 卖出价格         |
| size      | 7     | 卖出数量         |
| action    | ASK   | 卖单           |
| orderType | GTC   | 持续有效，直到成交或撤销 |

为什么检查：

```
assertNull(cmd.matcherEvent);
```

因为当前订单簿中还没有价格不低于 1600 的买单，所以不会产生任何成交事件。

订单 101 成功进入订单簿。

### **2. 提交 BID 订单 102**

```
final int reserve102 =
        symbolSpec.type == SymbolType.CURRENCY_EXCHANGE_PAIR ? 1561 : 0;

final ApiPlaceOrder order102 = ApiPlaceOrder.builder()
        .uid(UID_1)
        .orderId(102)
        .price(1550)
        .reservePrice(reserve102)
        .size(4)
        .action(OrderAction.BID)
        .orderType(GTC)
        .symbol(symbolSpec.symbolId)
        .build();
```

这里值得注意的是：

```
reservePrice = 1561
```

仅在现货兑换类型 `CURRENCY_EXCHANGE_PAIR` 下设置。

对于 `EUR_USD`，则是 0。

为什么？

现货买单需要预留报价币种，`reservePrice` 用来确定买单预留资金所采用的价格上限；保证金交易的资金和风险处理方式不同，这里不使用相同的现货预留价格参数。

订单本身：

```
ASK 1600 @ 7
BID 1550 @ 4
```

因为：

\\[ 1550 < 1600 \\]

所以不成交。

### **3. 检查订单簿**

```
final L2MarketDataHelper l2helper = new L2MarketDataHelper()
        .addAsk(1600, 7)
        .addBid(1550, 4);

assertEquals(
    l2helper.build(),
    container.requestCurrentOrderBook(symbolSpec.symbolId)
);
```

这里你前面研究过 `L2MarketDataHelper.addAsk()`，现在就能对应起来了。

期望订单簿：

**阶段 1：初始订单簿**

ASK

BID

# **1600**

数量 7

# **1550**

数量 4

没有成交

这里测试的是：两个订单成功入簿，L2 快照和预期一致。

## **四、阶段 2：UID_2 提交 IOC 买单，触发部分成交**

源码：

```
final int reserve201 =
        symbolSpec.type == SymbolType.CURRENCY_EXCHANGE_PAIR ? 1800 : 0;

final ApiPlaceOrder order201 = ApiPlaceOrder.builder()
        .uid(UID_2)
        .orderId(201)
        .price(1700)
        .reservePrice(reserve201)
        .size(2)
        .action(OrderAction.BID)
        .orderType(OrderType.IOC)
        .symbol(symbolSpec.symbolId)
        .build();
```

订单：

```
BID 1700 @ 2 (IOC)
```

当前订单簿：

```
ASK 1600 @ 7
BID 1550 @ 4
```

因为：

\\[ 1700 \geq 1600 \\]

买卖价格交叉，可以成交。

### **1. 成交数量**

\\[ TradeQty=\min(2,7)=2 \\]

### **2. 成交价格**

卖单 101 是已经在订单簿中的 Maker 订单，因此成交价格为：

\\[ TradePrice=1600 \\]

### **3. 为什么检查 MatcherTradeEvent？**

```
List matcherEvents = cmd.extractEvents();

assertThat(matcherEvents.size(), is(1));
```

表示本次命令产生了一笔成交事件。

随后检查：

```
MatcherTradeEvent evt = matcherEvents.get(0);

assertThat(evt.activeOrderCompleted, is(true));
assertThat(evt.matchedOrderId, is(101L));
assertThat(evt.matchedOrderUid, is(UID_1));
assertThat(evt.matchedOrderCompleted, is(false));
assertThat(evt.eventType, is(MatcherEventType.TRADE));
assertThat(evt.size, is(2L));
assertThat(evt.price, is(1600L));
```

这些字段很重要：

| 字段                    | 值     | 含义             |
| --------------------- | ----- | -------------- |
| activeOrderCompleted  | true  | 新买单 201 已经完全成交 |
| matchedOrderId        | 101   | 对手方卖单 ID       |
| matchedOrderUid       | UID_1 | 对手方用户          |
| matchedOrderCompleted | false | 卖单 101 只成交了一部分 |
| eventType             | TRADE | 成交事件           |
| size                  | 2     | 本次成交数量         |
| price                 | 1600  | 本次成交价格         |

这里一定要区分：

- `activeOrder`：当前提交的新订单，即 Taker。
- `matchedOrder`：订单簿中被匹配的旧订单，即 Maker。

新订单 201 完全成交，但旧订单 101 仍然有剩余数量。

### **4. 更新订单簿**

```
l2helper.setAskVolume(0, 5);
```

因为：

\\[ 7-2=5 \\]

此时订单簿：

**阶段 2：IOC 成交之后**

ASK

BID

# **1600**

数量 5

# **1550**

数量 4

注意：IOC 订单 201 已经完全成交，因此不会残留在订单簿。

## **五、阶段 3：UID_2 再提交 GTC 买单 202**

源码：

```
final int reserve202 =
        symbolSpec.type == SymbolType.CURRENCY_EXCHANGE_PAIR ? 1583 : 0;

final ApiPlaceOrder order202 = ApiPlaceOrder.builder()
        .uid(UID_2)
        .orderId(202)
        .price(1583)
        .reservePrice(reserve202)
        .size(4)
        .action(OrderAction.BID)
        .orderType(GTC)
        .symbol(symbolSpec.symbolId)
        .build();
```

新订单：

```
BID 1583 @ 4
```

当前卖盘：

```
ASK 1600 @ 5
```

因为：

\\[ 1583 < 1600 \\]

因此没有成交，订单 202 进入买盘。

测试检查：

```
assertNull(cmd.matcherEvent);

List matcherEvents = cmd.extractEvents();
assertThat(matcherEvents.size(), is(0));
```

这里实际上做了两层验证：

- 命令没有关联的直接成交事件。
- 提取出来的 MatcherTradeEvent 列表为空。

然后：

```
l2helper.insertBid(0, 1583, 4);
```

将 1583\@4 插入预期买盘。

为什么插入位置是 0？

当前买盘有：

```
1550 @ 4
```

新买单价格 1583 更高，因此它的优先级更高，应排在最前面。

最终订单簿：

**阶段 3：新买单入簿**

ASK

BID

# **1600**

数量 5

**1583**

数量 4 · 最优买价

**1550**

数量 4

没有成交

这一步验证价格优先原则：更高价格的 BID 排在更低价格的 BID 前面。

## **六、阶段 4：UID_1 修改卖单 101 的价格，触发撮合**

这是整个测试最核心的一步。

源码：

```
final ApiMoveOrder moveOrder = ApiMoveOrder.builder()
        .symbol(symbolSpec.symbolId)
        .uid(UID_1)
        .orderId(101)
        .newPrice(1580)
        .build();

container.submitCommandSync(moveOrder, cmd -> {
    assertThat(cmd.resultCode, is(CommandResultCode.SUCCESS));

    List matcherEvents = cmd.extractEvents();
    assertThat(matcherEvents.size(), is(1));

    // ...
});
```

修改前：

```
UID_1:
ASK 1600 @ 5

UID_2:
BID 1583 @ 4
BID 1550 @ 4
```

修改后：

```
ASK 1580 @ 5
BID 1583 @ 4
```

因为：

\\[ 1580 \leq 1583 \\]

买卖价格交叉，立即触发撮合。

### **1. 成交数量**

\\[ TradeQty=\min(5,4)=4 \\]

### **2. 成交价格**

订单 202 是原本挂在订单簿中的买单，因此它是 Maker。

成交价格为：

\\[ TradePrice=1583 \\]

不是修改后的 1580。

### **3. 为什么订单 101 不是完全成交？**

因为卖单剩余 5，买单只有 4：

\\[ 5-4=1 \\]

所以：

- 买单 202：完全成交。
- 卖单 101：部分成交，剩余 1。

### **4. 检查成交事件**

源码：

```
final MatcherTradeEvent evt = matcherEvents.get(0);

assertThat(evt.activeOrderCompleted, is(false));
assertThat(evt.matchedOrderId, is(202L));
assertThat(evt.matchedOrderUid, is(UID_2));
assertThat(evt.matchedOrderCompleted, is(true));
assertThat(evt.eventType, is(MatcherEventType.TRADE));
assertThat(evt.size, is(4L));
assertThat(evt.price, is(1583L));
```

这里的角色和上一步 IOC 买单刚好相反：

| 字段                    | 含义              | 本次结果  |
| --------------------- | --------------- | ----- |
| activeOrder           | 当前修改价格的卖单 101   | ASK   |
| matchedOrder          | 原来挂在订单簿中的买单 202 | BID   |
| activeOrderCompleted  | 卖单是否完全成交        | false |
| matchedOrderCompleted | 买单是否完全成交        | true  |
| size                  | 成交数量            | 4     |
| price                 | Maker 成交价格      | 1583  |

特别注意：`ApiMoveOrder` 虽然不是一个新的下单命令，但修改价格后可能立即触发撮合，并产生 `MatcherTradeEvent`。

### **5. 检查最终订单簿**

源码：

```
l2helper.setAskPriceVolume(0, 1580, 1)
        .removeBid(0);

assertEquals(
    l2helper.build(),
    container.requestCurrentOrderBook(symbolSpec.symbolId)
);
```

含义：

- ASK 原价格从 1600 改成 1580。
- ASK 数量从 5 变成 1。
- BID 1583 已经完全成交，因此删除最优买盘。
- BID 1550\@4 保留。

最终：

**阶段 4：改单撮合完成**

ASK

BID

# **1580**

数量 1

# **1550**

数量 4

买单 202 已完全成交，卖单 101 还剩 1。

## **七、最终检查：为什么要验证全局余额为零？**

源码最后：

```
assertTrue(container.totalBalanceReport().isGlobalBalancesAllZero());
```

这不是说所有用户余额都必须为零，而是说：

**交易所内部所有用户账户余额、订单冻结资金、手续费账户等资产汇总后，各币种的全局净余额应符合初始资产守恒关系。**

可以理解为：

\\[ \sum UserBalances + ExchangeBalances = InitialDeposits \\]

具体实现会考虑 Exchange Core 的账户和余额分类。

这一步很重要，因为前面的测试即使撮合价格、数量都正确，也可能存在资金处理错误，例如：

- 买方扣款了，但卖方没有收到。
- 成交后冻结资金没有释放。
- 撤单后资金没有返还。
- 订单部分成交时重复扣款。
- 账户间结算产生资产差额。

全局余额检查是对这些问题的一种整体校验。

## **八、把整个测试的订单和成交串起来**

这是最值得记住的一张表：
```
| 阶段 | 命令                        | 结果         | 订单簿变化             |
| -- | ------------------------- | ---------- | ----------------- |
| 1  | UID_1 ASK 101：1600\@7     | 成功，无成交     | 卖盘 1600\@7        |
| 1  | UID_1 BID 102：1550\@4     | 成功，无成交     | 买盘 1550\@4        |
| 2  | UID_2 BID 201：1700\@2 IOC | 成交 2\@1600 | 卖盘剩余 5            |
| 3  | UID_2 BID 202：1583\@4     | 成功，无成交     | 买盘增加 1583\@4      |
| 4  | UID_1 将 ASK 101 改为 1580   | 成交 4\@1583 | 卖盘剩余 1，买盘 1583 消失 |
```

整个过程中产生两笔成交：

**Trade 1：IOC 买单吃卖单**

Taker：UID_2

Maker：UID_1

# **2 @ 1600**

**Trade 2：修改卖单价格后撮合**

Taker：UID_1

Maker：UID_2

# **4 @ 1583**

**最终结果**

| 订单          | 原始数量 | 成交数量 | 剩余数量 |
| ----------- | ---- | ---- | ---- |
| 101 ASK     | 7    | 6    | 1    |
| 102 BID     | 4    | 0    | 4    |
| 201 BID IOC | 2    | 2    | 0    |
| 202 BID     | 4    | 4    | 0    |

这里订单 102 始终没有成交，仍然是 1550\@4 的挂单。

## **九、从架构角度理解这个测试**

这个测试实际上覆盖了 Exchange Core 的几个关键模块：

```
              ITExchangeCoreIntegration
                         |
                         v
                 ExchangeTestContainer
                         |
                         v
                    ExchangeApi
                         |
                         v
                  Disruptor Pipeline
                         |
              +----------+----------+
              |                     |
              v                     v
          RiskEngine          MatchingEngine
              |                     |
              |                OrderBook
              |                     |
              +----------+----------+
                         |
                         v
                  MatcherTradeEvent
                         |
                         v
                    RiskEngine
                         |
                         v
                  User Profile / Balance
```

这张图是逻辑职责示意，不代表所有内部事件都通过完全相同的调用路径返回。

重点理解下面三个方面：

**1.&#x20;**`submitCommandSync()`

它把命令提交给 Exchange Core，并等待命令处理完成后执行回调断言。

因此测试能够检查命令结果，而不是只检查 API 是否成功提交。

**2.&#x20;**`MatcherTradeEvent`

它是撮合引擎产生的成交事件，记录：

- 成交双方订单 ID、UID。
- 成交价格、数量。
- 主动订单和被动订单是否完成。
- 事件类型。

这也是 RiskEngine 后续处理成交结算的重要输入。

**3.&#x20;**`requestCurrentOrderBook()`

它获取实际订单簿快照，与测试手工构造的 `L2MarketDataHelper` 结果比较。

这验证的是撮合完成后的真实订单簿状态，而不是仅验证命令返回成功。

## **十、建议重点追踪的源码**

| 优先级 | 源码                                          | 需要理解的问题               |
| --- | ------------------------------------------- | --------------------- |
| 1   | `ExchangeTestContainer.submitCommandSync()` | 如何提交命令并等待完成？          |
| 2   | `ExchangeApi`                               | API 命令如何进入 Disruptor？ |
| 3   | `RiskEngine`                                | 下单前资金检查和成交后结算如何衔接？    |
| 4   | `MatchingEngineRouter`                      | 命令如何路由到对应交易对？         |
| 5   | `OrderBookDirectImpl.newOrder()`            | 新订单如何进入撮合？            |
| 6   | `OrderBookDirectImpl.moveOrder()`           | 改价为什么能触发重新撮合？         |
| 7   | `MatcherTradeEvent`                         | 成交事件如何表达双方订单状态？       |

源码：[ITExchangeCoreIntegration.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegration.java?utm_source=chatgpt.com)、[ExchangeTestContainer.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



**我的建议：下一步重点分析&#x20;**`container.submitCommandSync()`**&#x20;的实现。** 这是理解整个 Exchange Core 架构的入口：从 Java API 命令进入 Disruptor，经过 RiskEngine 和 MatchingEngine，再返回处理结果。理解它之后，你就能把这个集成测试和之前研究的 `OrderStepdefs`、`risk.feature` 串起来。