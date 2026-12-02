`risk.feature` 是 Exchange Core 的 **风控行为测试集**。阅读时，重点不是只看每条 Gherkin 语句的业务含义，而是追踪它如何经过 `OrderStepdefs` 转成 API 命令，再由 `RiskEngine` 执行资金校验、冻结、释放或拒单。

我会按“测试场景 → 预期结果 → 风控规则 → 源码执行链路”来拆解。需要注意：目前我还没有拿到你本地仓库中 `risk.feature` 的实际内容，因此不会臆测文件里有哪些 Scenario 或具体余额配置。

我查到了 `master` 分支的 `risk.feature`。文件包含 **2 个 Scenario**，分别测试基础资金不足，以及订单价格修改时的风险限额控制。以下按文件中的真实余额和订单数据演算。

参考文件：[risk.feature（GitHub 原始文件）](https://github.com/exchange-core/exchange-core/blob/master/src/test/resources/exchange/core2/tests/features/risk.feature?utm_source=chatgpt.com)

## **一、先看测试覆盖范围**

| Scenario                  | 核心测试点                | 关键结果                                                    |
| ------------------------- | -------------------- | ------------------------------------------------------- |
| `basic scenario`          | 买卖订单的资金不足检查          | `RISK_NSF`                                              |
| `move orders UP and DOWN` | 卖单数量检查、买单预留价格、改单风险限制 | `RISK_NSF`、`MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT` |

这里有两个容易混淆的概念：

- `RISK_NSF`：下单阶段的风控拒绝，表示可用资金不足。
- `MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT`：改单时，修改后的价格超出该订单允许的风险价格范围。

两者不是同一种错误：前者是资金检查失败，后者是改单价格越过风险边界。

## **二、Scenario 1：basic scenario**

### **1. 初始化账户余额**

```
Given Users and their balances:
  | user  | asset | balance |
  | Alice | XBT   | 2000000 |
  | Bob   | ETH   | 699999 |
```

账户初始状态：

| 用户    | 资产  | 余额        |
| ----- | --- | --------- |
| Alice | XBT | 2,000,000 |
| Bob   | ETH | 699,999   |

这里交易对是 `ETH_XBT`：

- Base currency：ETH
- Quote currency：XBT
- BID：买 ETH，需要 XBT。
- ASK：卖 ETH，需要 ETH。

### **2. Alice 买入 ETH：资金不足**

```
When A client Alice could not place an BID order 101
at 30000@7
(type: GTC, symbol: ETH_XBT, reservePrice: 30000)
due to RISK_NSF
```

订单参数：

| 参数           | 值      |
| ------------ | ------ |
| 订单 ID        | 101    |
| 方向           | BID    |
| 价格           | 30,000 |
| 数量           | 7      |
| 类型           | GTC    |
| reservePrice | 30,000 |

买单需要使用 XBT 作为报价币种支付资金。

测试接下来断言：

```
And A balance of a client Alice:
  | XBT | 2000000 |
And A client Alice orders:
  | id | price | size | filled | reservePrice | side |
```

这两项断言很重要：

1. Alice 的 XBT 余额仍然是 2,000,000，没有被扣减。
2. 订单列表为空，订单没有进入有效订单簿。

也就是说，风控拒单发生在订单有效进入撮合簿之前。

### **3. 给 Alice 补充资金，再次下单**

```
Given 100000 XBT is added to the balance of a client Alice
When A client Alice places an BID order 101
at 30000@7
(type: GTC, symbol: ETH_XBT, reservePrice: 30000)
```

Alice 余额变化：

\\[ 2,000,000+100,000=2,100,000 \\]

订单需要预留的资金：

\\[ 30000\times 7=210,000 \\]

下单后：

```
Then An ETH_XBT order book is:
  | bid | price | ask |
  | 7   | 30000 |     |

And A balance of a client Alice:
  | XBT | 0 |
```

这里需要特别注意：**测试中的余额是可用余额，不是账户总权益。**

Alice 的 2,100,000 XBT 全部被订单冻结或预留，其中：

- 可用余额：0
- 订单预留金额：2,100,000

为什么不是只冻结 210,000？因为这个测试的余额和订单数量、价格使用的是内部最小单位，实际 reserve 计算还涉及交易对的 scale 参数。这里不能直接把 `price × size` 当成实际资产金额。

从后面的订单成交和余额结果可以验证：Alice 买入 7 个内部 ETH 数量单位，最终收到 700,000 ETH。

### **4. Bob 卖出 ETH：资金不足**

```
When A client Bob could not place an ASK order 102
at 30000@7
(type: IOC, symbol: ETH_XBT, reservePrice: 30000)
due to RISK_NSF
```

Bob 初始只有：

\\[ 699,999\ ETH \\]

而订单要求卖出 7 个数量单位，对应：

\\[ 700,000\ ETH \\]

因此：

\\[ 699,999 < 700,000 \\]

触发 `RISK_NSF`。

测试验证：

```
Then A balance of a client Bob:
  | ETH | 699999 |
And A client Bob does not have active orders
```

这里证明：

- Bob 没有足够的 ETH。
- 拒单后余额不变。
- 没有活动订单。

注意：即使订单是 IOC，也不能绕过下单资金校验。IOC 只影响撮合后的剩余数量处理，不代表可以无资金下单。

### **5. Bob 补充 1 ETH，订单成交**

```
Given 1 ETH is added to the balance of a client Bob
When A client Bob places an ASK order 102
at 30000@7
(type: IOC, symbol: ETH_XBT, reservePrice: 30000)
```

Bob 补充后：

\\[ 699,999+1=700,000\ ETH \\]

这次满足卖单资金条件。

订单簿中 Alice 已经挂有：

```
BID 7 @ 30000
```

Bob 的 IOC ASK：

```
ASK 7 @ 30000
```

买卖价格交叉，完全成交。

```
Then The order 101 is fully matched.
LastPx: 30000, LastQty: 7
```

最终资产：

```
And A balance of a client Alice:
  | ETH | 700000 |

And A balance of a client Bob:
  | XBT | 2100000 |
```

Alice 获得 700,000 ETH，Bob 获得 2,100,000 XBT。

**Scenario 1 的核心结论：**

它验证了现货交易中两个方向的资金检查：

- BID：检查报价币种 XBT 是否足够。
- ASK：检查基础币种 ETH 是否足够。

并且验证拒单不应该产生错误的余额扣减或活动订单。

## **三、Scenario 2：move orders UP and DOWN**

这个场景更有价值。它测试的不只是余额够不够，还测试：

1. ASK 数量是否超过持仓。
2. BID 的 `reservePrice` 是否足以覆盖订单资金。
3. 修改订单价格时，是否允许突破原先的风险价格边界。
4. 成交后是否按照实际成交价格结算，并释放多余预留资金。

### **1. Alice 卖单：数量超出持仓**

初始化：

```
Given Users and their balances:
  | user  | asset | balance   |
  | Alice | ETH   | 100000000 |
```

Alice 有 100,000,000 ETH 内部单位。

先尝试：

```
When A client Alice could not place an ASK order 202
at 30000@1001
(type: GTC, symbol: ETH_XBT, reservePrice: 30000)
due to RISK_NSF
```

卖出数量为 1001，而账户只有 100,000,000 ETH。

按本用例的单位换算：

- 1000 个订单数量单位需要 100,000,000 ETH 内部单位。
- 1001 个订单数量单位需要 100,100,000 ETH 内部单位。

因此：

\\[ 100,000,000 < 100,100,000 \\]

触发 `RISK_NSF`。

随后测试验证：

```
Then A balance of a client Alice:
  | ETH | 100000000 |
And A client Alice does not have active orders
```

说明拒单没有冻结 Alice 的 ETH，也没有创建活动订单。

### **2. Alice 卖出 1000，资金刚好足够**

```
When A client Alice places an ASK order 202
at 30000@1000
(type: GTC, symbol: ETH_XBT, reservePrice: 30000)
```

数量刚好满足持仓要求：

\\[ 1000 \times 100,000 = 100,000,000 \\]

订单成功后：

```
Then A balance of a client Alice:
  | ETH | 0 |
```

这代表 100,000,000 ETH 全部被订单预留。

订单簿中：

```
ASK 1000 @ 30000
```

### **3. Alice 将卖单价格上调到 40000**

```
When A client Alice moves a price to 40000 of the order 202
```

订单变化：

| 属性           | 修改前   | 修改后   |
| ------------ | ----- | ----- |
| 价格           | 30000 | 40000 |
| 数量           | 1000  | 1000  |
| reservePrice | 30000 | 30000 |

测试结果仍然是：

```
And A balance of a client Alice:
  | ETH | 0 |
```

这里体现了一个关键设计：

**ASK 卖单的资金预留主要取决于卖出数量，而不是卖出价格。**

Alice 卖出 1000 个数量单位，不论挂价 30000、40000 还是 20000，所需要交付的 ETH 数量都没有改变。

所以修改价格不会增加 ETH 的冻结需求。

### **4. Alice 再将卖单价格下调到 20000**

```
When A client Alice moves a price to 20000 of the order 202
```

结果：

```
ASK 1000 @ 20000
reservePrice = 30000
```

余额仍然是 0。

这里也说明：`reservePrice` 不等于当前订单价格。它是订单预留风险参数，并不会随着这次改单自动变成 20000。

### **5. Bob 买单：reservePrice 太高导致资金不足**

接下来 Bob 开始下单：

```
Given Users and their balances:
  | user | asset | balance  |
  | Bob  | XBT   | 94000000 |
```

Bob 有 94,000,000 XBT。

尝试：

```
When A client Bob could not place an BID order 203
at 18000@500
(type: GTC, symbol: ETH_XBT, reservePrice: 19000)
due to RISK_NSF
```

注意这里有三个价格概念：

| 参数           | 数值    | 作用       |
| ------------ | ----- | -------- |
| price        | 18000 | 当前挂单价格   |
| reservePrice | 19000 | 买单资金预留价格 |
| size         | 500   | 买入数量     |

对于 BID，资金预留依据 `reservePrice`，而不是仅依据当前订单价格。

按该测试使用的数量和价格比例：

\\[ 500 \times 19000 \times 10 = 95,000,000 \\]

Bob 只有 94,000,000 XBT：

\\[ 94,000,000 < 95,000,000 \\]

因此拒单。

测试验证余额未变化：

```
Then A balance of a client Bob:
  | XBT | 94000000 |
And A client Bob does not have active orders
```

这里有个很重要的交易系统设计点：

**买单的风险预留不能只看当前委托价，还要考虑允许成交的价格上限。**

否则订单后续价格变化时，可能出现实际成交资金超过此前冻结金额的问题。

### **6. 将 reservePrice 从 19000 降到 18500**

```
When A client Bob places an BID order 203
at 18000@500
(type: GTC, symbol: ETH_XBT, reservePrice: 18500)
```

重新计算：

\\[ 500 \times 18500 \times 10=92,500,000 \\]

Bob 有 94,000,000，因此下单成功。

预留之后：

\\[ 94,000,000-92,500,000=1,500,000 \\]

测试验证：

```
Then No trade events
And An ETH_XBT order book is:
  |     | 20000 | 1000 |
  | 500 | 18000 |      |
And A balance of a client Bob:
  | XBT | 1500000 |
```

此时订单簿：

**ETH_XBT Order Book**

ASK

BID

# **20,000**

数量 1000

# **18,000**

数量 500

ASK 20,000 高于 BID 18,000，因此尚未成交。

### **7. Bob 将买单价格提高到 18501：超过风险上限**

```
When A client Bob could not move a price to 18501
of the order 203
due to MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT
```

当前订单：

```
BID price       = 18000
reservePrice    = 18500
```

尝试修改为：

```
BID price = 18501
```

因为：

\\[ 18501 > 18500 \\]

所以超过风险价格上限，改单失败。

测试还检查：

```
Then A balance of a client Bob:
  | XBT | 1500000 |
And A client Bob orders:
  | id  | price | size | filled | reservePrice | side |
  | 203 | 18000 | 500  | 0      | 18500        | BID  |
```

这说明：

- 原订单没有被删除。
- 原价格仍然是 18000。
- 原 reservePrice 仍然是 18500。
- 可用余额仍然是 1,500,000。

这属于典型的改单原子性要求：修改失败，不能破坏原有订单状态。

### **8. 修改到 18500：刚好达到风险上限**

```
When A client Bob moves a price to 18500 of the order 203
```

由于：

\\[ 18500 \leq 18500 \\]

修改成功。

接着：

```
When A client Bob moves a price to 17500 of the order 203
```

继续向下修改，也成功。

此时订单状态：

```
BID 500 @ 17500
reservePrice = 18500
```

这里要区分：

- `price`：实际参与撮合的订单价格。
- `reservePrice`：风险预留价格边界。

**订单价格可以在风险边界以内变化，但不能超过这个边界。**

### **9. Alice 将卖单降到 16900，触发成交**

现在订单簿：

```
ASK Alice: 1000 @ 20000
BID Bob:    500 @ 17500
```

Alice 将卖单修改为：

```
When A client Alice moves a price to 16900 of the order 202
```

此时：

\\[ 16900 < 17500 \\]

买卖价格交叉，触发撮合。

Bob 的 BID 是先前已经挂在订单簿中的订单，因此本次成交价是 Bob 的订单价格：

\\[ TradePrice=17500 \\]

成交数量：

\\[ TradeQty=500 \\]

测试断言：

```
Then The order 203 is fully matched.
LastPx: 17500, LastQty: 500, bidderHoldPrice: 18500
```

这里的 `bidderHoldPrice: 18500` 非常关键。

它表明：

- 实际成交价格是 17500。
- 买方此前按照 18500 预留资金。
- 买方预留价格和实际成交价格并不相同。

### **10. 成交后的资金结算**

我们把 Bob 的资金变化算清楚。

Bob：买方

原先冻结：

\\[ 500\times18500\times10=92,500,000\ XBT \\]

实际成交需要：

\\[ 500\times17500\times10=87,500,000\ XBT \\]

释放多余预留资金：

\\[ 92,500,000-87,500,000=5,000,000\ XBT \\]

Bob 原本剩余可用资金 1,500,000，加上释放的 5,000,000：

\\[ 1,500,000+5,000,000=6,500,000 \\]

因此测试断言：

```
Then A balance of a client Bob:
  | XBT | 6500000  |
  | ETH | 50000000 |
```

Bob 最终：

- 可用 XBT：6,500,000
- 获得 ETH：50,000,000

Alice：卖方

Alice 原先冻结了：

\\[ 1000\times100,000=100,000,000\ ETH \\]

成交 500 个数量单位：

\\[ 500\times100,000=50,000,000\ ETH \\]

剩余：

\\[ 100,000,000-50,000,000=50,000,000\ ETH \\]

Alice 收到 XBT：

\\[ 500\times17500\times10=87,500,000\ XBT \\]

测试断言：

```
And A balance of a client Alice:
  | ETH | 0        |
  | XBT | 87500000 |
```

同时订单状态：

```
Order 202:
  price        = 16900
  size         = 1000
  filled       = 500
  reservePrice = 30000
  side         = ASK
```

剩余 500 个数量单位继续挂在订单簿中。

### **11. Alice 撤销剩余 500 数量**

```
When A client Alice cancels the remaining size 500
of the order 202
```

撤单后：

```
Then A balance of a client Alice:
  | ETH | 50000000 |
  | XBT | 87500000 |
And A client Alice does not have active orders
```

剩余 50,000,000 ETH 被释放回可用余额。

这个步骤验证了订单部分成交后撤单的资金释放逻辑。

## **四、把两个 Scenario 放在一起看**

| 风控场景  | 订单动作                         | 结果       | 核心规则          |
| ----- | ---------------------------- | -------- | ------------- |
| Alice | BID 30000\@7，资金不足            | RISK_NSF | 买单检查 XBT      |
| Alice | BID 补足资金后下单                  | 成功       | 预留报价币         |
| Bob   | ASK 30000\@7，缺少 1 ETH 内部单位   | RISK_NSF | 卖单检查 ETH      |
| Bob   | 补足 ETH 后卖出                   | 成功       | 预留基础币         |
| Alice | ASK 30000\@1001              | RISK_NSF | 数量超过持仓        |
| Alice | ASK 30000\@1000              | 成功       | 持仓刚好满足        |
| Alice | ASK 改价到 40000、20000          | 成功       | 卖单改价不改变基础币预留量 |
| Bob   | BID 18000\@500，reserve=19000 | RISK_NSF | 按预留价格检查资金     |
| Bob   | BID reserve 改为 18500         | 成功       | 资金足够          |
| Bob   | BID 改价到 18501                | 拒绝       | 超过风险价格上限      |
| Bob   | BID 改价到 18500、17500          | 成功       | 风险边界以内        |
| Alice | ASK 改价到 16900                | 成交       | 价格交叉触发撮合      |
| Alice | 撤销剩余 500                     | 成功       | 释放未成交资金       |

## **五、进一步理解：ETH_XBT 的金额换算**

这两个 Scenario 中的数字并不是简单地把 `price × size` 当作真实资产金额。

`TestConstants.java` 中的 `SYMBOLSPEC_ETH_XBT` 定义：

```
.baseCurrency(CURRENECY_ETH)  // ETH，内部单位 szabo
.quoteCurrency(CURRENECY_XBT) // XBT，内部单位 satoshi
.baseScaleK(100_000)           // 1 lot = 100K szabo
.quoteScaleK(10)               // 1 price step = 10 satoshi
```

因此：

- 1 LOT = 100,000 szabo = 0.1 ETH。
- 1 个价格单位对应 10 satoshi。
- 订单预留金额可以按下面的关系计算：

\\[ ReserveAmount=reservePrice\times size\times \frac{quoteScaleK}{1} \\]

也就是本例：

\\[ ReserveAmount=reservePrice\times size\times10 \\]

例如 Bob 的订单：

\\[ 18500\times500\times10=92,500,000 \\]

这里的 XBT 数值单位是 satoshi。

以上参数和单位定义可以在 [TestConstants.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/util/TestConstants.java?utm_source=chatgpt.com) 中核对。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **六、从测试走向源码：应该追踪什么？**

这份 Feature 验证的是外部行为。要真正理解风控实现，建议按下面顺序追踪：

**1. OrderStepdefs.java**

Gherkin 的 `could not place`、`places`、`moves a price` 分别如何映射为 API 命令，并检查什么结果码。

**2. ExchangeTestContainer.java**

如何初始化 ETH_XBT、账户余额和测试环境。

**3. RiskEngine.java**

下单前计算 reserve amount、检查可用余额、扣减可用余额、更新预留资金；改单时检查价格是否超过风险边界。

**4. MatchingEngineRouter.java / OrderBookDirectImpl.java**

订单进入撮合、价格交叉、生成成交事件。

**5. RiskEngine.java（成交后处理）**

根据实际成交价格结算，释放多余预留资金，更新账户余额。

这里有个架构重点：Exchange Core 的 Disruptor 流程并不是简单的“风控完成后就结束”。它把风控拆成了前后两个阶段：

- **R1：** `preProcessCommand`，撮合前风险处理。
- **ME：** Matching Engine，撮合执行。
- **R2：** `handlerRiskRelease`，撮合后风险释放及结算。

在 `ExchangeCore` 中可以看到 R1 先于 Matching Engine，R2 则依赖 Matching Engine 完成。

[image](https://www.google.com/s2/favicons?domain=https://gitextract.com\&sz=32)

GitExtract



**我的建议：下一步重点看&#x20;**`RiskEngine.preProcessCommand()`**&#x20;和&#x20;**`RiskEngine.handlerRiskRelease()`**。** 把这两个方法与本例 Bob 的 92,500,000 预留、87,500,000 实际成交、5,000,000 释放对应起来，就能把 Exchange Core 的现货风控闭环真正理解透。