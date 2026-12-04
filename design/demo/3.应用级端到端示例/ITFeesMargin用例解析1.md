这个用例和前面 `ITFeesExchange` 的区别很重要：**它测试的是保证金交易模式（Margin），不是现货币币交易模式（Exchange）。**

测试名称：

`shouldProcessFees_AskGtcMakerPartial_BidIocTaker`

可以拆成：

- `AskGtcMaker`：先挂出的卖单，作为 Maker。
- `Partial`：Maker 卖单部分成交，剩余部分继续挂单。
- `BidIocTaker`：后提交的买单是 Taker，使用 IOC，成交后不保留剩余委托。

源码中使用 `SYMBOLSPECFEE_USD_JPY`，交易方向是卖出 USD/JPY 合约，手续费以 JPY 计价。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **1. 第一步：UID_1 提交 ASK GTC Maker**

关键代码：

```
final long jpyAmount1 = 240_000L;
container.createUserWithMoney(UID_1, CURRENECY_JPY, jpyAmount1);

final ApiPlaceOrder order101 = ApiPlaceOrder.builder()
        .uid(UID_1)
        .orderId(TestConstants.orderIdOf(101L))
        .price(10770L)
        .reservePrice(0L)
        .size(40L)
        .action(OrderAction.ASK)
        .orderType(GTC)
        .symbol(symbolId)
        .build();
```

订单参数：

| 字段           | 值      | 含义                  |
| ------------ | ------ | ------------------- |
| UID          | UID_1  | 卖方                  |
| orderId      | 101    | 订单 ID               |
| action       | ASK    | 卖出                  |
| orderType    | GTC    | 持续有效                |
| price        | 10,770 | 卖出价格                |
| reservePrice | 0      | 保证金模式不使用现货买单的预留价格逻辑 |
| size         | 40     | 订单数量                |

这里的关键是 `reservePrice=0`。

与 `ITFeesExchange` 中的现货买单不同，保证金交易的 ASK 并不是先冻结 40 个 Base Currency。它需要通过保证金风控计算持仓和风险敞口。

提交成功后，测试检查：

```
assertThat(profile.getAccounts().get(CURRENECY_XBT), is(0L));

assertThat(
    profile.fetchIndexedOrders().get(TestConstants.orderIdOf(101L)).price,
    is(order101.price));
```

这说明订单已经进入活动订单索引，但尚未产生实际持仓。

这个用例非常值得研究，因为它展示了 **Margin 模式下，部分成交不仅影响手续费，还会同时改变用户的持仓方向、持仓数量和未成交委托数量**。

测试方法：

`ITFeesMargin#shouldProcessFees_AskGtcMakerPartial_BidIocTaker`

我查了当前 master 的源码。它使用的是 `SYMBOLSPECFEE_USD_JPY`，属于 `FUTURES_CONTRACT`，不是现货交易对。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **1. 先理解合约参数**

源码中的合约定义：

```
SYMBOLSPECFEE_USD_JPY = CoreSymbolSpecification.builder()
    .type(SymbolType.FUTURES_CONTRACT)
    .baseCurrency(CURRENECY_USD)
    .quoteCurrency(CURRENECY_JPY)
    .baseScaleK(100_000)
    .quoteScaleK(10)
    .marginBuy(5_000)
    .marginSell(6_000)
    .takerFee(3)
    .makerFee(2)
    .build();
```

参数含义：

| 参数             | 数值      | 含义                 |
| -------------- | ------- | ------------------ |
| Base Currency  | USD     | 合约标的基础币种           |
| Quote Currency | JPY     | 计价币种               |
| `baseScaleK`   | 100,000 | 每 LOT 对应 1,000 USD |
| `quoteScaleK`  | 10      | 每价格单位对应 10 JPY     |
| `marginBuy`    | 5,000   | 买入方向保证金参数          |
| `marginSell`   | 6,000   | 卖出方向保证金参数          |
| `makerFee`     | 2       | 每 LOT 收取 2 JPY     |
| `takerFee`     | 3       | 每 LOT 收取 3 JPY     |

这里的 `baseScaleK` 使用内部精度表示，测试注释称每 LOT 是 1K USD 的 micro lot。手续费则是每 LOT 固定收取 JPY，不是百分比费率。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **2. 第一步：UID_1 提交 ASK GTC Maker**

源码：

```
final long jpyAmount1 = 240_000L;
container.createUserWithMoney(UID_1, CURRENECY_JPY, jpyAmount1);

final ApiPlaceOrder order101 = ApiPlaceOrder.builder()
        .uid(UID_1)
        .orderId(TestConstants.orderIdOf(101L))
        .price(10770L)
        .reservePrice(0L)
        .size(40L)
        .action(OrderAction.ASK)
        .orderType(GTC)
        .symbol(symbolId)
        .build();
```

UID_1 初始资金：

\\[ 240,000\ JPY \\]

订单参数：

| 字段           | 值      |
| ------------ | ------ |
| orderId      | 101    |
| action       | ASK    |
| orderType    | GTC    |
| price        | 10,770 |
| size         | 40 LOT |
| reservePrice | 0      |

这是一笔卖出 40 LOT 的 GTC 限价订单。

因为它先进入订单簿，所以后续有买单主动与它成交时，它是 Maker。

### **为什么 reservePrice 是 0？**

这里是保证金合约，不是现货 BID 订单。

现货 BID 需要预留 Quote Currency 的买入资金，因此有 `reservePrice` 参与计算；而这个 Margin 合约订单走的是保证金风控和持仓管理逻辑，不能直接套用之前现货订单的资金冻结公式。

提交后，测试检查：

```
assertThat(profile.getAccounts().get(CURRENECY_XBT), is(0L));

assertThat(
    profile.fetchIndexedOrders().get(TestConstants.orderIdOf(101L)).price,
    is(order101.price));
```

这里的 XBT 余额为 0，只是测试对该账户中 XBT 资产的检查；本例真正使用的计价资产是 JPY，合约标的是 USD。

此时尚未成交：

- 持仓尚未建立；
- GTC 卖单已经进入活动订单索引；
- 尚无手续费产生。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1

## **3. 第二步：UID_2 提交 BID IOC Taker**

源码：

```
final long jpyAmount2 = 150_000L;
container.createUserWithMoney(UID_2, CURRENECY_JPY, jpyAmount2);

final ApiPlaceOrder order102 = ApiPlaceOrder.builder()
        .uid(UID_2)
        .orderId(TestConstants.orderIdOf(102))
        .price(10770L)
        .reservePrice(10770L)
        .size(30L)
        .action(OrderAction.BID)
        .orderType(OrderType.IOC)
        .symbol(symbolId)
        .build();
```

UID_2 初始资金：

\\[ 150,000\ JPY \\]

订单参数：

| 字段        | 值      |
| --------- | ------ |
| orderId   | 102    |
| action    | BID    |
| orderType | IOC    |
| price     | 10,770 |
| size      | 30 LOT |

此时订单簿中已经存在：

\- ASK：10,770，数量 40 LOT。

新提交的 BID：

\- BID：10,770，数量 30 LOT。

撮合条件：

\\[ BID\ price \ge ASK\ price \\]

本例两者价格相等，因此可以成交。

成交数量：

\\[ MatchedSize=\min(40,30)=30 \\]

成交后：

| 订单            | 原始数量 | 成交数量 | 剩余数量   |
| ------------- | ---- | ---- | ------ |
| UID_1 ASK GTC | 40   | 30   | **10** |
| UID_2 BID IOC | 30   | 30   | **0**  |

这里与之前的 `ITFeesExchange` 类似，但要注意：当前是 ASK Maker、BID Taker，方向与之前的例子相反。

## **4. 第三步：理解 Maker 的持仓变化**

源码断言：

```
container.validateUserState(UID_1, profile -> {
    assertThat(profile.getAccounts().get(CURRENECY_JPY),
            is(240_000L - makerFee * 30));

    assertThat(profile.getAccounts().get(CURRENECY_USD), is(0L));

    assertThat(profile.getPositions().get(symbolId).direction,
            is(PositionDirection.SHORT));

    assertThat(profile.getPositions().get(symbolId).openVolume, is(30L));

    assertThat(profile.getPositions().get(symbolId).pendingBuySize, is(0L));

    assertThat(profile.getPositions().get(symbolId).pendingSellSize, is(10L));

    assertFalse(profile.fetchIndexedOrders().isEmpty());
});
```

这段是整个用例最重要的部分。

### **4.1 为什么 UID_1 是 SHORT？**

UID_1 原来挂的是 ASK，也就是卖出方向。

成交 30 LOT 后，UID_1 建立了一个 SHORT 持仓：

\\[ PositionDirection=SHORT \\]

\\[ openVolume=30 \\]

这里的 `openVolume` 表示当前持仓数量，而不是原始订单数量。

### **4.2 为什么 pendingSellSize 是 10？**

原始 ASK 数量为 40 LOT，成交 30 LOT：

\\[ 40-30=10 \\]

剩余 10 LOT 仍然是 GTC 卖单，继续挂在订单簿中。

所以：

```
pendingSellSize = 10
```

它表示尚未成交、仍处于挂单状态的卖出数量。

而：

```
pendingBuySize = 0
```

表示没有待成交的买入委托。

### **4.3 为什么活动订单不为空？**

```
assertFalse(profile.fetchIndexedOrders().isEmpty());
```

因为 UID_1 的 ASK GTC 还剩 10 LOT。

它并没有完全成交，因此订单仍然存在。

**UID_1：Maker 最终状态**

持仓方向

**SHORT**

已开仓数量

# **30 LOT**

待卖出数量

# **10 LOT**

待买入数量

**0 LOT**

仍有活动 GTC 订单

### **4.4 Maker 手续费**

Maker Fee 为每 LOT 2 JPY。

实际成交 30 LOT：

\\[ MakerFee=2\times30=\boxed{60\ JPY} \\]

因此：

\\[ UID_1\ JPY余额=240,000-60 =\boxed{239,940} \\]

注意，剩余 10 LOT 没有产生手续费，因为它们尚未成交。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1

## **5. 第四步：理解 Taker 的持仓变化**

源码：

```
container.validateUserState(UID_2, profile -> {
    assertThat(profile.getAccounts().get(CURRENECY_JPY),
            is(150_000L - takerFee * 30));

    assertThat(profile.getAccounts().get(CURRENECY_USD), is(0L));

    assertThat(profile.getPositions().get(symbolId).direction,
            is(PositionDirection.LONG));

    assertThat(profile.getPositions().get(symbolId).openVolume, is(30L));

    assertThat(profile.getPositions().get(symbolId).pendingBuySize, is(0L));

    assertThat(profile.getPositions().get(symbolId).pendingSellSize, is(0L));

    assertTrue(profile.fetchIndexedOrders().isEmpty());
});
```

UID_2 提交的是 BID IOC，因此成交后建立 LONG 持仓。

\\[ PositionDirection=LONG \\]

\\[ openVolume=30 \\]

因为 IOC 订单的 30 LOT 已经全部成交：

\\[ pendingBuySize=0 \\]

同时没有待卖出订单：

\\[ pendingSellSize=0 \\]

所以：

```
assertTrue(profile.fetchIndexedOrders().isEmpty());
```

这是合理的：Taker 的 IOC 订单已经完全成交，没有剩余委托。

### **Taker 手续费**

Taker Fee 为每 LOT 3 JPY：

\\[ TakerFee=3\times30=\boxed{90\ JPY} \\]

最终 JPY 余额：

\\[ 150,000-90=\boxed{149,910} \\]

**UID_2：Taker 最终状态**

持仓方向

**LONG**

已开仓数量

# **30 LOT**

待买入数量

**0 LOT**

待卖出数量

**0 LOT**

没有活动订单

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1

## **6. 第五步：验证手续费和 Open Interest**

源码：

```
final TotalCurrencyBalanceReportResult totalBal2 =
        container.totalBalanceReport();

final long jpyFees = (makerFee + takerFee) * 30;

assertThat(totalBal2.getFees().get(CURRENECY_USD), is(0L));
assertThat(totalBal2.getFees().get(CURRENECY_JPY), is(jpyFees));

assertThat(totalBal2.getClientsBalancesSum().get(CURRENECY_USD), is(0L));

assertThat(totalBal2.getClientsBalancesSum().get(CURRENECY_JPY),
        is(jpyAmount1 + jpyAmount2 - jpyFees));

assertThat(totalBal2.getOpenInterestLong().get(symbolId), is(30L));
```

### **6.1 手续费合计**

\\[ TotalFee=(MakerFee+TakerFee)\times30 \\]

\\[ =(2+3)\times30 =\boxed{150\ JPY} \\]

| 用户    | 角色        | 手续费     | 最终 JPY 余额   |
| ----- | --------- | ------- | ----------- |
| UID_1 | ASK Maker | 60      | 239,940     |
| UID_2 | BID Taker | 90      | 149,910     |
| 合计    |           | **150** | **389,850** |

全局余额：

\\[ 240,000+150,000-150=389,850 \\]

与测试断言一致。

### **6.2 为什么 Open Interest Long = 30？**

```
assertThat(totalBal2.getOpenInterestLong().get(symbolId), is(30L));
```

这说明当前合约有 30 LOT 的未平仓多头规模。

对应：

- UID_2：LONG 30 LOT。
- UID_1：SHORT 30 LOT。

一笔合约成交，同时产生等量的多头和空头持仓。

因此，不能把双方的 `openVolume` 相加后认为 Open Interest 是 60 LOT。这里的 Open Interest 是单边未平仓数量：

\\[ OI=30\ LOT \\]

## **7. 整个用例的状态变化**

**初始订单簿**

**ASK 10,770**

# **40 LOT**

UID_1 · GTC · Maker

**UID_2 提交 BID IOC 30 LOT**

成交

# **30 LOT**

Maker / Taker 均成交 30

剩余挂单

# **10 LOT**

UID_1 的 GTC ASK

**成交后的账户状态**

| 项目           | UID_1 Maker | UID_2 Taker |
| ------------ | ----------- | ----------- |
| 持仓方向         | SHORT       | LONG        |
| Open Volume  | 30          | 30          |
| Pending Buy  | 0           | 0           |
| Pending Sell | 10          | 0           |
| JPY 手续费      | 60          | 90          |
| JPY 余额       | 239,940     | 149,910     |
| 活动订单         | 1           | 0           |

## **8. 与之前 ITFeesExchange 的核心区别**

| 对比项     | ITFeesExchange    | ITFeesMargin                        |
| ------- | ----------------- | ----------------------------------- |
| 交易模式    | 现货币币              | 保证金合约                               |
| 成交后资产变化 | Base / Quote 资产转移 | 建立 LONG / SHORT 持仓                  |
| 未成交数量   | 留在订单簿             | 留在订单簿，并体现在 pending size             |
| 手续费     | Quote Currency    | Quote Currency                      |
| 额外验证    | 账户余额、活动订单         | 持仓方向、持仓量、Pending Size、Open Interest |

**这个用例最值得记住的是：Margin 模式下，订单状态和持仓状态是两套相关但不同的状态。**

例如 UID_1：

- 订单 101 还剩 10 LOT，仍然是活动委托。
- 已经成交的 30 LOT，形成 SHORT 持仓。
- 所以它同时拥有 `openVolume=30` 和 `pendingSellSize=10`。

这也是你后续研究保证金交易所时需要重点理解的模型：**Position 表示已经成交形成的风险敞口，Pending Order 表示尚未成交、但可能改变未来风险敞口的委托。**

源码：[ITFeesMargin.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java?utm_source=chatgpt.com) · [TestConstants.java](https://raw.githubusercontent.com/exchange-core/exchange-core/master/src/test/java/exchange/core2/tests/util/TestConstants.java?utm_source=chatgpt.com)。