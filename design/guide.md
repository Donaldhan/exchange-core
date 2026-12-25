https://github.com/Donaldhan/exchange-core


https://github.com/Donaldhan/agrona
https://github.com/aeron-io/aeron



* 熟悉业务流程参见demo文件夹

# tip
* 但它仍然不等于具备生产级快照事务语义：例如，快照文件部分写入、主日志元信息写入失败、进程崩溃后的残留文件，都需要单独处理。；
* 此前源码分析发现，Sequence Gap 目前是 WARN，而不是立即终止恢复。;
* 期权暂不支持；
* 期货杠杆；

[日志落盘](框架分析/日志落盘.md)
[历史日志重放](框架分析/历史日志重放.md)
[快照持久化](框架分析/快照持久化.md)
[Snapshot和Journal存在的问题及生产级改造方案](框架分析/Snapshot和Journal存在的问题及生产级改造方案.md)
[当前存在的问题](框架分析/当前存在的问题.md)     
[高可用方案](框架分析/高可用方案.md)       




# Exchange Core2初始化
1. 初始化交易引擎订单簿、保证金等相关配置；
2. 创建匹配引擎、风控引擎、结果处理器等相关处理器；
[Exchange Core2 配置](框架分析/配置.md)      
[ExchangeCore构造](框架分析/ExchangeCore构造.md)      
[核心处理器链路](框架分析/核心处理器链路.md)    
[MatchingEngineRouter构造函数源码分析](框架分析/MatchingEngineRouter构造函数源码分析.md)     
[RiskEngine构造解析](框架分析/RiskEngine构造解析.md)   
[GroupingProcessor解析](框架分析/GroupingProcessor解析.md)
[DiskSerializationProcessor构造](框架分析/DiskSerializationProcessor构造.md)
exchange.core2.core.ExchangeCore.ExchangeCore

## 处理链路

1. 命令分组处理
exchange.core2.core.processors.GroupingProcessor.processEvents

2. 写磁盘
exchange.core2.core.processors.journaling.DiskSerializationProcessor.writeToJournal

3. 风控引擎前置处理
exchange.core2.core.processors.RiskEngine.preProcessCommand
[风控预处理结果Code分片处理](框架分析/风控预处理结果Code分片处理.md)


4. 处理订单
exchange.core2.core.processors.MatchingEngineRouter.processOrder


5. 风控引擎后处理
exchange.core2.core.processors.RiskEngine.handlerRiskRelease

6. 撮合结果处理器
exchange.core2.core.processors.ResultsHandler.onEvent

7. api处理结果
exchange.core2.core.ExchangeApi.processResult
exchange.core2.core.ExchangeApi

## 启动引擎

1. 重放日志，启动日志刷盘
   exchange.core2.core.ExchangeCore.startup

exchange.core2.core.processors.journaling.DiskSerializationProcessor.replayJournalFullAndThenEnableJouraling
[历史日志重放](框架分析/历史日志重放.md)


### 启动快照恢复


#### 撮合引擎

从快照文件，恢复分片及分片mask及订单簿；

exchange.core2.core.processors.MatchingEngineRouter.MatchingEngineRouter
ISerializationProcessor.SerializedModuleType.MATCHING_ENGINE_ROUTER
exchange.core2.core.processors.journaling.DiskSerializationProcessor.loadData



#### 风控引擎

从快照文件，恢复分片及分片mask及用户、symbol，最新成交价，fee等信息；

exchange.core2.core.processors.RiskEngine.RiskEngine
ISerializationProcessor.SerializedModuleType.MATCHING_ENGINE_ROUTER
exchange.core2.core.processors.journaling.DiskSerializationProcessor.loadData


# 日志落盘

[日志落盘](框架分析/日志落盘.md)


命令进入 Journal，并不代表：
- 风控检查通过。
- 撮合成功。
- 资金结算完成。
- API 最终返回成功。
  它记录的是需要重新执行的命令，而不是已经确认成功的业务结果。
-
exchange.core2.core.processors.journaling.DiskSerializationProcessor.writeToJournal



PERSIST_STATE_MATCHING((byte) 110, true),
PERSIST_STATE_RISK((byte) 111, true),

[历史日志重放](框架分析/历史日志重放.md)

# 快照持久化
发送风控和撮合引擎的持久化命令

exchange.core2.core.ExchangeApi.submitPersistCommandAsync
exchange.core2.core.common.api.ApiPersistState
exchange.core2.core.ExchangeApi.submitPersistCommandAsync
exchange.core2.core.ExchangeApi.publishPersistCmd

[快照持久化](框架分析/快照持久化.md)
[Snapshot和Journal存在的问题及生产级改造方案](框架分析/Snapshot和Journal存在的问题及生产级改造方案.md)


## 撮合引擎快照
PERSIST_STATE_MATCHING   
ISerializationProcessor.SerializedModuleType.MATCHING_ENGINE_ROUTER

1. 将分片及分片mask及订单簿写到快照文件中；
2. 将当前时间戳，seq，snapshotId，type，instanceId写到主log文件中；


exchange.core2.core.processors.journaling.DiskSerializationProcessor.storeData
exchange.core2.core.processors.MatchingEngineRouter.writeMarshallable

```java
public void writeMarshallable(BytesOut bytes) {
        bytes.writeInt(shardId).writeLong(shardMask);
        binaryCommandsProcessor.writeMarshallable(bytes);

        // write orderBooks
        SerializationUtils.marshallIntHashMap(orderBooks, bytes);
        }
```

//exchange.core2.core.processors.journaling.DiskSerializationProcessor.storeData
```java
 try (final OutputStream os = Files.newOutputStream(resolveMainLogPath(), StandardOpenOption.CREATE, StandardOpenOption.APPEND)) {
                os.write((System.currentTimeMillis() + " seq=" + seq + " timestampNs=" + timestampNs + " snapshotId=" + snapshotId + " type=" + type.code + " instance=" + instanceId + "\n").getBytes());
            }



private Path resolveMainLogPath() {
        return folder.resolve(String.format("%s.eca", exchangeId));
```




## 风控引擎快照
PERSIST_STATE_RISK
ISerializationProcessor.SerializedModuleType.RISK_ENGINE
exchange.core2.core.ExchangeApi.submitCommandAsync(exchange.core2.core.common.api.ApiCommand)
exchange.core2.core.ExchangeApi.submitPersistCommandAsync
exchange.core2.core.processors.RiskEngine.preProcessCommand

1. 将分片及分片mask及用户、symbol，最新成交价，fee等信息写到快照文件中；
2. 将当前时间戳，seq，snapshotId，type，instanceId写到主log文件中；
   [//]: # (exchange.core2.core.processors.RiskEngine.writeMarshallable)
```java
  public void writeMarshallable(BytesOut bytes) {

        bytes.writeInt(shardId).writeLong(shardMask);

        symbolSpecificationProvider.writeMarshallable(bytes);
        userProfileService.writeMarshallable(bytes);
        binaryCommandsProcessor.writeMarshallable(bytes);
        SerializationUtils.marshallIntHashMap(lastPriceCache, bytes);
        SerializationUtils.marshallIntLongHashMap(fees, bytes);
        SerializationUtils.marshallIntLongHashMap(adjustments, bytes);
        SerializationUtils.marshallIntLongHashMap(suspends, bytes);
    }

```


在 PERSIST_STATE_RISK 处理时，Journal Handler 有特殊逻辑：

它说明 Risk Snapshot 命令不仅会触发 RiskEngine 保存快照，还会通知 Journal Processor：
1. 注册新的 Snapshot 元信息。
2. 将当前 Journal 的基础 Snapshot ID 更新为新的 dumpId。
3. 强制刷出当前 Journal 缓冲区。
4. 切换到新的 Journal 文件序列。


# 关闭引擎

关闭刷日志到磁盘

exchange.core2.core.ExchangeCore.shutdown()
exchange.core2.core.ExchangeCore.SHUTDOWN_SIGNAL_TRANSLATOR

exchange.core2.core.processors.TwoStepMasterProcessor.processEvents
exchange.core2.core.processors.journaling.DiskSerializationProcessor.writeToJournal


# 用户管理

添加账户及调整用户余额
[用户操作解析](框架分析/用户操作解析.md)



exchange.core2.core.ExchangeApi.submitCommandAsync(exchange.core2.core.common.api.ApiCommand)
exchange.core2.core.ExchangeApi.submitCommandAsync(com.lmax.disruptor.EventTranslatorOneArg<exchange.core2.core.common.cmd.OrderCommand,T>, T, java.util.function.Function<exchange.core2.core.common.cmd.OrderCommand,R>)
exchange.core2.core.processors.RiskEngine.preProcessCommand


## 添加用户
exchange.core2.core.common.api.ApiAddUser
exchange.core2.core.ExchangeApi.ADD_USER_TRANSLATOR
exchange.core2.core.processors.UserProfileService.addEmptyUserProfile
exchange.core2.core.processors.UserProfileService.addEmptyUserProfile

## 调整用户余额
exchange.core2.core.common.api.ApiAdjustUserBalance
资产为负则为提现，正则为充值
exchange.core2.core.processors.RiskEngine.adjustBalance
exchange.core2.core.processors.UserProfileService.balanceAdjustment

## 暂停用户
exchange.core2.core.common.api.ApiSuspendUser
exchange.core2.core.ExchangeApi.SUSPEND_USER_TRANSLATOR
确保没有仓位和资产
exchange.core2.core.processors.UserProfileService.suspendUserProfile

## 恢复用户
exchange.core2.core.common.api.ApiResumeUser
exchange.core2.core.ExchangeApi.RESUME_USER_TRANSLATOR
允许从暂停状态恢复为激活状态
exchange.core2.core.processors.UserProfileService.resumeUserProfile


## 用户报告查询

[查询用户资产订单仓位报告](框架分析/查询用户资产订单仓位报告.md)  
SingleUserReportQuery
exchange.core2.core.ExchangeApi.processReport   
exchange.core2.core.ExchangeApi.submitQueryAsync
exchange.core2.core.ExchangeApi.publishQuery
exchange.core2.core.ExchangeApi.publishBinaryData(exchange.core2.core.common.cmd.OrderCommandType, net.openhft.chronicle.bytes.WriteBytesMarshallable, int, int, long, java.util.function.LongConsumer)  
exchange.core2.core.ExchangeApi.publishBinaryMessageFragment   
exchange.core2.core.processors.BinaryCommandsProcessor.acceptBinaryFrame
exchange.core2.core.common.api.reports.SingleUserReportQuery.process(exchange.core2.core.processors.RiskEngine)
exchange.core2.core.common.api.reports.SingleUserReportQuery.process(exchange.core2.core.processors.MatchingEngineRouter)

exchange.core2.core.orderbook.OrderBookEventsHelper.createBinaryEventsChain
exchange.core2.core.utils.UnsafeUtils.appendEventsVolatile


exchange.core2.core.common.api.reports.SingleUserReportQuery.createResult


## 总余额资产查询
exchange.core2.core.common.api.reports.TotalCurrencyBalanceReportQuery.process(exchange.core2.core.processors.RiskEngine)
exchange.core2.core.common.api.reports.TotalCurrencyBalanceReportQuery.process(exchange.core2.core.processors.MatchingEngineRouter)

## 状态hash报告查询
exchange.core2.core.common.api.reports.StateHashReportQuery.process(exchange.core2.core.processors.RiskEngine)
exchange.core2.core.common.api.reports.StateHashReportQuery.process(exchange.core2.core.processors.MatchingEngineRouter)


# 撮合业务相关处理


## 添加Symblol

[添加Symbol](框架分析/添加Symbol.md)

exchange.core2.core.ExchangeApi.submitBinaryDataAsync
exchange.core2.core.common.api.binary.BinaryCommandType.ADD_SYMBOLS
exchange.core2.core.ExchangeApi.publishBinaryData(exchange.core2.core.common.cmd.OrderCommandType, net.openhft.chronicle.bytes.WriteBytesMarshallable, int, int, long, java.util.function.LongConsumer)
exchange.core2.core.processors.journaling.DiskSerializationProcessor.writeToJournal
风控预处理
exchange.core2.core.processors.RiskEngine.preProcessCommand

添加symbol到订单簿
exchange.core2.core.processors.MatchingEngineRouter.processOrder
exchange.core2.core.processors.BinaryCommandsProcessor.acceptBinaryFrame
exchange.core2.core.processors.MatchingEngineRouter.handleBinaryMessage
exchange.core2.core.processors.MatchingEngineRouter.addSymbol


## 下单
ApiPlaceOrder
exchange.core2.core.ExchangeApi.NEW_ORDER_TRANSLATOR

### 风控预处理

[下单的风控预处理](框架分析/下单的风控预处理.md)

UID 分片，检查用户、Symbol、资金和保证金。
- 现货：扣减预留余额。
- 合约：增加 pendingBuySize / pendingSellSize。

检查账户，币种，现货账户余额足够，合约保证金足够

exchange.core2.core.processors.RiskEngine.preProcessCommand
exchange.core2.core.processors.RiskEngine.placeOrderRiskCheck
exchange.core2.core.processors.RiskEngine.placeOrder


现货
exchange.core2.core.processors.RiskEngine.placeExchangeOrder

期货

[下单的合约保证金风控](框架分析/下单的合约保证金风控.md)




### 撮合处理

Symbol 分片，检查 R1 结果。
- 允许：进入 OrderBook。
- 不允许：不修改订单簿。
- 允许后：成交、挂单或拒绝。
- 风控
exchange.core2.core.processors.MatchingEngineRouter.processOrder
exchange.core2.core.processors.MatchingEngineRouter.processMatchingCommand

创建订单

[下单新订单产生两种订单簿的处理方式](框架分析/下单新订单产生两种订单簿的处理方式.md)    
exchange.core2.core.orderbook.OrderBookNaiveImpl.newOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrder

#### GTC
1. 获取当前价格的匹配订单桶；
2. 尝试撮合并生成交易事件；
3. 如果没有成交，则添加订单，到orderBook；
4. 填充L2行情数量：订单簿给定深度的买卖订单价格信息（价格，价格桶总量，订单数量）


exchange.core2.core.orderbook.OrderBookNaiveImpl.newOrderPlaceGtc
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderPlaceGtc

##### OrderBookNaiveImpl
获取价格桶
exchange.core2.core.orderbook.OrderBookNaiveImpl.subtreeForMatching
尝试撮合
exchange.core2.core.orderbook.OrderBookNaiveImpl.tryMatchInstantly
撮合

[下单资金预留处理](框架分析/下单资金预留处理.md)   
[下单FOK场景预留金额处理](框架分析/下单FOK场景预留金额处理.md)  

exchange.core2.core.orderbook.OrdersBucketNaive.match


##### OrderBookDirectImpl
exchange.core2.core.orderbook.OrderBookDirectImpl.tryMatchInstantly


exchange.core2.core.orderbook.OrderBookEventsHelper.sendTradeEvent

[下单GTC撮合OrderBookDirectImpl](框架分析/下单GTC撮合OrderBookDirectImpl.md)
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderPlaceGtc
exchange.core2.core.orderbook.OrderBookDirectImpl.insertOrder


#### IOC
未成交的不分产生拒绝事件 
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderMatchIoc
exchange.core2.core.orderbook.OrderBookNaiveImpl.newOrderMatchIoc

#### FOK_BUDGET 
需要检查预算是否足够
exchange.core2.core.orderbook.OrderBookNaiveImpl.newOrderMatchFokBudget   
exchange.core2.core.orderbook.OrderBookDirectImpl.newOrderMatchFokBudget   

#### 获取订单簿快照
获取订单簿给定深度的买卖订单价格信息（价格，价格桶总量，订单数量）
exchange.core2.core.orderbook.IOrderBook.getL2MarketDataSnapshot(int)

### 风控后处理
   
根据 MatcherTradeEvent 处理：
- TRADE：资产结算、持仓更新、手续费。
- REJECT / REDUCE：释放未成交预留。
- L2：更新 LastPriceCache

exchange.core2.core.processors.RiskEngine.handlerRiskRelease
现货
exchange.core2.core.processors.UserProfileService.getUserProfileOrAddSuspended
期货


## 改单
1. 无风控预处理 ；
2. 针对现货，改价不能大于当前预留价格；将订单从原始订单价格桶移除，并尝试撮合，如果没有完全成交，则添加到新的订单价格桶；
3. 后续风控处理逻辑与下单一致； 根据 MatcherTradeEvent 处理：
- TRADE：资产结算、持仓更新、手续费。
- REJECT / REDUCE：释放未成交预留。
- L2：更新 LastPriceCache

ApiMoveOrder
exchange.core2.core.ExchangeApi.MOVE_ORDER_TRANSLATOR

exchange.core2.core.orderbook.OrderBookNaiveImpl.moveOrder

exchange.core2.core.orderbook.OrderBookDirectImpl.removeOrder

exchange.core2.core.processors.RiskEngine.handlerRiskRelease


## 减单
1. 无风控预处理
2. 如果减单后，没有待成交的size，则从订单簿和价格桶移除订单，释放未成交预留资产；
ApiReduceOrder
exchange.core2.core.ExchangeApi.REDUCE_ORDER_TRANSLATOR

exchange.core2.core.orderbook.OrderBookNaiveImpl.reduceOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.reduceOrder
触发减单事件
exchange.core2.core.orderbook.OrderBookEventsHelper.sendReduceEvent

释放未成交预留资产
exchange.core2.core.processors.RiskEngine.handlerRiskRelease
exchange.core2.core.processors.RiskEngine.handleMatcherRejectReduceEventExchange

## 撤单

1. 无风控预处理
2.从订单簿和价格桶移除订单，释放未成交预留资产；

ApiCancelOrder
exchange.core2.core.ExchangeApi.CANCEL_ORDER_TRANSLATOR
exchange.core2.core.orderbook.OrderBookNaiveImpl.cancelOrder
exchange.core2.core.orderbook.OrderBookDirectImpl.cancelOrder   
   触发减单事件
exchange.core2.core.orderbook.OrderBookEventsHelper.sendReduceEvent

exchange.core2.core.processors.RiskEngine.handlerRiskRelease



## 请求订单簿

exchange.core2.core.ExchangeApi.requestOrderBookAsync
exchange.core2.core.ExchangeApi.ORDER_BOOK_REQUEST_TRANSLATOR
exchange.core2.core.orderbook.IOrderBook.getL2MarketDataSnapshot(int)



# 重置
exchange.core2.core.common.api.ApiReset
exchange.core2.core.ExchangeApi.RESET_TRANSLATOR

风控重置
exchange.core2.core.processors.RiskEngine.reset

```java
  public void reset() {
        userProfileService.reset();
        symbolSpecificationProvider.reset();
        binaryCommandsProcessor.reset();
        lastPriceCache.clear();
        fees.clear();
        adjustments.clear();
        suspends.clear();
    }
```

撮合引擎重置 ：清楚订单簿和二进制命令处理器
org.eclipse.collections.impl.map.mutable.primitive.IntObjectHashMap.clear
exchange.core2.core.processors.MatchingEngineRouter.processOrder
exchange.core2.core.processors.BinaryCommandsProcessor.reset

#  ApiNop 
无任何操作
exchange.core2.core.ExchangeApi.NOP_TRANSLATOR
exchange.core2.core.common.api.ApiNop
