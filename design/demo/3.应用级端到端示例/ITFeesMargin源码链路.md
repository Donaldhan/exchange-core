


# 数值口径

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



# 部分成交（ask，GTC, maker; bid ,IOC, taker）
[](ITFeesMargin用例解析1.md) 
exchange.core2.tests.integration.ITFeesMargin.shouldProcessFees_AskGtcMakerPartial_BidIocTaker

一笔合约成交，同时产生等量的多头和空头持仓。

```java
assertThat(totalBal2.getOpenInterestLong().get(symbolId), is(30L));
assertThat(totalBal2.getOpenInterestShort().get(symbolId), is(30L));
```


# 部分成交（bid，GTC, maker; ask ,IOC, taker）
exchange.core2.tests.integration.ITFeesMargin.shouldProcessFees_BidGtcMakerPartial_AskIocTaker

# 取消不应该存在费用
exchange.core2.tests.integration.ITFeesMargin.shouldNotTakeFeesForCancelAsk