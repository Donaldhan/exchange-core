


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

[//]: # (TODO)
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenDeletingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenDeletingOtherUserOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenUpdatingOtherUserOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenUpdatingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenReducingUnknownOrder
exchange.core2.core.orderbook.OrderBookBaseTest.shouldReturnErrorWhenReducingByZeroOrNegativeSize
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderExistingBucket



# 改价（已存在桶 / 新桶）
[//]: # (TODO)

exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderExistingBucket
exchange.core2.core.orderbook.OrderBookBaseTest.shouldMoveOrderNewBucket


