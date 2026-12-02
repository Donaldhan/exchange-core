这个 `ITCoreExample` 是 Exchange Core 中非常典型的现货撮合案例。它展示了一个完整的资金流转过程：

- 用户 301：挂买单（Maker），提供 LTC，购买 BTC。
- 用户 302：挂卖单（Taker），提供 BTC，卖出 LTC。
- 撮合引擎按照价格优先、时间优先撮合。
- 买卖双方按照实际成交价交换资产。
- 手续费由成交双方分别承担，按照各自的 Maker/Taker 费率计算。
- 剩余未成交订单撤单后，释放冻结资金。

我们先把核心结论说清楚：**这笔交易实际成交了 10 LOT，成交价格是 1.54 LTC/BTC 对应的价格档位，而不是卖方挂单价格 1.525 LTC。**

下面逐步拆解。

# **一、先理解交易对的精度和单位**

代码中定义：

```
final int currencyCodeXbt = 11;
final int currencyCodeLtc = 15;
```

交易对：

```
symbolId(241)
.type(SymbolType.CURRENCY_EXCHANGE_PAIR)
.baseCurrency(currencyCodeXbt)
.quoteCurrency(currencyCodeLtc)
.baseScaleK(1_000_000L)
.quoteScaleK(10_000L)
.takerFee(1900L)
.makerFee(700L)
```

交易对是 XBT/LTC：

| 字段             | 含义                        |
| -------------- | ------------------------- |
| Base Currency  | XBT（BTC）                  |
| Quote Currency | LTC                       |
| Base Scale     | 1 LOT = 0.01 BTC          |
| Quote Scale    | 1 Price Step = 0.0001 LTC |
| Maker Fee      | 700 Litoshi / LOT         |
| Taker Fee      | 1900 Litoshi / LOT        |

这里需要注意：代码使用的是最小货币单位，而不是 BTC、LTC 的整数单位。

## **1. BTC 精度**

1 BTC = 100,000,000 Satoshi。

```
baseScaleK = 1_000_000
```

因此：

\\[ 1 LOT = \frac{1,000,000}{100,000,000} = 0.01 BTC \\]

## **2. LTC 精度**

1 LTC = 100,000,000 Litoshi。

```
quoteScaleK = 10_000
```

因此：

\\[ 1 PriceStep = \frac{10,000}{100,000,000} = 0.0001 LTC \\]

价格计算：

\\[ 成交金额 = 成交LOT数量 \times 成交价格 \times 10,000 \\]

例如价格为 15,400：

\\[ 15,400 \times 10,000 =154,000,000 \text{ Litoshi} \\]

即 1.54 LTC。

所以：

\\[ 1 LOT = 0.01 BTC = 1.54 LTC \\]

# **二、两个用户初始资金**

## **用户 301 入金**

```
uid(301L)
.currency(currencyCodeLtc)
.amount(2_000_000_000L)
```

换算：

\\[ 2,000,000,000 / 100,000,000 = 20 LTC \\]

## **用户 302 入金**

```
uid(302L)
.currency(currencyCodeXbt)
.amount(10_000_000L)
```

换算：

\\[ 10,000,000 / 100,000,000 = 0.1 BTC \\]

初始账户：

| 用户       | BTC | LTC |
| -------- | --- | --- |
| 301      | 0   | 20  |
| 302      | 0.1 | 0   |
| 交易所手续费账户 | 0   | 0   |

此时双方还没有发生交易。

# **三、用户 301 挂买单：资金冻结**

核心代码：

```
ApiPlaceOrder.builder()
    .uid(301L)
    .orderId(5001L)
    .price(15_400L)
    .reservePrice(15_600L)
    .size(12L)
    .action(OrderAction.BID)
    .orderType(OrderType.GTC)
    .symbol(symbolXbtLtc)
```

含义：

- 买入 12 LOT。
- 每 LOT = 0.01 BTC。
- 买入总量 = 0.12 BTC。
- 限价 = 1.54 LTC。
- GTC：订单持续挂在订单簿，直到成交或者撤单。
- reservePrice = 1.56 LTC：为价格移动预留更高的买入资金。

这里最重要的是理解 `reservePrice`。

对于买单，撮合系统需要冻结 Quote Currency，即 LTC。

为什么使用 1.56，而不是 1.54？

因为用户允许后续将买单价格提高至 1.56 LTC，而不需要重新冻结资金。

初始冻结资金：

\\[ 12 \times 1.56 = 18.72 LTC \\]

因此：

| 用户 301 | 可用 LTC | 冻结 LTC |
| ------ | ------ | ------ |
| 初始     | 20     | 0      |
| 挂买单后   | 1.28   | 18.72  |

注意：这里冻结资金是按照 `reservePrice` 计算，而不是当前挂单价。

订单簿中存在的是：

```
BUY 12 LOT @ 1.54 LTC
```

而冻结资金按照最高允许价格 1.56 LTC 计算。

# **四、用户 302 挂卖单：触发撮合**

核心代码：

```
ApiPlaceOrder.builder()
    .uid(302L)
    .orderId(5002L)
    .price(15_250L)
    .size(10L)
    .action(OrderAction.ASK)
    .orderType(OrderType.IOC)
    .symbol(symbolXbtLtc)
```

含义：

- 卖出 10 LOT。
- 总卖出量 = 0.1 BTC。
- 最低卖出价格 = 1.525 LTC/BTC。
- IOC：立即成交，未成交部分立即取消。

此时订单簿：

**撮合前订单簿**

**买单 BID（用户301）**

Maker

**12 LOT**

# **1.5400**

**卖单 ASK（用户302）**

Taker

**10 LOT**

# **1.5250**

价格单位：LTC / BTC。实际撮合价格以先进入订单簿的 Maker 订单价格为准。

## **1. 为什么可以成交？**

买单价格：

\\[ 15400 \geq 15250 \\]

买方愿意最高出价 1.54 LTC，卖方最低接受价格为 1.525 LTC。

因此满足撮合条件：

\\[ BidPrice \geq AskPrice \\]

## **2. 实际成交价格是多少？**

这里是交易所撮合机制的一个重点：

**成交价格采用 Maker 订单价格，而不是 Taker 订单价格。**

因此：

\\[ TradePrice = 15400 \\]

即：

\\[ 1 LOT = 1.54 LTC \\]

成交数量：

\\[ TradeSize = \min(12,10)=10 LOT \\]

最终成交：

\\[ 10 \times 0.01 = 0.1 BTC \\]

成交金额：

\\[ 10 \times 1.54 = 15.4 LTC \\]

## **3. 撮合后的订单状态**

| 用户     | 原始订单   | 已成交    | 剩余    |
| ------ | ------ | ------ | ----- |
| 301 买单 | 12 LOT | 10 LOT | 2 LOT |
| 302 卖单 | 10 LOT | 10 LOT | 0 LOT |

用户 302 的 IOC 订单全部成交。

用户 301 的 GTC 订单还有 2 LOT，继续留在订单簿。

# **五、最重要的部分：两个用户的资金如何结算？**

我们先看交易本身，不考虑手续费。

这笔交易本质上是：

- 用户 301 支付 15.4 LTC。
- 用户 301 获得 0.1 BTC。
- 用户 302 支付 0.1 BTC。
- 用户 302 获得 15.4 LTC。

**撮合成交资金流**

**用户 301**

# **+0.1 BTC**

# **-15.4 LTC**

买入方 / Maker

**用户 302**

# **-0.1 BTC**

# **+15.4 LTC**

卖出方 / Taker

BTC

302 → 301：0.1 BTC

LTC

301 → 302：15.4 LTC

这里需要特别理解交易所内部的账户变化：

撮合引擎并不是简单地把资产从一个用户账户直接转账给另一个用户账户。

它根据成交结果生成交易事件，由账户结算逻辑完成：

1. 买方扣除冻结的 Quote Currency。
2. 买方增加 Base Currency。
3. 卖方扣除冻结的 Base Currency。
4. 卖方增加 Quote Currency。
5. 分别扣除交易手续费。
6. 将手续费计入交易所手续费账户。

在这个例子中，手续费采用 LTC 结算。

# **六、手续费是如何产生的？**

这是整个例子最值得理解的地方。

交易对定义：

```
.takerFee(1900L)
.makerFee(700L)
```

也就是说：

| 角色    | 手续费  | 单位            |
| ----- | ---- | ------------- |
| Maker | 700  | Litoshi / LOT |
| Taker | 1900 | Litoshi / LOT |

注意：手续费不是按照成交金额的百分比计算，而是按照成交 LOT 数量计算。

## **1. 用户 301：Maker 手续费**

用户 301 最先挂买单，因此是 Maker。

成交数量是 10 LOT。

手续费：

\\[ Fee\_{301}=10\times700 \\]

\\[ =7000 \text{ Litoshi} \\]

换算成 LTC：

\\[ 7000/100000000=0.00007 LTC \\]

## **2. 用户 302：Taker 手续费**

用户 302 后挂卖单，立即与订单簿中的买单成交，因此是 Taker。

手续费：

\\[ Fee\_{302}=10\times1900 \\]

\\[ =19000 \text{ Litoshi} \\]

换算成 LTC：

\\[ 19000/100000000=0.00019 LTC \\]

## **3. 交易所总手续费**

\\[ Fee\_{total}=Fee\_{301}+Fee\_{302} \\]

\\[ =0.00007+0.00019 \\]

总手续费 0.00026 LTC

| 用户  | 角色    | 手续费         |
| --- | ----- | ----------- |
| 301 | Maker | 0.00007 LTC |
| 302 | Taker | 0.00019 LTC |
| 交易所 | 手续费收入 | 0.00026 LTC |

这里可以看出：同一笔成交，Maker 和 Taker 使用不同的手续费率。

另外，手续费不是在挂单时产生，而是在订单实际成交时产生。

如果订单只成交 3 LOT，那么手续费就只按照 3 LOT 计算，剩余订单撤销不会产生手续费。

# **七、用户 301 修改价格、撤单，资金如何变化？**

现在用户 301 还有 2 LOT 没有成交。

## **1. 修改订单价格**

```
ApiMoveOrder.builder()
    .uid(301L)
    .orderId(5001L)
    .newPrice(15_300L)
    .symbol(symbolXbtLtc)
```

原来的价格：

\\[ 1.54 LTC \\]

修改后的价格：

\\[ 1.53 LTC \\]

注意：这次修改只影响剩余的 2 LOT，不影响已经成交的 10 LOT。

剩余订单金额：

\\[ 2\times1.53=3.06 LTC \\]

如果按照当前订单价格进行资金占用，剩余订单需要冻结 3.06 LTC。

## **2. 撤销剩余订单**

```
ApiCancelOrder.builder()
    .uid(301L)
    .orderId(5001L)
    .symbol(symbolXbtLtc)
```

撤单之后：

- 2 LOT 不再挂在订单簿。
- 剩余冻结 LTC 全部释放。
- 不会产生新的手续费。
- 已经成交的 10 LOT 不会回滚。

这里有个细节：代码最初设置了 `reservePrice=15_600`，因此初始冻结资金比实际订单价格所需的资金更多。

在部分成交、改单和撤单过程中，Exchange Core 会根据订单剩余数量和保留价格管理预留资金。具体中间时刻的可用余额，不能简单地一直按照 1.54 计算。

不过，撤单完成后，未成交订单的冻结资金全部释放，最终余额可以直接计算。

# **八、最终两个用户的资金余额**

我们把整个过程合并计算。

## **用户 301：买入方**

初始资金：

- 20 LTC
- 0 BTC

成交：

- 获得 0.1 BTC
- 支付 15.4 LTC
- 支付 Maker 手续费 0.00007 LTC

撤单：

- 剩余 2 LOT 全部取消。
- 剩余冻结资金全部释放。

最终：

\\[ LTC\_{301}=20-15.4-0.00007 \\]

\\[ =\boxed{4.59993 LTC} \\]

\\[ BTC\_{301}=0.1 BTC \\]

之后代码执行：

```
ApiAdjustUserBalance.builder()
    .uid(301L)
    .currency(currencyCodeXbt)
    .amount(-10_000_000L)
    .transactionId(3L)
    .build();
```

即用户 301 提现 0.1 BTC。

所以最终：

| 资产  | 最终余额    |
| --- | ------- |
| BTC | 0       |
| LTC | 4.59993 |

## **用户 302：卖出方**

初始资金：

- 0.1 BTC
- 0 LTC

成交：

- 支付 0.1 BTC
- 获得 15.4 LTC
- 支付 Taker 手续费 0.00019 LTC

最终：

\\[ BTC\_{302}=0.1-0.1=0 \\]

\\[ LTC\_{302}=15.4-0.00019 \\]

\\[ =\boxed{15.39981 LTC} \\]

| 资产  | 最终余额     |
| --- | -------- |
| BTC | 0        |
| LTC | 15.39981 |

## **最终资金汇总**

**交易结束后的账户余额**

| 账户     | BTC   | LTC          |
| ------ | ----- | ------------ |
| 用户 301 | 0     | 4.59993      |
| 用户 302 | 0     | 15.39981     |
| 手续费账户  | 0     | 0.00026      |
| **总计** | **0** | **20.00000** |

**LTC 资产守恒**

校验通过

\\[ 4.59993+15.39981+0.00026=20 \\]

这里的 BTC 也满足资产守恒：

\\[ 0+0=0.1-0.1 \\]

这就是交易所资产结算中非常重要的一个原则：

**用户之间的交易不会凭空创造资产，交易手续费只是将用户支付的资产划转到交易所手续费账户。**

# **九、最后的 TotalCurrencyBalanceReportQuery 在查询什么？**

代码：

```
Future<TotalCurrencyBalanceReportResult> totalsReport =
    api.processReport(new TotalCurrencyBalanceReportQuery(), 0);

System.out.println(
    "LTC fees collected: " +
    totalsReport.get().getFees().get(currencyCodeLtc)
);
```

这里查询的是交易所指定币种累计收取的手续费。

对于本例：

```
currencyCodeLtc = 15
```

预期：

```
LTC fees collected: 26000
```

注意返回值是最小单位 Litoshi，而不是 LTC。

因此：

```
26000 Litoshi = 0.00026 LTC
```

它对应的正是：

```
Maker Fee:  7000 Litoshi
Taker Fee: 19000 Litoshi
Total Fee: 26000 Litoshi
```

而 `SingleUserReportQuery` 查询的是某个用户的账户资产情况，包括可用余额和冻结余额等。

这两个 Report 的定位不同：

| Report                          | 用途               |
| ------------------------------- | ---------------- |
| SingleUserReportQuery           | 查询单个用户账户资产       |
| TotalCurrencyBalanceReportQuery | 查询全交易所币种资产及手续费统计 |

# **十、从交易所架构角度理解这段代码**

结合你正在研究的 Exchange Core 和 CEX 架构，我建议把这个例子理解为四个阶段。

## **Exchange Core 交易资金流转**

1. **用户入金 / 账户初始化**

   `ApiAddUser`、`ApiAdjustUserBalance`

   创建用户账户，增加 LTC、BTC 可用余额。
2. **订单提交 / 资金冻结**

   `ApiPlaceOrder`

   买单冻结 Quote Currency（LTC），卖单冻结 Base Currency（BTC）。

   订单进入撮合引擎。
3. **撮合成交 / 资产结算**

   `TradeEvent`

   确定成交数量、成交价格、Maker/Taker 身份，计算手续费，更新双方账户余额。
4. **撤单 / 资金解冻 / 报表**

   `ApiMoveOrder`、`ApiCancelOrder`、`SingleUserReportQuery`

   修改剩余订单价格、释放冻结资产、查询账户和手续费。

这里有几个值得深入理解的架构问题：

| 问题                | Exchange Core 中的对应机制            |
| ----------------- | ------------------------------- |
| 如何避免超额下单？         | 下单前冻结资金                         |
| 如何保证买卖双方资金一致？     | 撮合结果驱动双方资产结算                    |
| Maker/Taker 如何区分？ | 订单在撮合前是否已存在于订单簿                 |
| 手续费如何计算？          | 成交数量 × 对应费率                     |
| 撤单如何处理资金？         | 释放剩余订单冻结金额                      |
| 如何验证资产守恒？         | TotalCurrencyBalanceReportQuery |

## **十一、建议你进一步重点研究的三个源码位置**

这段测试代码只是调用入口，真正值得研究的是内部实现：

1. **MatchingEngineRouter / OrderBook**：研究 BID、ASK 的价格交叉判断，为什么采用 Maker 价格成交，以及 TradeEvent 如何生成。
2. **RiskEngine**：研究下单时资金冻结、成交时资金扣减、撤单时资金释放，以及 Maker/Taker 手续费计算。
3. **UserProfile / UserCurrencyAccount**：研究账户余额模型，特别是 `available`、`reserved`、`fees` 等状态如何维护。

源码仓库：[Exchange Core GitHub](https://github.com/exchange-core/exchange-core?utm_source=chatgpt.com)。

**我的建议：下一步重点追踪&#x20;**`RiskEngine`**&#x20;中的&#x20;**`placeOrder → matching → handleTrade → cancelOrder`**&#x20;整条调用链。** 这样你就不只是理解测试案例，而是能够真正理解一个交易所的订单与资金一致性设计。