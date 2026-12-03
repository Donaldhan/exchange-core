


现货
exchange.core2.core.orderbook.OrderBookDirectImplExchangeTest
期货
exchange.core2.core.orderbook.OrderBookDirectImplMarginTest

基础测试类：

exchange.core2.core.orderbook.OrderBookBaseTest


[初始订单book](./初始订单book.md)


# GTC挂单
exchange.core2.core.orderbook.OrderBookBaseTest.shouldAddGtcOrders
[GTC挂单](./GTC挂单.md)



# 重复挂单
exchange.core2.core.orderbook.OrderBookBaseTest.shouldIgnoredDuplicateOrder
exchange.core2.core.orderbook.IOrderBook.processCommand
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderPlaceGtc
[重复挂单](./重复挂单.md)


# 撤单
exchange.core2.core.orderbook.OrderBookBaseTest.shouldRemoveBidOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldRemoveAskOrder

exchange.core2.core.orderbook.OrderBookDirectImpl.cancelOrder
[撤单](./撤单.md)  

# 减量
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReduceBidOrder


exchange.core2.core.orderbook.OrderBookBaseTest.shouldReduceAskOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.reduceOrder

清空价格桶
exchange.core2.core.orderbook.OrderBookBaseTest.shouldRemoveOrderAndEmptyBucket

[减量](./减量.md)  


# 未知订单/他人订单/非法减量	

exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenDeletingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenDeletingOtherUserOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenUpdatingOtherUserOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenUpdatingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenReducingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenReducingByZeroOrNegativeSize
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderExistingBucket



# 改价（已存在桶 / 新桶）

exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderExistingBucket
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderNewBucket

# MATCHING TESTS IOC 部分成交 / 吃穿 BBO / 跨两档 / 吃光流动性 / 剩余被拒
IOC 部分成交
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchIocOrderPartialBBO
吃穿 BBO
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchIocOrderFullBBO
跨两档
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchIocOrderWithTwoLimitOrdersPartial
吃光流动性
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchIocOrderFullLiquidity
剩余被拒
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchIocOrderWithRejection


# FOK BUDGET ORDERS FOK_BUDGET 预算不足/刚好/富余（买、卖）	
[预算不足](./预算不足)
exchange.core2.core.orderbook.OrderBookBaseTest.shouldRejectFokBidOrderOutOfBudget
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderMatchFokBudget
[预算解析](./预算解析)
exchange.core2.core.orderbook.OrderBookDirectImpl.isBudgetLimitSatisfied



exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchFokBidOrderExactBudget
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchFokBidOrderExtraBudget

[预算不足](./预算不足)
exchange.core2.core.orderbook.OrderBookBaseTest.shouldRejectFokAskOrderBelowExpectation
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchFokAskOrderExactExpectation
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMatchFokAskOrderExtraBudget


# MARKETABLE GTC ORDERS  可成交 GTC 全部/部分成交后挂单、跨两档
可成交 GTC 全部
exchange.core2.core.orderbook.OrderBookBaseTest.shouldFullyMatchMarketableGtcOrder
部分成交后挂单
exchange.core2.core.orderbook.OrderBookBaseTest.shouldPartiallyMatchMarketableGtcOrderAndPlace
exchange.core2.core.orderbook.OrderBookBaseTest.shouldFullyMatchMarketableGtcOrder2Prices
exchange.core2.core.orderbook.OrderBookBaseTest.shouldFullyMatchMarketableGtcOrderWithAllLiquidity

# Move 行为可成交单（全部/跨两档/吃光）	
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderFullyMatchAsMarketable
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderFullyMatchAsMarketable2Prices
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderMatchesAllLiquidity

# 
exchange.core2.core.orderbook.OrderBookBaseTest.multipleCommandsKeepInternalStateTest


