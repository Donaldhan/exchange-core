是的，但需要区分交易所的资金冻结策略：**下单时是否预留手续费，取决于手续费扣款币种、费率模型以及 RiskEngine 的实现。**

针对 Exchange Core 这个例子，不能简单认为 Maker 下单时一定要额外冻结手续费。

### **1. Maker 买单需要冻结什么？**

用户 301 是买方（BID），交易对是 BTC/LTC：

- Base Currency：BTC
- Quote Currency：LTC
- Maker Fee：700 Litoshi / LOT

买单需要冻结 Quote Currency，也就是 LTC。

假设：

- 下单数量：12 LOT
- Reserve Price：1.56 LTC/LOT
- Maker Fee：700 Litoshi/LOT

订单本金：

\\[ 12 \times 1.56 = 18.72 LTC \\]

预估手续费：

\\[ 12 \times 700 = 8400 \text{ Litoshi} \\]

\\[ =0.000084 LTC \\]

如果采用本金与手续费一起预冻结的策略：

\\[ 冻结资金=18.72+0.000084 \\]

\\[ =\boxed{18.720084 LTC} \\]

### **2. 为什么不能直接认为 Exchange Core 会这样做？**

因为手续费可以有不同的扣款设计：

| 设计方案       | 下单冻结         | 成交扣款       |
| ---------- | ------------ | ---------- |
| 本金与手续费一起冻结 | 本金 + 预估手续费   | 从冻结资金中扣除   |
| 仅冻结本金      | 仅本金          | 从可用余额扣除手续费 |
| 使用独立手续费账户  | 本金 + 独立手续费预留 | 从手续费预留中扣除  |

实际交易所通常倾向于保证成交结算时资金充足，避免出现本金足够但手续费不足的情况。

### **3. 结合这个案例，手续费如何处理？**

假设采用仅冻结本金的策略：

用户 301：

- 冻结本金：18.72 LTC
- 成交 10 LOT
- Maker Fee：0.00007 LTC

成交后：

- 支付本金：15.4 LTC
- 支付手续费：0.00007 LTC
- 获得：0.1 BTC
- 剩余 2 LOT 订单继续冻结，撤单时释放剩余预留资金。

### **4. 对 Exchange Core 源码需要重点确认的地方**

我建议重点追踪以下几个位置：

1. `RiskEngine`：下单时计算冻结金额，是否包含手续费。
2. `CoreSymbolSpecification`：Maker/Taker 费率的配置和单位。
3. `UserProfile` / `UserCurrencyAccount`：账户冻结和可用余额的变化。
4. `handleTrade`：成交时手续费实际从哪个余额扣除。

**特别提醒：** 上面是两种资金冻结策略的架构分析，不代表已经确认 Exchange Core 使用哪一种。仅凭你贴出的测试代码，无法确定手续费是否在下单时预冻结。

如果你把 Exchange Core 的 `RiskEngine` 中 `placeOrder`、`handleTrade` 相关实现贴出来，我可以逐行分析，最终确认它的手续费冻结、扣除和返还机制。