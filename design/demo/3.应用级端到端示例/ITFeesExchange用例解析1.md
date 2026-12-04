这个用例的核心是验证：**GTC 订单在挂单期间被撤销时，是否会收取 Taker Fee。**

这里要特别区分两个动作：

- **下单时**：GTC 订单可能只是进入订单簿，并没有发生实际成交。
- **撤单时**：撤销的是尚未成交的剩余数量，本身不应被当作一笔 Taker 成交来收费。

因此，分析重点是订单是否发生过成交、手续费在哪个阶段产生，以及撤单事件是否会进入手续费结算逻辑。

## **1. 测试环境与手续费参数**

用例位于 `ITFeesExchange`，是一个集成测试。它不是只验证订单簿，而是通过真实的 Exchange Core 命令链路，检查 RiskEngine 的资金预留、撤单后的资金恢复，以及全局手续费统计。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



测试使用 `SYMBOLSPECFEE_XBT_LTC`：

| 参数            | 值         | 含义                      |
| ------------- | --------- | ----------------------- |
| Base          | XBT       | 买卖的基础资产                 |
| Quote         | LTC       | 计价资产、手续费币种              |
| `baseScaleK`  | 1,000,000 | 1 LOT = 0.01 BTC        |
| `quoteScaleK` | 10,000    | 每个价格单位对应 10,000 litoshi |
| `takerFee`    | 1,900     | 每 LOT 的 Taker 手续费       |
| `makerFee`    | 700       | 每 LOT 的 Maker 手续费       |

注意：这里的手续费是每 LOT 固定收取的内部最小单位，不是百分比费率。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **2. 第一部分：GTC BID 撤单**

对应源码第 54～81 行。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



**第一步：创建用户并充值**

```
final long ltcAmount = 3_420_000_000L;
container.createUserWithMoney(UID_2, CURRENECY_LTC, ltcAmount);
```

UID_2 有：

\\[ 3,420,000,000\ \text{litoshi}=34.2\ LTC \\]

**第二步：提交 BID GTC 订单**

```
ApiPlaceOrder order203 = ApiPlaceOrder.builder()
    .uid(UID_2)
    .orderId(orderIdOf(203))
    .price(11_400)
    .reservePrice(11_400)
    .size(30)
    .action(OrderAction.BID)
    .orderType(GTC)
    .symbol(SYMBOL_EXCHANGE_FEE)
    .build();
```

这个订单的含义：

- 买入 30 LOT，即 0.3 BTC。
- 限价为 11,400。
- 预留价格也是 11,400。
- 订单类型为 GTC，未成交部分可以留在订单簿。

这里需要预留的 LTC 包括买入资金和 Taker 手续费：

\\[ Required=(reservePrice \times step+takerFee)\times size \\]

代入：

\\[ =(11,400\times10,000+1,900)\times30 \\]

\\[ =3,420,570,000\ \text{litoshi} \\]

用户只有 3,420,000,000 litoshi，因此差：

\\[ 570,000\ \text{litoshi} \\]

所以第一次下单返回：

```
CommandResultCode.RISK_NSF
```

**第三步：验证手续费也必须预留**

```
container.addMoneyToUser(
    UID_2, CURRENECY_LTC, takerFee * 30 - 1);

container.submitCommandSync(order203, CommandResultCode.RISK_NSF);
```

补充金额：

\\[ 1,900\times30-1=56,999 \\]

此时用户总余额：

\\[ 3,420,056,999 \\]

仍然比订单所需金额少 1，因此还是 `RISK_NSF`。

再补充 1：

```
container.addMoneyToUser(UID_2, CURRENECY_LTC, 1);
container.submitCommandSync(order203, CommandResultCode.SUCCESS);
```

这次订单成功。

**这里最值得关注：GTC BID 即使尚未成交，也需要把 Taker Fee 纳入预留资金。**

这并不代表手续费已经收取，只代表系统提前确保用户有能力支付未来可能发生的成交手续费。

## **3. 撤销 BID 后发生了什么？**

```
container.submitCommandSync(
    ApiCancelOrder.builder()
        .orderId(orderIdOf(203))
        .uid(UID_2)
        .symbol(SYMBOL_EXCHANGE_FEE)
        .build(),
    CommandResultCode.SUCCESS);
```

因为订单没有发生任何成交，所以撤单时：

1. 从订单簿移除订单。
2. 释放订单冻结的买入资金。
3. 释放预留的 Taker Fee。
4. 不产生实际手续费收入。

测试验证：

```
assertThat(
    profile.getAccounts().get(CURRENECY_LTC),
    is(ltcAmount + takerFee * 30));

assertTrue(profile.fetchIndexedOrders().isEmpty());
```

也就是：

\\[ 最终余额=3,420,000,000+1,900\times30 \\]

\\[ =3,420,057,000 \\]

为什么比初始余额多 57,000？

因为用户在下单前额外充值了 57,000 litoshi，而下单时冻结的买入资金和手续费都在撤单后释放了。

全局手续费统计：

```
assertThat(totalBal1.getFees().get(CURRENECY_LTC), is(0L));
```

结果为 0。

**关键理解：预留手续费不等于收取手续费。** `<Cite refs={["turn219551view0","turn743239view0"]}/>`

## **4. 第二部分：GTC ASK 撤单**

对应源码第 83～105 行。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



这一部分和 BID 的逻辑不同。

**第一步：给用户充值 BTC**

```
final long btcAmount = 100_000_000L;
container.addMoneyToUser(UID_2, CURRENECY_XBT, btcAmount);
```

即：

\\[ 100,000,000\ satoshi=1\ BTC \\]

**第二步：提交 ASK GTC 订单**

```
ApiPlaceOrder order204 = ApiPlaceOrder.builder()
    .uid(UID_2)
    .orderId(orderIdOf(204))
    .price(11_400)
    .reservePrice(11_400)
    .size(100)
    .action(OrderAction.ASK)
    .orderType(GTC)
    .symbol(SYMBOL_EXCHANGE_FEE)
    .build();
```

订单含义：

- 卖出 100 LOT。
- 每 LOT 对应 0.01 BTC。
- 总共卖出 1 BTC。
- 限价 11,400。

ASK 订单需要冻结的是 Base Currency，也就是 XBT。

所需冻结资金：

\\[ 100\times1,000,000=100,000,000\ satoshi \\]

**为什么这里不需要额外预留手续费？**

因为这是卖出订单，手续费从成交后获得的 Quote Currency（LTC）中扣除，而不是从卖方预先冻结的 XBT 中扣除。

所以订单可以直接成功：

```
container.submitCommandSync(order204, CommandResultCode.SUCCESS);
```

**第三步：撤销 ASK**

```
container.submitCommandSync(
    ApiCancelOrder.builder()
        .orderId(orderIdOf(204))
        .uid(UID_2)
        .symbol(SYMBOL_EXCHANGE_FEE)
        .build(),
    CommandResultCode.SUCCESS);
```

撤单后，100 LOT 对应的 XBT 全部解冻。

测试验证：

```
assertThat(
    profile.getAccounts().get(CURRENECY_XBT),
    is(btcAmount));

assertTrue(profile.fetchIndexedOrders().isEmpty());
```

即：

- BTC 余额恢复到 100,000,000 satoshi。
- 没有剩余挂单。
- LTC 手续费仍然为 0。
- XBT 手续费也为 0。

## **5. 两种订单对比**

| 对比项   | BID GTC       | ASK GTC |
| ----- | ------------- | ------- |
| 冻结资产  | LTC           | XBT     |
| 预留手续费 | 是，Taker Fee   | 否       |
| 是否成交  | 否             | 否       |
| 撤单后   | 释放 LTC 和手续费预留 | 释放 XBT  |
| 实际手续费 | 0             | 0       |

最终，测试还验证：

```
assertTrue(totalBal2.isGlobalBalancesAllZero());

assertThat(totalBal2.getFees().get(CURRENECY_LTC), is(0L));
assertThat(totalBal2.getFees().get(CURRENECY_XBT), is(0L));
```

这里的 `isGlobalBalancesAllZero()` 是全局账务平衡校验，并不是用户余额归零。它与手续费为 0 是两个不同的断言。

## **6. 从交易所架构角度理解这个用例**

这个测试体现了一个重要设计：

**订单冻结资金和实际成交手续费是两个不同的账务阶段。**

**BID GTC 生命周期**

1. **下单前风控检查**

   检查可用 LTC 是否足够覆盖买入资金和 Taker Fee。
2. **下单成功**

   冻结买入资金 + 手续费预留，订单进入 OrderBook。
3. **撤单**

   OrderBook 产生 REDUCE 事件，剩余订单数量被移除。
4. **RiskEngine 处理撤单事件**

   释放相应冻结资金和手续费预留。
5. **最终结果**

   没有成交，因此手续费收入为 0。

这里有个值得继续追踪的源码点：`OrderBookDirectImpl#cancelOrder()` 会生成 `REDUCE` 事件，但真正的资金释放发生在后续 RiskEngine 处理阶段，而不是 OrderBook 自己修改用户余额。

**建议下一步沿着这条链路看：**

`OrderBookEventsHelper#sendReduceEvent()` → `MatcherTradeEvent.REDUCE` → `RiskEngine` 对应事件处理 → 释放订单冻结资金。

这样就能把这个测试从“结果断言”进一步理解为完整的撮合与资产结算流程。