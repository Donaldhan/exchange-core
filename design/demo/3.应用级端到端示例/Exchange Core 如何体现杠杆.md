你发现了一个关键点：`ITFeesMargin#shouldProcessFees_AskGtcMakerPartial_BidIocTaker`**&#x20;虽然测试的是保证金合约，但测试本身没有显式设置用户杠杆倍数。**

这不代表真实期货交易不需要杠杆，而是 Exchange Core 把部分保证金参数抽象到了合约规格和 RiskEngine 的风险计算中。

要理解它，需要区分三个概念：

1. **杠杆倍数（Leverage）**：用户希望使用多少倍杠杆，例如 10x。
2. **保证金率（Margin Rate）**：开仓所需保证金占名义价值的比例，例如 10x 对应初始保证金率约 10%。
3. **合约保证金参数（**`marginBuy`**&#x20;/&#x20;**`marginSell`**）**：Exchange Core 用于计算不同方向开仓所需保证金的参数。

## **1. Exchange Core 如何体现杠杆？**

先看测试中的合约定义：

```
SYMBOLSPECFEE_USD_JPY = CoreSymbolSpecification.builder()
    .type(SymbolType.FUTURES_CONTRACT)
    .baseCurrency(CURRENECY_USD)
    .quoteCurrency(CURRENECY_JPY)
    .baseScaleK(100_000)  // 1K USD "micro" lot
    .quoteScaleK(10)      // 10 JPY step
    .marginBuy(5_000)     // effective leverage ~21
    .marginSell(6_000)    // effective leverage ~18
    .takerFee(3)
    .makerFee(2)
    .build();
```

这里其实已经包含了杠杆信息，只是没有用 `leverage=20` 这样的形式表示。源码注释明确标注了买入方向约 21 倍、卖出方向约 18 倍。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



它采用的是：

**每张合约固定保证金，而不是用户显式选择杠杆倍数。**

先计算每张合约的名义价值：

- 1 LOT 对应 1,000 USD。
- 成交价格为 10,770。
- `quoteScaleK=10`，所以每 LOT 的名义价值为：

\\[ Notional=10770\times10=107,700\ JPY \\]

买入方向：

\\[ Leverage\_{buy}=\frac{107,700}{5,000}=21.54 \\]

卖出方向：

\\[ Leverage\_{sell}=\frac{107,700}{6,000}=17.95 \\]

所以这个测试合约实际上隐含了约 21.54x 的多头杠杆和 17.95x 的空头杠杆。

## **2. 用测试中的资金验证保证金**

这组测试数据设计得很巧妙。

**UID_1：ASK GTC，卖出 40 LOT**

初始 JPY：

\\[ 240,000 \\]

卖出方向保证金：

\\[ 40\times marginSell =40\times6,000 =240,000 \\]

刚好等于账户余额，因此订单能够通过风控。

**UID_2：BID IOC，买入 30 LOT**

初始 JPY：

\\[ 150,000 \\]

买入方向保证金：

\\[ 30\times marginBuy =30\times5,000 =150,000 \\]

也刚好等于账户余额，因此订单同样能够通过风控。

这说明该测试不是没有杠杆，而是通过 `marginBuy`、`marginSell` 隐式定义保证金要求。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+1



## **3. RiskEngine 如何计算保证金？**

重点看：

`SymbolPositionRecord#calculateRequiredMarginForOrder()`

源码核心逻辑：

```
final long signedPosition = openVolume * direction.getMultiplier();

long marginBuy = spec.marginBuy
        * (pendingBuySize + signedPosition);

long marginSell = spec.marginSell
        * (pendingSellSize - signedPosition);

final long currentMargin = Math.max(marginBuy, marginSell);

if (action == OrderAction.BID) {
    marginBuy += spec.marginBuy * size;
} else {
    marginSell += spec.marginSell * size;
}

final long newMargin = Math.max(marginBuy, marginSell);

return (newMargin <= currentMargin) ? -1 : newMargin;
```

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub

可以抽象成：

\\[ SignedPosition=OpenVolume\times Direction \\]

\\[ BuyRisk=PendingBuy+SignedPosition \\]

\\[ SellRisk=PendingSell-SignedPosition \\]

\\[ RequiredMargin= \max( BuyRisk\times MarginBuy,\  SellRisk\times MarginSell ) \\]

这里的核心设计是：**多空方向分别计算风险保证金，最后取较大值。**

例如 UID_1：

- 已成交建立 SHORT 30 LOT。
- 还有 ASK GTC 10 LOT 未成交。
- `openVolume=30`，`direction=SHORT`，方向乘数为 -1。
- `pendingSellSize=10`。

则：

\\[ SignedPosition=-30 \\]

\\[ BuyRisk=0-30=-30 \\]

\\[ SellRisk=10-(-30)=40 \\]

\\[ RequiredMargin=\max(-30\times5000,\ 40\times6000) \\]

\\[ =\boxed{240,000\ JPY} \\]

也就是说，已开仓的 30 LOT 空头和未成交的 10 LOT 卖单合并计算，要求 240,000 JPY 保证金。

## **4. 实际期货交易所通常如何处理用户杠杆？**

真实交易所通常会增加一层用户杠杆配置。

例如用户选择 BTCUSDT 永续合约 10x：

**用户选择 10x 杠杆**

# **10x**

假设开仓名义价值为 100,000 USDT

名义价值

**100,000 USDT**

初始保证金率（IMR）

**10%**

初始保证金（IM）

**10,000 USDT**

理论最大杠杆

**10x**

实际系统还需要考虑风险限额、维持保证金、手续费预留等，因此不一定简单等于 \\(1/L\\)。

通常分成以下几个环节：

| 环节    | 处理内容              |
| ----- | ----------------- |
| 杠杆配置  | 用户设置账户或合约的最大杠杆    |
| 风险限额  | 根据仓位名义价值确定允许的最高杠杆 |
| 初始保证金 | 判断是否允许开仓          |
| 维持保证金 | 判断持仓是否需要减仓或强平     |
| 强平    | 保证金低于风险阈值时触发      |
| 风险准备金 | 处理强平后的穿仓风险        |

例如某交易所的风险限额可能是：

| 仓位名义价值                 | 最大杠杆 |
| ---------------------- | ---- |
| 0～50,000 USDT          | 100x |
| 50,000～250,000 USDT    | 50x  |
| 250,000～1,000,000 USDT | 20x  |
| 1,000,000 USDT 以上      | 10x  |

这意味着即使用户选择 100x，当仓位规模扩大后，也可能被系统限制到 50x 或更低。

## **5. Exchange Core 与真实交易所的差异**

| 能力    | Exchange Core 当前实现             | 完整交易所通常需要        |
| ----- | ------------------------------ | ---------------- |
| 杠杆表达  | 合约级 `marginBuy` / `marginSell` | 用户级或仓位级杠杆        |
| 初始保证金 | 固定每合约保证金                       | 按名义价值、杠杆和风险限额计算  |
| 多空保证金 | 分方向计算                          | 分方向、逐仓/全仓等       |
| 保证金检查 | 下单时检查所需保证金                     | 下单、成交、资金变动时动态检查  |
| 持仓盈亏  | `estimateProfit()`             | 标记价格、资金费率等完整 PnL |
| 维持保证金 | 没有完整的维持保证金档位模型                 | 必须支持             |
| 强平    | 没有完整强平引擎                       | 必须支持             |
| 风险限额  | 没有完整的阶梯风险限额                    | 通常需要             |

尤其注意：Exchange Core 的 `calculateRequiredMarginForFutures()` 和 `estimateProfit()` 是保证金风控的基础模型，不能直接等同于完整交易所的初始保证金、维持保证金和强平体系。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub+2



## **6. 对你研究 CEX 架构的建议**

如果你后续设计自己的合约交易系统，我建议把杠杆和保证金拆成三个层次：

```
用户配置层
  ├── accountMode: CROSS / ISOLATED
  ├── leverage: 10x
  └── positionMode: ONE_WAY / HEDGE

合约风险配置层
  ├── maxLeverage
  ├── initialMarginRate
  ├── maintenanceMarginRate
  ├── riskLimitTiers
  └── makerFee / takerFee

风险引擎层
  ├── calculateInitialMargin()
  ├── calculateMaintenanceMargin()
  ├── calculateAvailableBalance()
  ├── calculateUnrealizedPnl()
  └── checkLiquidation()
```

这里尤其要注意：

- 用户杠杆是配置参数。
- 初始保证金是开仓准入条件。
- 维持保证金是持仓风险阈值。
- 强平是风险处置流程。

它们不能混为一谈。

**我的建议是：继续读 Exchange Core 时，重点研究&#x20;**`RiskEngine#canPlaceMarginOrder()`**、**`SymbolPositionRecord#calculateRequiredMarginForOrder()`**&#x20;和&#x20;**`estimateProfit()`**。** 这三处能帮你建立保证金风控的基础认知；然后再补充逐仓/全仓、风险限额、维持保证金和强平机制，才是完整的合约交易所风控模型。