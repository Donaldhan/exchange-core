

测试用例
基础挂单成交、改单，取消单
src/test/resources/exchange/core2/tests/features/basic.feature

src/test/resources/exchange/core2/tests/features/risk.feature


OrderStepdefs：驱动测试用例
exchange.core2.tests.steps.OrderStepdefs 可以理解为 Exchange Core 的 BDD（Behavior-Driven Development，行为驱动开发）测试适配层

[OrderStepdefs如何运行](./OrderStepdefs如何运行.md)     
[OrderStepdefs推演](./OrderStepdefs推演.md)     

# basic.feature
When A client Alice could not place an BID order 101 at 30000@7 (type: GTC, symbol: ETH_XBT, reservePrice: 30000) due to RISK_NSF

Alice 尝试提交一个 ETH_XBT 的限价买单，但是因为账户资金不足（RISK_NSF），交易所拒绝了这笔订单。
这里 NSF 是 Not Sufficient Funds 的缩写，即余额不足。
exchange.core2.tests.util.TestConstants.SYMBOLSPEC_ETH_XBT



# risk.feature

When A client Bob could not move a price to 18501 of the order 203 due to MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT
Bob 将买单价格提高到 18501：超过风险上限

[risk-feature风控示例解读](./risk-feature风控示例解读.md)   
[risk-feature触发风控相关的示例](./risk-feature触发风控相关的示例.md)   
[风险价格边界检查](./风险价格边界检查.md)   

> Exchange Core 对现货 BID 订单，在下单时确定一个 reserveBidPrice，改单时允许价格下调或在该价格以内调整，但不允许上调突破该价格。

它本质上是一种 订单级资金风险边界（Order-level Risk Price Limit），而不是市场价格限制，也不是账户余额检查。


# 启动示例

## 基于本地订单簿的OrderBookNaiveImpl简单示例
exchange.core2.tests.RunCukeNaiveTests.CukeNaiveLifeCycleHandler.setEventPublisher
exchange.core2.core.common.config.PerformanceConfiguration.baseBuilder
exchange.core2.core.orderbook.OrderBookNaiveImpl



com.lmax.disruptor.BlockingWaitStrategy


## 基于OrderBookDirectImpl延迟验证
exchange.core2.tests.RunCukesDirectLatencyTests.CukeNaiveLifeCycleHandler.setEventPublisher
com.lmax.disruptor.BusySpinWaitStrategy
exchange.core2.core.orderbook.OrderBookDirectImpl


## 基于OrderBookDirectImpl吞吐量验证
exchange.core2.tests.RunCukesDirectThroughputTests.CukeNaiveLifeCycleHandler.setEventPublisher
com.lmax.disruptor.BusySpinWaitStrategy
exchange.core2.core.orderbook.OrderBookDirectImpl


# OrderStepdefs源码入口

驱动BDD用例测试的实现 basic.feature和 risk.feature

exchange.core2.tests.steps.OrderStepdefs#OrderStepdefs


## 添加symbol
exchange.core2.core.ExchangeApi#submitBinaryDataAsync


## 同步提交命令
出入金&下单，撤单，改单

exchange.core2.core.ExchangeApi#submitCommand

账户金额不足，触发风控
exchange.core2.core.common.cmd.CommandResultCode#RISK_NSF

## 订单及账户余额相关操作
exchange.core2.tests.steps.OrderStepdefs#aClientPassAnOrder
exchange.core2.core.ExchangeApi#submitCommandAsyncFullResponse(exchange.core2.core.common.api.ApiCommand)


## 改单
exchange.core2.tests.steps.OrderStepdefs#moveOrder
exchange.core2.tests.util.ExchangeTestContainer#submitCommandSync(exchange.core2.core.common.api.ApiCommand, java.util.function.Consumer<exchange.core2.core.common.cmd.OrderCommand>)
exchange.core2.core.ExchangeApi#submitCommandAsyncFullResponse(exchange.core2.core.common.api.ApiCommand)
exchange.core2.core.common.cmd.CommandResultCode#MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT


## 请求订单簿
exchange.core2.tests.util.ExchangeTestContainer#requestCurrentOrderBook
exchange.core2.core.ExchangeApi#requestOrderBookAsync


## 查询单个用户的数据

包含订单及仓位数据
exchange.core2.tests.util.ExchangeTestContainer#getUserProfile
exchange.core2.core.ExchangeApi#processReport

