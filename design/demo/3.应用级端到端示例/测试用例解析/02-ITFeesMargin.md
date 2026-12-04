# ITFeesMargin 解析：合约保证金、持仓与手续费

> 分析对象：[ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java)
> 目标：说明期货（`FUTURES_CONTRACT`）符号下，下单只做保证金校验、不扣余额；成交后按开仓量收手续费、维护 `pending*Size / openVolume / direction`；撤单只释放挂单量、不收费。
> 数值按源码公式推演；不确定处标注。

---

## 1. 结论速览

1. `ITFeesMargin` 是抽象基类；`ITFeesMarginBasic` 用 `PerformanceConfiguration.DEFAULT`（Naive 订单簿），`ITFeesMarginLatency` 用 latency 配置（Direct 订单簿）。
2. 标的是 `SYMBOLSPECFEE_USD_JPY`（symbolId 5991，与 `SYMBOL_MARGIN` 相同）：base=USD、quote=JPY、`baseScaleK=100_000`、`quoteScaleK=10`、`marginBuy=5_000`、`marginSell=6_000`、`takerFee=3`、`makerFee=2`。见 [TestConstants.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestConstants.java#L146-L157)。
3. 期货下单**不动账户余额**：`RiskEngine.placeOrder` 只调用 `canPlaceMarginOrder` 检查保证金，然后 `position.pendingHold(action, size)` 记录待成交冻结量。见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L391-L428)。
4. 保证金需求 = `max(marginBuy × (pendingBuy + 有符号持仓), marginSell × (pendingSell − 有符号持仓))`，见 [SymbolPositionRecord.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/SymbolPositionRecord.java#L128-L180)。
5. 成交时先 `pendingRelease`，再平掉反向持仓、开新仓；手续费按**新开仓量**（`sizeOpen`）乘 maker/taker 费率，扣在 **quote 货币 JPY** 上。见 [SymbolPositionRecord.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/SymbolPositionRecord.java#L183-L243) 和 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L624-L659)。
6. 撤单走 `REJECT/REDUCE` 分支，只 `pendingRelease`；当持仓与 pending 都为空时删除 `position`，因此撤单后 `profile.getPositions()` 为空。

---

## 2. 测试类结构与运行方式

```java
public abstract class ITFeesMargin {
    private final long makerFee = SYMBOLSPECFEE_USD_JPY.makerFee; // 2
    private final long takerFee = SYMBOLSPECFEE_USD_JPY.takerFee; // 3
    private final int symbolId = SYMBOLSPECFEE_USD_JPY.symbolId;  // 5991
    public abstract PerformanceConfiguration getPerformanceConfiguration();
}
```

见 [ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java#L42-L50)。

| 子类 | 配置 | 订单簿 |
| --- | --- | --- |
| `ITFeesMarginBasic` | `PerformanceConfiguration.DEFAULT` | `OrderBookNaiveImpl` |
| `ITFeesMarginLatency` | `latencyPerformanceBuilder().build()` | `OrderBookDirectImpl` |

- 用例前 `container.addSymbol(SYMBOLSPECFEE_USD_JPY)`；`ExchangeTestContainer` 默认配置 `OrdersProcessingConfiguration.DEFAULT`，其中 `marginTradingMode = MARGIN_TRADING_ENABLED`，否则期货单会被 `RISK_MARGIN_TRADING_DISABLED` 拒绝。见 [OrdersProcessingConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/OrdersProcessingConfiguration.java#L19-L38)。
- 与现货用例一样，需要用 `-Pit` 才会被 surefire 选中。

---

## 3. 数值口径

| 参数 | 值 | 说明 |
| --- | --- | --- |
| type | `FUTURES_CONTRACT` | 走保证金分支 |
| base / quote | USD / JPY | 盈亏与手续费以 JPY 计 |
| baseScaleK | 100_000 | 1 lot = 0.1 USD 名义 |
| quoteScaleK | 10 | 价格 1 = 10 JPY |
| marginBuy | 5_000 | 买 1 lot 需 5,000 JPY 保证金 |
| marginSell | 6_000 | 卖 1 lot 需 6,000 JPY 保证金 |
| takerFee | 3 | 每开 1 lot 收 3 JPY |
| makerFee | 2 | 每开 1 lot 收 2 JPY |

三条关键公式：

```text
下单保证金 = max(marginBuy * (pendingBuy + pos), marginSell * (pendingSell - pos))
成交手续费 = (takerFee 或 makerFee) * sizeOpen        // 记在 quote(JPY)
平仓盈亏  = profit += (openVolume * 成交价 - openPriceSum) * direction.multiplier
```

价格在这里不参与保证金计算，只影响 `openPriceSum` 与后续盈亏；这也是三个用例都不验证 `openPriceSum` 的原因。

---

## 4. 用例逐条解析

### 4.1 `shouldProcessFees_AskGtcMakerPartial_BidIocTaker`

见 [ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java#L52-L136)。

**挂单（maker）**：UID_1 JPY=240,000，ASK GTC 40 lots @10,770，`reservePrice=0`。

- 保证金 = 40 × 6,000 = 240,000，恰好等于余额 → 允许（边界值）。
- 断言：JPY 仍为 240,000（未扣款）；`direction=EMPTY`；`openVolume=0`；`pendingSellSize=40`；有挂单。
- 注意：期货符号不校验 `reserveBidPrice`，ASK 传 0 没有问题。

**吃单（taker）**：UID_2 JPY=150,000，BID IOC 30 lots @10,770，`reservePrice=10,770`。

- 保证金 = 30 × 5,000 = 150,000，恰好等于余额 → 允许。
- 成交 30 lots，成交价取 maker 价 10,770。

成交后状态：

| 账户 | 余额 | 持仓 | pending | 挂单 |
| --- | --- | --- | --- | --- |
| UID_1（maker 卖） | JPY 240,000 − 2×30 = 239,940 | SHORT，openVolume 30 | pendingSell 10 | 有（剩 10） |
| UID_2（taker 买） | JPY 150,000 − 3×30 = 149,910 | LONG，openVolume 30 | 0 | 无 |

- 手续费合计 = (2+3)×30 = 150 JPY，记录在 `fees(JPY)`。
- `openInterestLong(symbolId)=30`；`totalBalanceReport()` 内部会校验 long/short 相等。
- `clientsBalancesSum(JPY) = 240,000 + 150,000 − 150`。

这组断言同时说明了：**maker 的剩余挂单量进入 `pendingSellSize`，但 `openVolume` 只统计已成交的开仓量**；`direction` 在开仓后才从 `EMPTY` 变为 `SHORT`。

### 4.2 `shouldProcessFees_BidGtcMakerPartial_AskIocTaker`

见 [ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java#L138-L222)。

- UID_1 JPY=250,000，BID GTC 50 lots @10,770 → 保证金 50×5,000 = 250,000（边界），`pendingBuySize=50`，余额不变。
- UID_2 JPY=200,000，ASK IOC 30 lots @10,770 → 保证金 30×6,000 = 180,000 ≤ 200,000。
- 成交 30 lots 后：
  - UID_1：LONG 30，`pendingBuySize=20`，JPY = 250,000 − 60 = 249,940，仍有挂单。
  - UID_2：SHORT 30，pending 均为 0，JPY = 200,000 − 90 = 199,910，无挂单。
- 手续费 150 JPY，`openInterestLong=30`。

这是 4.1 的镜像，用来确认 `marginBuy` 与 `marginSell` 分别作用于 BID/ASK。

### 4.3 `shouldNotTakeFeesForCancelAsk`

见 [ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java#L225-L289)。

- UID_1 JPY=240,000，ASK GTC 40 lots @10,770 → 保证金 240,000（边界）。
- 挂单后：JPY 不变；`direction=EMPTY`、`openVolume=0`、`pendingSellSize=40`。
- 撤单后：
  - `pendingRelease` 使 `pendingSellSize` 归零；
  - `isEmpty()` 为真，`removePositionRecord` 删除持仓记录（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L793-L797)）；
  - 因此断言 `profile.getPositions().isEmpty()` 成立。
- 余额始终 240,000；`fees(JPY)=0`；`openInterestLong=0`。

撤单只释放挂单占用，不产生手续费；这一点与现货测试 4.1 的「撤单全额退款」在语义上对应，但期货本身没有资金冻结，所以只需验证 pending 与 position 被清理。

---

## 5. 通用断言解析

### 5.1 `validateUserState` 中的持仓字段

`SingleUserReportResult` 的持仓来自 RE 段（`UserProfile.positions` → `Position`），字段语义见 [SymbolPositionRecord.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/SymbolPositionRecord.java#L37-L47)：

| 字段 | 含义 |
| --- | --- |
| `direction` | `EMPTY / LONG / SHORT` |
| `openVolume` | 已成交的开仓量（不含挂单） |
| `openPriceSum` | 开仓价 × 量 的累计 |
| `pendingBuySize / pendingSellSize` | 已下单未成交的买/卖量 |
| `profit` | 已平仓累计盈亏（未结算到账户前保存在此） |

### 5.2 开放兴趣与账本

- `TotalCurrencyBalanceReportResult.getOpenInterestLong/Short` 由 RE 汇总；`ExchangeTestContainer.totalBalanceReport()` 会强制检查两者逐符号相等。
- 期货交易不改变客户资金总量（P&L 在用户之间零和），因此 `clientsBalancesSum(JPY)` 只减少手续费。

---

## 6. 线程模型与时序

与 `ITFeesExchange` 相同：命令逐条 `submitCommandSync`，断言通过报告查询读取 ME+RE 合并结果；持仓与手续费的更新在 R2（`handleMatcherEventMargin`）。报告查询进入 R1 时，组边界已等待 R2 追平，故能观察到 `openVolume` 与手续费。

---

## 7. 注意点与不确定项

1. **保证金是「检查」而非「冻结」**：测试反复断言 JPY 余额不变，只有手续费会扣减。不要把它与现货 BID 的资金冻结混淆。
2. **`reservePrice` 对期货无意义**：3 个用例都传 0（BID 除外，传了等于 price 的值也只是被忽略）。
3. **`openVolume` 与 `pendingSellSize` 的分工**是理解该类的关键：挂单只影响 pending，成交才影响 `openVolume/direction`。
4. 类注释中的 TODO（IOC reject、GTC move matching、更多撤单场景）说明本类覆盖面有限，见 [ITFeesMargin.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/integration/ITFeesMargin.java#L38-L40)。
5. 3 个用例都是单方向开仓，没有平仓/反手，因此 `profit` 恒为 0；平仓盈亏逻辑（`closeCurrentPositionFutures`）未被本类覆盖。
