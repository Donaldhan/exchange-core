


[](ITFeesExchange初始参数.md) 



# 下单BId冻结takefee，ask则没有，取消则不收取任何费用

[](./ITFeesExchange用例解析1.md)


1. ASK 冻结不含手续费
2. BID 冻结会把takerFee算进去了

这个用例的核心是验证：**GTC 订单在挂单期间被撤销时，是否会收取 Taker Fee。**

这里要特别区分两个动作：

- **下单时**：GTC 订单可能只是进入订单簿，并没有发生实际成交。
- **撤单时**：撤销的是尚未成交的剩余数量，本身不应被当作一笔 Taker 成交来收费。

因此，分析重点是订单是否发生过成交、手续费在哪个阶段产生，以及撤单事件是否会进入手续费结算逻辑。



exchange.core2.tests.integration.ITFeesExchange.shouldRequireTakerFees_GtcCancel



# GTC全部成交fee手续（bid：maker,GTC; ask：taker,IOC）

一个已经挂在订单簿中的 GTC 买单（Maker），遇到一个主动卖出的 IOC 订单（Taker），发生部分成交时，Maker 和 Taker 是否分别按照各自费率扣费


[](./ITFeesExchange用例解析1.md)
exchange.core2.tests.integration.ITFeesExchange.shouldProcessFees_BidGtcMaker_AskIocTakerPartial


# GTC部分成交fee手续（bid：maker,GTC; ask：taker,IOC）
[](./ITFeesExchange用例解析2.md)
exchange.core2.tests.integration.ITFeesExchange.shouldProcessFees_BidGtcMakerPartial_AskIocTaker


#  GTC全部成交fee手续（ask：maker,GTC; bid：taker,IOC）

exchange.core2.tests.integration.ITFeesExchange.shouldProcessFees_AskGtcMaker_BidIocTakerPartial


# GTC部分成交fee手续（ask：maker,GTC; bid：taker,IOC）
exchange.core2.tests.integration.ITFeesExchange.shouldProcessFees_AskGtcMakerPartial_BidIocTaker
