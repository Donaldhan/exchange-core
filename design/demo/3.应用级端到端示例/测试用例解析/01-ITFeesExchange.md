# ITFeesExchange 解析：现货手续费、冻结与退款

> 分析对象：[ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java)
> 目标：说明该测试类如何用真实 `ExchangeCore` 验证「现货 BID 冻结含手续费」「maker 成交按 hold 价退款」「maker/taker 手续费分别扣减」「撤单全额释放」。
> 所有数值均按源码公式推演；不确定处单独标注。

---

## 1. 结论速览

1. `ITFeesExchange` 是**抽象基类**，本身不执行；`ITFeesExchangeBasic` 传入 `PerformanceConfiguration.DEFAULT`（`OrderBookNaiveImpl`），`ITFeesExchangeLatency` 传入 `latencyPerformanceBuilder()`（`OrderBookDirectImpl`）。两套订单簿实现都跑同一组用例。
2. 测试标的是 `SYMBOLSPECFEE_XBT_LTC`（symbolId 9340）：base=XBT（satoshi）、quote=LTC（litoshi）、`baseScaleK=1_000_000`、`quoteScaleK=10_000`、`takerFee=1900`、`makerFee=700`。见 [TestConstants.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestConstants.java#L172-L181)。
3. 现货 **BID 冻结 = size × (reserveBidPrice × quoteScaleK + takerFee)**，即挂单时按 taker 费率多冻结；**ASK 冻结 = size × baseScaleK**，不含手续费。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L430-L504) 与 [CoreArithmeticUtils.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/CoreArithmeticUtils.java#L24-L43)。
4. maker（BID）成交时的退款不是简单退回「冻结 − 成交额」，而是
   `size × ((bidderHoldPrice − 成交价) × quoteScaleK + (takerFee − makerFee))`，
   这样冻结里多算的 taker 费用差会被修正为 maker 费率。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L710-L720)。
5. taker（BID）成交只退价格差 `(hold − 成交价) × quoteScaleK`，takerFee 已经在冻结时预扣，不再退。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L776-L790)。
6. 手续费统一记在 **quote 货币（LTC）** 的 `fees` 账上，因此 `totalBalanceReport().isGlobalBalancesAllZero()` 仍为真，同时 `clientsBalancesSum(LTC) = 初始 − 手续费`。

---

## 2. 测试类结构与运行方式

```java
public abstract class ITFeesExchange {
    private final long step = SYMBOLSPECFEE_XBT_LTC.quoteScaleK;   // 10_000
    private final long makerFee = ...makerFee;                     // 700
    private final long takerFee = ...takerFee;                     // 1900
    public abstract PerformanceConfiguration getPerformanceConfiguration();
}
```

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L43-L51)。

| 子类 | 配置 | 订单簿 |
| --- | --- | --- |
| `ITFeesExchangeBasic` | `PerformanceConfiguration.DEFAULT` | `OrderBookNaiveImpl` |
| `ITFeesExchangeLatency` | `latencyPerformanceBuilder().build()` | `OrderBookDirectImpl`，BUSY_SPIN |

- 两种配置的差异见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L146)。
- JUnit 5 会从抽象父类继承 `@Test` 方法，因此两个子类各跑 5 个用例。
- Maven 默认 profile 的 surefire 不匹配 `IT*` 命名；需用 `-Pit`，其 include 为 `**/IT*.java`、`**/*IntegrationTest.java`，见 [pom.xml](file:///System/Volumes/Data/resource/github/exchange-core/pom.xml#L414-L438)。

每个用例都使用 `try (ExchangeTestContainer ...)`，容器 `close()` 会 `shutdown` 整个 Disruptor，见 [ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L126-L153)。

---

## 3. 数值口径

`SYMBOLSPECFEE_XBT_LTC`：

| 参数 | 值 |
| --- | --- |
| type | `CURRENCY_EXCHANGE_PAIR` |
| base / quote | XBT（satoshi）/ LTC（litoshi） |
| baseScaleK | 1_000_000（1 lot = 0.01 XBT） |
| quoteScaleK | 10_000（价格 1 = 10K litoshi） |
| takerFee / makerFee | 1900 / 700（每个 lot，quote 货币） |

四条关键公式：

```text
BID 冻结        = size * (reserveBidPrice * quoteScaleK + takerFee)
ASK 冻结        = size * baseScaleK
maker BID 退款  = size * ((bidderHoldPrice - 成交价) * quoteScaleK + (takerFee - makerFee))
taker BID 退款  = size * (bidderHoldPrice - 成交价) * quoteScaleK
```

对应实现：[CoreArithmeticUtils.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/CoreArithmeticUtils.java#L24-L43)、[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L452-L503) 与 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L687-L791)。

> 注意：冻结发生在 R1（风控预扣），真正的余额转移在 R2（`handlerRiskRelease`）。测试用 `submitCommandSync` 等待的是 E 阶段的完成，R2 与 E 并列；但随后的报告查询会重新经过 R1，届时 R2 已在组边界追平，见第 7 节。

---

## 4. 用例逐条解析

### 4.1 `shouldRequireTakerFees_GtcCancel`

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L54-L122)。

**A. GTC BID 撤单**

| 步骤 | 计算 | 期望 |
| --- | --- | --- |
| 入金 | UID_2 LTC = 3,420,000,000 | — |
| 下单 30 lots @11,400 reserve 11,400 | 单 lot 冻结 = 11,400×10,000+1,900 = 114,001,900；总 3,420,057,000 | 差 57,000 = takerFee×30 → `RISK_NSF` |
| 追加 `takerFee*30 - 1` = 56,999 | 仍差 1 litoshi | `RISK_NSF` |
| 追加 1 | 恰好 3,420,057,000 | `SUCCESS`，余额 0 |
| 撤单 | `REDUCE` 释放全部冻结 | 余额 = 3,420,000,000 + 57,000 |

这一步同时验证了两件事：冻结确实把 **takerFee** 算进去了（否则第一次就会成功），且 `reserveBidPrice >= price` 时允许下单（本例两者相等）。

**B. GTC ASK 撤单**

| 步骤 | 计算 | 期望 |
| --- | --- | --- |
| 追加 1 XBT = 100,000,000 satoshi | — | — |
| ASK 100 lots @11,400 | 冻结 = 100×1,000,000 = 100,000,000 | `SUCCESS`，XBT 余额 0 |
| 撤单 | 全额释放 | XBT 回到 100,000,000 |

ASK 冻结不含手续费，因此 100,000,000 刚好够、不多不少。

**账本断言**：`fees(LTC)=0`、`clientsBalancesSum(LTC)=ltcAmount + takerFee*30`。多出来的 57,000 来自测试自己追加的入金，对应 `adjustments` 的负向记录，所以 `isGlobalBalancesAllZero()` 仍成立（见 5.1）。

### 4.2 `shouldProcessFees_BidGtcMaker_AskIocTakerPartial`

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L125-L202)。

- 挂单：UID_1 BID GTC 1731 lots @11,500，`reservePrice=11,553`。
  - 单 lot 冻结 = 11,553×10,000+1,900 = 115,531,900
  - 总冻结 = 199,985,718,900；余额 = 200,000,000,000 − 199,985,718,900 = **14,281,100**（测试用公式断言）。
- 吃单：UID_2 ASK IOC 2000 lots @11,493，只成交 1731（maker 量），成交价取 maker 价 **11,500**。
- maker（UID_1，买方）：
  - 退款 = 1731×((11,553−11,500)×10,000 + (1,900−700)) = 1731×531,200 = 919,507,200
  - 净支出 = 1731×(11,500×10,000+700) = 199,066,211,700 → LTC = **933,788,300**
  - 获得 XBT = 1731×1,000,000 = 1,731,000,000
  - 无挂单
- taker（UID_2，卖方）：
  - 收入 LTC = 1731×(11,500×10,000−1,900) = **199,061,711,100**
  - XBT 剩余 = 2,000,000,000 − 1,731,000,000 = 269,000,000（IOC 未成交部分被拒，测试未展开断言）
- 手续费：`(700+1900)×1731 = 4,500,600`，`clientsBalancesSum(LTC) = 200,000,000,000 − 4,500,600`。

该用例证明：**成交价与冻结价可以不同，差额按 maker 的 hold 价退回，且费率差也被修正**。

### 4.3 `shouldProcessFees_BidGtcMakerPartial_AskIocTaker`

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L205-L283)。

与 4.2 相同，但 taker 只卖 1000 lots，maker 剩余 731 lots 留在簿上：

```text
maker LTC = ltcAmount
          - (11,500×10,000 + 700) × 1000      // 已成交部分按实际价 + makerFee
          - (11,553×10,000 + 1,900) × 731     // 未成交部分保留原冻结
```

这正是测试第 262 行的公式。断言 `fetchIndexedOrders()` 非空，说明剩余 731 lots 仍在簿；手续费只按成交量 1000 计。

### 4.4 `shouldProcessFees_AskGtcMaker_BidIocTakerPartial`

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L285-L362)。

- 挂单：UID_1 ASK GTC 2000 lots @11,500，冻结 = 2,000,000,000 XBT，余额 0。
- 吃单：UID_2 BID IOC 2197 lots @11,521，`reservePrice=11,659`，成交 2000，价格取 maker 价 11,500。
  - 冻结 = 2000×(11,659×10,000+1,900) = 233,183,800,000
  - 退款 = 2000×(11,659−11,500)×10,000 = 3,180,000,000（taker 不退费，只退价差）
  - 净支出 = 2000×(11,500×10,000+1,900) = 230,003,800,000
- maker（卖方）：XBT 保持 0；LTC = 2000×(11,500×10,000−700) = 229,998,600,000；无挂单。
- taker（买方）：XBT = 2,000,000,000；LTC = 260,000,000,000 − 230,003,800,000 = 29,996,200,000；无挂单。
- 手续费 = 2000×(1900+700) = 5,200,000。

### 4.5 `shouldProcessFees_AskGtcMakerPartial_BidIocTaker`

见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L364-L440)。

同 4.4，但 taker 只买 1997 lots：maker 的 LTC = `(11,500×10,000−700)×1997`，XBT 仍为 0（剩余 3 lots 继续占用冻结），`fetchIndexedOrders()` 非空；手续费只按 1997 计。

---

## 5. 通用断言解析

### 5.1 `totalBalanceReport()` 的账本不变式

[TotalCurrencyBalanceReportResult.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/api/reports/TotalCurrencyBalanceReportResult.java#L80-L90)：

```text
getGlobalBalancesSum = accountBalances + ordersBalances + fees + adjustments + suspends
isGlobalBalancesAllZero = 上述每个货币都为 0
getClientsBalancesSum = accountBalances + ordersBalances + suspends
```

- 入金走 `BALANCE_ADJUSTMENT`，同时记 `adjustments -= amount`（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L308-L320)），所以「用户资产 + 手续费 + 调整项」恒为 0。
- 现货冻结体现在 `ordersBalances`，成交后转为对手方 `accountBalances` 与 `fees`。
- `ExchangeTestContainer.totalBalanceReport()` 额外校验 `openInterestLong == openInterestShort`，见 [ExchangeTestContainer.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/ExchangeTestContainer.java#L310-L321)。

### 5.2 `validateUserState` 的数据来源

`validateUserState(uid, ...)` → `getUserProfile` → `processReport(new SingleUserReportQuery(uid))`。报告是 `BINARY_DATA_QUERY`：ME 段提供活跃订单，RE 段提供账户与持仓，最终按 `merge` 合并。因此同一个 profile 里既能看到「余额」也能看到「挂单」。

---

## 6. 线程模型与时序

1. 测试线程通过 `submitCommandSync(...)`（内部 `submitCommandAsync(...).join()`）逐条发送命令；每条的 `resultCode` 由 E 阶段回填。
2. `validateUserState` / `totalBalanceReport` 也是命令（`BINARY_DATA_QUERY`），走同一条 ring buffer。
3. 手续费和余额的变更在 **R2（`handlerRiskRelease`）** 完成；E 与 R2 并列。报告查询作为后续命令进入 R1，而 R1 在 `eventsGroup` 边界会阻塞等待 R2 追平（`TwoStepMasterProcessor.publishProgressAndTriggerSlaveProcessor` → `TwoStepSlaveProcessor.handlingCycle`），因此断言能看到已结算状态。见 [TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L98-L163) 和 [TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L87-L114)。
4. 每个用例 `@Timeout(10)`，超时即失败。

---

## 7. 注意点与不确定项

1. **IOC 未成交部分没有断言**：4.2 卖出 2000 只成交 1731，剩余 269 被拒；4.4 买入 2197 只成交 2000，剩余 197 被拒。测试只验证资金，不验证 `REJECT` 事件。
2. **`reservePrice == price` 是合法的**：RiskEngine 只在 `reserveBidPrice < price` 时拒绝（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L466-L471)）。
3. **类注释中的 TODO**（IOC reject、GTC move matching）表明这些分支未被本类覆盖，见 [ITFeesExchange.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesExchange.java#L37-L41)。
4. 4.2/4.3 的 BID 挂单 `reservePrice=11,553` 高于实际价格 11,500，是有意留出退款空间；若两者相等，退款公式中的价差项为 0，就只能观察到费率差。
5. 关于「报告查询前 R2 是否一定追平」：结论来自对 `TwoStep*Processor` 组边界同步逻辑的静态推演，未做运行时插桩验证（标注为推断）。
