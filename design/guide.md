https://github.com/Donaldhan/exchange-core


https://github.com/Donaldhan/agrona
https://github.com/aeron-io/aeron



* 熟悉业务流程参见demo文件夹

下单撮合

现货

期货

# todo
1. 仔细研究分组控制：exchange.core2.core.processors.GroupingProcessor.processEvents

[//]: # (2. 下单撮合等业务)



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


4. 处理订单
exchange.core2.core.processors.MatchingEngineRouter.processOrder


5. 风控引擎后处理
exchange.core2.core.processors.RiskEngine.handlerRiskRelease

6. 撮合结果处理器
exchange.core2.core.processors.ResultsHandler.onEvent

7. api处理结果
exchange.core2.core.ExchangeApi.processResult
exchange.core2.core.ExchangeApi

# 启动引擎

1. 重放日志，启动日志刷盘
exchange.core2.core.ExchangeCore.startup

exchange.core2.core.processors.journaling.DiskSerializationProcessor.replayJournalFullAndThenEnableJouraling
[历史日志重放](框架分析/历史日志重放.md)  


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


## 下单、改单、撤单




# 日志落盘

[//]: # (TODO)
exchange.core2.core.processors.journaling.DiskSerializationProcessor.writeToJournal



# 持久化
exchange.core2.core.ExchangeApi.submitPersistCommandAsync