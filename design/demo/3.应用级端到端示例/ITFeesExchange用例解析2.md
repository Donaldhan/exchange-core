这个用例是手续费测试中非常重要的一个场景，它验证：

**一个已经挂在订单簿中的 GTC 买单（Maker），遇到一个主动卖出的 IOC 订单（Taker），发生部分成交时，Maker 和 Taker 是否分别按照各自费率扣费。**

对应源码：

`ITFeesExchange#shouldProcessFees_BidGtcMaker_AskIocTakerPartial`

源码位置：`ITFeesExchange.java` 第 189～253 行。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



先看订单关系：

- UID_1：先提交 BID GTC，成为 Maker。
- UID_2：随后提交 ASK IOC，成为 Taker。
- IOC 卖单数量大于 Maker 买单数量，因此只能部分成交，剩余数量被取消。

这里最容易混淆的是：**Maker/Taker 是成交时的角色，不是由 BID/ASK 或 GTC/IOC 单独决定的。** 本例中 GTC 买单先进入订单簿，IOC 卖单主动与它成交，所以前者是 Maker，后者是 Taker。

## **1. 测试参数**

本例使用 `SYMBOLSPECFEE_XBT_LTC`，核心参数如下：

| 参数                  | 数值          |
| ------------------- | ----------- |
| Base Currency       | XBT         |
| Quote Currency      | LTC         |
| `baseScaleK`        | 1,000,000   |
| `quoteScaleK`（step） | 10,000      |
| Maker Fee           | 700 / LOT   |
| Taker Fee           | 1,900 / LOT |

因此：

- 1 LOT = 0.01 BTC。
- 1 LOT 在价格 11,500 时，成交金额为 \\(11,500 \times 10,000=115,000,000\\) litoshi。
- Maker 每成交 1 LOT 收取 700 litoshi。
- Taker 每成交 1 LOT 收取 1,900 litoshi。

注意，手续费是以 LTC 计价的固定单位费用，不是成交金额的百分比。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **2. 第一步：UID_1 提交 BID GTC**

源码：

```
final long ltcAmount = 200_000_000_000L;
container.createUserWithMoney(UID_1, CURRENECY_LTC, ltcAmount);

final ApiPlaceOrder order101 = ApiPlaceOrder.builder()
        .uid(UID_1)
        .orderId(TestConstants.orderIdOf(101L))
        .price(11_500L)
        .reservePrice(11_553L)
        .size(1731L)
        .action(OrderAction.BID)
        .orderType(GTC)
        .symbol(SYMBOL_EXCHANGE_FEE)
        .build();

container.submitCommandSync(order101, ...);
```

UID_1 初始有：

\\[ 200,000,000,000\ \text{litoshi}=2,000\ LTC \\]

订单参数：

| 字段           | 值      | 含义       |
| ------------ | ------ | -------- |
| orderId      | 101    | 订单 ID    |
| action       | BID    | 买入       |
| orderType    | GTC    | 持续有效     |
| price        | 11,500 | 实际限价     |
| reservePrice | 11,553 | 买单资金预留价格 |
| size         | 1,731  | 买入数量     |

这里要特别注意 `price` 和 `reservePrice` 的区别：

- `price=11,500`：实际撮合价格上限。
- `reservePrice=11,553`：风控计算冻结资金时使用的预留价格。

由于是 BID GTC，订单尚未成交，但系统需要提前冻结买入资金和 Taker Fee。

冻结金额：

\\[ (reservePrice\times step+takerFee)\times size \\]

代入：

\\[ (11,553\times10,000+1,900)\times1,731 \\]

\\[ =199,999,? \\]

这笔金额可以直接用源码中的 `expectedFundsLtc` 计算，关键在于：它是按预留价格和 Taker Fee 计算，而不是按实际成交价计算。

先把冻结金额算准确：

\\[ (115,530,000+1,900)\times1,731 =199,985,718,900 \\]

所以 UID_1 下单成功后，LTC 可用余额为：

\\[ 200,000,000,000-199,985,718,900 =14,281,100 \\]

这说明 UID_1 几乎全部资金都被冻结了。

测试随后验证：

```
assertThat(profile.getAccounts().get(CURRENECY_LTC),
    is(expectedFundsLtc));

assertThat(
    profile.fetchIndexedOrders().get(orderIdOf(101L)).price,
    is(order101.price));
```

这里验证两个结果：

1. 预留资金计算正确。
2. 订单 101 已经进入活动订单索引，且实际挂单价格是 11,500，而不是预留价格 11,553。

**此时还没有发生任何成交，所以手续费统计仍然为 0。**

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **3. 第二步：UID_2 提交 ASK IOC**

源码：

```
final long btcAmount = 2_000_000_000L;
container.createUserWithMoney(UID_2, CURRENECY_XBT, btcAmount);

final ApiPlaceOrder order102 = ApiPlaceOrder.builder()
        .uid(UID_2)
        .orderId(TestConstants.orderIdOf(102))
        .price(11_493L)
        .size(2000L)
        .action(OrderAction.ASK)
        .orderType(OrderType.IOC)
        .symbol(SYMBOL_EXCHANGE_FEE)
        .build();

container.submitCommandSync(order102, ...);
```

UID_2 初始持有：

\\[ 2,000,000,000\ satoshi=20\ BTC \\]

卖单参数：

| 字段        | 值         |
| --------- | --------- |
| orderId   | 102       |
| action    | ASK       |
| orderType | IOC       |
| price     | 11,493    |
| size      | 2,000 LOT |

这里的价格关系是：

\\[ 11,493 < 11,500 \\]

对于 ASK 卖单而言，只要买方价格不低于卖方限价，就可以成交。

而订单簿中存在 UID_1 的 BID 订单：

\\[ BID\ price=11,500 \\]

所以满足撮合条件。

### **为什么只成交 1,731 LOT？**

因为订单簿中只有 UID_1 这一笔 1,731 LOT 的买单。

| 订单          | 方向            | 数量    | 价格     |
| ----------- | ------------- | ----- | ------ |
| UID_1 / 101 | BID GTC Maker | 1,731 | 11,500 |
| UID_2 / 102 | ASK IOC Taker | 2,000 | 11,493 |

撮合结果：

\\[ matchedSize=\min(2,000,1,731)=1,731 \\]

\\[ remainingSize=2,000-1,731=269 \\]

所以：

- 成交 1,731 LOT。
- 剩余 269 LOT。
- IOC 不允许剩余数量继续挂单，因此 269 LOT 被取消（在订单簿事件中表现为未成交剩余量的 REJECT 事件）。
- UID_1 的 GTC 买单全部成交，也从订单簿移除。

这里还有一个重要细节：**成交价是 Maker 的价格 11,500，而不是 Taker 的限价 11,493。**

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **4. 第三步：验证 Maker 的账户余额**

源码：

```
container.validateUserState(UID_1, profile -> {
    assertThat(profile.getAccounts().get(CURRENECY_LTC),
        is(ltcAmount - (order101.price * step + makerFee) * 1731L));

    assertThat(profile.getAccounts().get(CURRENECY_XBT),
        is(1731L * SYMBOLSPECFEE_XBT_LTC.baseScaleK));

    assertTrue(profile.fetchIndexedOrders().isEmpty());
});
```

UID_1 是买方 Maker。

### **4.1 LTC 扣款**

Maker 按实际成交价格支付买入资金，同时支付 Maker Fee：

\\[ LTC\ Cost=(11,500\times10,000+700)\times1,731 \\]

\\[ =199,066,211,700 \\]

剩余 LTC：

\\[ 200,000,000,000-199,066,211,700 =933,788,300 \\]

注意：下单时冻结的是按 `reservePrice=11,553` 计算的资金，成交时只按照实际成交价 11,500 结算，多冻结的部分需要释放。

### **4.2 XBT 入账**

\\[ 1,731\times1,000,000 =1,731,000,000\ satoshi \\]

也就是 17.31 BTC。

### **4.3 为什么订单索引为空？**

因为 GTC 订单 101 的 1,731 LOT 已全部成交，没有剩余数量，所以不再属于活动订单。

Maker 最终结果

| 资产   | 最终余额                  |
| ---- | --------------------- |
| LTC  | 933,788,300 litoshi   |
| XBT  | 1,731,000,000 satoshi |
| 活动订单 | 0                     |

## **5. 第四步：验证 Taker 的账户余额**

源码：

```
container.validateUserState(UID_2, profile -> {
    assertThat(profile.getAccounts().get(CURRENECY_LTC),
        is((order101.price * step - takerFee) * 1731L));

    assertThat(profile.getAccounts().get(CURRENECY_XBT),
        is(btcAmount - 1731L * SYMBOLSPECFEE_XBT_LTC.baseScaleK));

    assertTrue(profile.fetchIndexedOrders().isEmpty());
});
```

UID_2 是卖方 Taker。

### **5.1 LTC 入账**

卖方按照 Maker 的成交价格获得 LTC，同时扣除 Taker Fee：

\\[ LTC\ Received=(11,500\times10,000-1,900)\times1,731 \\]

\\[ =199,061,711,100 \\]

### **5.2 XBT 扣款**

实际成交的数量是 1,731 LOT：

\\[ 1,731\times1,000,000=1,731,000,000 \\]

原来有 2,000,000,000 satoshi，因此：

\\[ 2,000,000,000-1,731,000,000 =269,000,000 \\]

也就是 2.69 BTC。

这 2.69 BTC 对应未成交的 269 LOT。因为 IOC 不允许挂单，所以这部分冻结资金会被释放。

### **5.3 为什么 Taker 的订单索引也为空？**

IOC 订单无论是否完全成交，都不会把剩余数量挂入订单簿。

本例中 1,731 LOT 成交，269 LOT 取消，所以订单 102 也没有活动订单记录。

Taker 最终结果

| 资产   | 最终余额                    |
| ---- | ----------------------- |
| LTC  | 199,061,711,100 litoshi |
| XBT  | 269,000,000 satoshi     |
| 活动订单 | 0                       |

## **6. 第五步：验证手续费统计**

源码：

```
final TotalCurrencyBalanceReportResult totalBal2 =
    container.totalBalanceReport();

final long ltcFees = (makerFee + takerFee) * 1731L;

assertTrue(totalBal2.isGlobalBalancesAllZero());

assertThat(totalBal2.getFees().get(CURRENECY_LTC),
    is(ltcFees));

assertThat(totalBal2.getClientsBalancesSum().get(CURRENECY_LTC),
    is(ltcAmount - ltcFees));

assertThat(totalBal2.getClientsBalancesSum().get(CURRENECY_XBT),
    is(btcAmount));
```

手续费总额：

\\[ TotalFee=(MakerFee+TakerFee)\times MatchedSize \\]

\\[ =(700+1,900)\times1,731 \\]

\\[ =\boxed{4,500,600\ litoshi} \\]

其中：

| 手续费类型     | 计算            | 金额            |
| --------- | ------------- | ------------- |
| Maker Fee | 700 × 1,731   | 1,211,700     |
| Taker Fee | 1,900 × 1,731 | 3,288,900     |
| 合计        | 2,600 × 1,731 | **4,500,600** |

为什么 LTC 的 `clientsBalancesSum` 是：

\\[ 200,000,000,000-4,500,600 =199,995,499,400 \\]

因为买卖双方的 LTC 余额加起来，等于初始 LTC 总额扣除双方支付的手续费。

XBT 则是：

\\[ 1,731,000,000+269,000,000 =2,000,000,000 \\]

XBT 没有损失，全部转移到了买方或仍留在卖方账户。

## **7. 整个撮合过程总结**

**订单簿变化**

**初始状态**

买盘 BID

**11,500 @ 1,731 LOT**

UID_1 · GTC · Maker

UID_2 提交 ASK IOC 2,000 LOT

成交

# **1,731**

LOT @ 11,500

剩余取消

# **269**

LOT · IOC 未成交部分

**最终状态**

- UID_1 的 GTC 买单全部成交，从订单簿移除。
- UID_2 的 IOC 卖单成交 1,731 LOT，剩余 269 LOT 取消。
- 双方均无活动订单。
- LTC 手续费累计 4,500,600 litoshi。

## **8. 这个用例真正想验证什么？**

我认为可以提炼为四个核心知识点：

1. **Maker/Taker 由订单进入撮合的先后决定**：先挂簿的 GTC 买单是 Maker，主动进入订单簿的 IOC 卖单是 Taker。
2. **成交价采用 Maker 价格**：11,500，而不是 Taker 的限价 11,493。
3. **手续费按实际成交数量计算**：不是按原始订单数量计算。Taker 提交 2,000 LOT，但只成交 1,731 LOT，因此手续费也只收取 1,731 LOT 对应的金额。
4. **预冻结和实际结算不同**：Maker 下单时按 reservePrice 和 Taker Fee 预留资金，成交时按照 Maker Fee 进行结算，并释放多余冻结资金。

特别值得你继续研究的是：`OrderBookDirectImpl#tryMatchInstantly()` 生成 TRADE 事件后，RiskEngine 是如何区分 Maker 和 Taker，并分别应用 `makerFee`、`takerFee` 的。

这条链路能帮助你理解撮合引擎与资产风控引擎之间如何通过事件完成成交结算。