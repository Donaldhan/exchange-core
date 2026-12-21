# 阶段一：项目模块及依赖关系

> 分析对象：`exchange-core`（Maven 坐标 `exchange.core2:exchange-core:0.5.4-SNAPSHOT`，Java 8）。
> 分析基准：当前工作区 `src/main` 下 91 个 Java 文件 + `pom.xml`。
> 约定：结论均给出源码位置；对无法仅凭源码确认的内容标注「不确定」。

---

## 1. 结论速览

1. **这是一个单 Maven 模块（单 jar）项目**，不是多模块聚合工程。见 [pom.xml](file:///System/Volumes/Data/resource/github/exchange-core/pom.xml#L1-L8)。
2. 代码在逻辑上分为 5 个包族：`core`（编排/API）、`core.common`（领域模型与命令）、`core.orderbook`（订单簿/撮合数据结构）、`core.processors`（风控、路由、处理线程、序列化）、`core.utils`。
3. 关键外部依赖：
   - **LMAX Disruptor 3.4.2**：事件总线（`RingBuffer<OrderCommand>`）。
   - **`exchange.core2:collections:0.5.1`**：提供 `LongAdaptiveRadixTreeMap`、`ObjectsPool` 等高性能集合；**这些类不在本仓库源码中**（全仓库搜索不到其定义）。
   - **Chronicle Wire/Bytes 2.19.1**：快照序列化、报告序列化。
   - **Agrona 1.15.1**：`LongObjectHashMap`、`MutableLong` 等。
   - **Eclipse Collections 11**：`IntObjectHashMap`、`LongObjectHashMap` 等。
   - **lz4-java 1.8.0**：日志/二进制命令压缩。
   - **OpenHFT affinity 3.2.2**：CPU 绑核。
   - **JNA 5.11.0**、**Lombok 1.18.24（provided）**、**SLF4J 1.7.36**。
4. 运行模型是「**单 RingBuffer 多生产者 + 多消费者流水线**」，业务状态（订单簿、用户账户）按 shard 单线程独占，详见阶段四、六。

---

## 2. 包结构与职责

| 包 | 职责 | 代表类型 |
|---|---|---|
| `exchange.core2.core` | 启动编排、对外 API、结果事件抽象 | `ExchangeCore`、`ExchangeApi`、`SimpleEventsProcessor`、`IEventsHandler` |
| `exchange.core2.core.common` | 领域模型、枚举、命令、配置 | `OrderCommand`、`Order`、`IOrder`、`MatcherTradeEvent`、`CoreSymbolSpecification`、`UserProfile`、`L2MarketData` |
| `…common.cmd` | 命令模型与结果码 | `OrderCommandType`、`CommandResultCode` |
| `…common.api` | 网关侧 API DTO（不可变命令对象） | `ApiPlaceOrder`、`ApiCancelOrder`、`ApiMoveOrder`、`ApiPersistState` |
| `…common.api.binary` | 二进制批量命令（加符号、加账户） | `BatchAddSymbolsCommand`、`BatchAddAccountsCommand`、`BinaryCommandType` |
| `…common.api.reports` | 报表查询/结果 | `ReportQuery`、`SingleUserReportQuery`、`TotalCurrencyBalanceReportQuery`、`StateHashReportQuery` |
| `…common.config` | 分层配置对象 | `ExchangeConfiguration`、`PerformanceConfiguration`、`SerializationConfiguration`、`InitialStateConfiguration`、`OrdersProcessingConfiguration` |
| `…core.orderbook` | 订单簿数据结构与撮合实现 | `IOrderBook`、`OrderBookDirectImpl`、`OrderBookNaiveImpl`、`OrderBookEventsHelper`、`OrdersBucketNaive`、`OrdersSpliterator` |
| `…core.processors` | 业务处理器与线程处理器 | `GroupingProcessor`、`RiskEngine`、`MatchingEngineRouter`、`TwoStepMasterProcessor`、`TwoStepSlaveProcessor`、`ResultsHandler`、`SharedPool`、`UserProfileService`、`SymbolSpecificationProvider`、`BinaryCommandsProcessor` |
| `…core.processors.journaling` | 快照与日志持久化 | `ISerializationProcessor`、`DiskSerializationProcessor`、`DummySerializationProcessor`、`SnapshotDescriptor`、`JournalDescriptor` |
| `…core.utils` | 工具类 | `AffinityThreadFactory`、`UnsafeUtils`、`SerializationUtils`、`HashingUtils`、`CoreArithmeticUtils` |

---

## 3. 内部包依赖关系

```
              exchange.core2.core
        ExchangeCore / ExchangeApi / SimpleEventsProcessor
                 │            │              │
                 │            │              └──────────────► core.common.api.*
                 │            └────────────────────────────► core.orderbook.OrderBookEventsHelper
                 ▼
        exchange.core2.core.processors
   GroupingProcessor / RiskEngine / MatchingEngineRouter
   TwoStepMasterProcessor / TwoStepSlaveProcessor / ResultsHandler
   BinaryCommandsProcessor / UserProfileService / SymbolSpecificationProvider
        │                    │                     │
        ▼                    ▼                     ▼
  core.processors.journaling  core.orderbook    core.common(.cmd/.config/.api)
        │                    │                     │
        └────────────────────┴─────────────────────┘
                             ▼
                       core.utils
```

要点：

- `ExchangeCore` 是唯一的「组装者」：它把 `ExchangeApi`、`MatchingEngineRouter`、`RiskEngine`、`GroupingProcessor`、`TwoStepMaster/SlaveProcessor`、`ResultsHandler`、`ISerializationProcessor` 连接进 Disruptor 图。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L76-L219)。
- `RiskEngine` 与 `MatchingEngineRouter` **不直接互相调用**，只通过 `OrderCommand`（共享 ring buffer 槽位）与 `MatcherTradeEvent` 链间接协作。这是理解整套架构的关键。
- `IOrderBook` 是订单簿接口，`OrderBookDirectImpl` / `OrderBookNaiveImpl` 是两种实现，由配置 `PerformanceConfiguration.orderBookFactory` 选择（默认 Naive，延迟/吞吐配置用 Direct）。见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L162)。
- `ISerializationProcessor` 是持久化接口，`DiskSerializationProcessor` 是生产实现，`DummySerializationProcessor` 是空实现（默认）。见 [SerializationConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/SerializationConfiguration.java#L20-L36)。

---

## 4. 接口 / 实现类 / 调用方矩阵

| 接口 | 实现类 | 主要调用方 |
|---|---|---|
| `IOrderBook` | `OrderBookDirectImpl`、`OrderBookNaiveImpl` | `MatchingEngineRouter.processMatchingCommand` → `IOrderBook.processCommand` |
| `IOrder` | `OrderCommand`、`Order`、`OrderBookDirectImpl.DirectOrder` | 撮合算法 `tryMatchInstantly`、`OrderBookEventsHelper` |
| `ISerializationProcessor` | `DiskSerializationProcessor`、`DummySerializationProcessor` | `ExchangeCore` 构造/启动；`RiskEngine`、`MatchingEngineRouter`；journaling handler |
| `SimpleEventHandler` | 方法引用 `riskEngine::preProcessCommand`、`riskEngine::handlerRiskRelease` | `TwoStepMasterProcessor`、`TwoStepSlaveProcessor` |
| `IEventsHandler` | 用户自定义（测试见 `ITCoreExample`） | `SimpleEventsProcessor` |
| `ReportQuery<R>` | `SingleUserReportQuery`、`TotalCurrencyBalanceReportQuery`、`StateHashReportQuery` | `BinaryCommandsProcessor.acceptBinaryFrame` → `ReportQueriesHandler` |
| `BinaryDataCommand` | `BatchAddSymbolsCommand`、`BatchAddAccountsCommand` | `BinaryCommandsProcessor` |
| `StateHash` | `UserProfile`、`SymbolPositionRecord`、`CoreSymbolSpecification`、`IOrderBook`、`Order` 等 | `StateHashReportQuery` |

---

## 5. 构建与运行相关

- `pom.xml` 仅有 `default`、`it`、`release-sign-artifacts` 三个 profile；集成测试通过 `*IntegrationTest` / `IT*.java` 命名约定筛选。见 [pom.xml](file:///System/Volumes/Data/resource/github/exchange-core/pom.xml#L414-L438)。
- 使用 Lombok `delombok` 生成源码 jar，说明代码大量依赖 Lombok 注解（`@Getter`、`@Builder`、`@RequiredArgsConstructor`）。
- `AffinityThreadFactory` 通过 `net.openhft.affinity.AffinityLock` 做 CPU 绑核，属于性能配置的一部分。见 [AffinityThreadFactory.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/AffinityThreadFactory.java#L17-L82)。

---

## 6. 不确定项

1. `exchange.core2:collections` 未在本仓库内，`LongAdaptiveRadixTreeMap` 的具体实现（节点结构、内存布局、迭代顺序保证）无法从本仓库源码确认。本文只依据其调用方式描述语义。
2. 项目实际部署形态（是否作为库嵌入网关）不在仓库中体现；`README.md` 与测试只能说明「库 + 内嵌 Disruptor」的用法。
