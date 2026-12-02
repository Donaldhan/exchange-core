# 阶段七：异常恢复及持久化

> 目标：说明快照（snapshot）与日志（journal）双机制、写入/加载路径、启动恢复流程，以及异常场景下的行为与已知风险。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. 持久化抽象是 `ISerializationProcessor`，生产实现为 `DiskSerializationProcessor`（LZ4 + Chronicle Wire），默认是 `DummySerializationProcessor`（不持久化）。见 [ISerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/ISerializationProcessor.java#L29-L124)、[SerializationConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/SerializationConfiguration.java#L20-L47)。
2. 恢复模型是「**快照 + 确定性日志回放**」：
   - 快照：各模块（RE/ME）分别序列化到独立文件；
   - 日志：按输入命令流记录，重启后通过 `ExchangeApi` 重新投递，重算出状态。
3. 快照写入由两条命令协调：`PERSIST_STATE_MATCHING`（ME 快照）→ `PERSIST_STATE_RISK`（RE 快照 + 日志切文件）。见 [ExchangeApi.publishPersistCmd](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L388-L424)。
4. 启动顺序：`disruptor.start()` → `replayJournalFullAndThenEnableJouraling(...)`。见 [ExchangeCore.startup](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L221-L229)。
5. 系统是**内存态**：没有运行时崩溃自愈，只有「重启后快照 + 日志恢复」。

---

## 2. 配置入口

`ExchangeConfiguration` 组合了 `InitialStateConfiguration` 与 `SerializationConfiguration`。见 [ExchangeConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/ExchangeConfiguration.java#L15-L73)。

### 2.1 `SerializationConfiguration`

| 常量 | enableJournaling | processor |
|---|---|---|
| `DEFAULT` | false | `DummySerializationProcessor.INSTANCE` |
| `DISK_SNAPSHOT_ONLY` | false | `new DiskSerializationProcessor(...)` |
| `DISK_JOURNALING` | true | `new DiskSerializationProcessor(...)` |

见 [SerializationConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/SerializationConfiguration.java#L20-L36)。

### 2.2 `InitialStateConfiguration`

| 工厂方法 | snapshotId | journalTimestampNs | 含义 |
|---|---|---|---|
| `cleanStart(id)` | 0 | 0 | 干净启动，不读快照/日志 |
| `cleanStartJournaling(id)` | 0 | 0 | 干净启动但开启日志写入 |
| `fromSnapshotOnly(id, snapshotId, baseSeq)` | >0 | 0 | 仅加载快照 |
| `lastKnownStateFromJournal(id, snapshotId, baseSeq)` | >0 | `Long.MAX_VALUE` | 加载快照 + 回放日志 |

见 [InitialStateConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/InitialStateConfiguration.java#L50-L121)。

`fromSnapshot()` 定义为 `snapshotId != 0`；`canLoadFromSnapshot` 会检查快照文件是否存在，`throwIfSnapshotNotFound=true` 时缺失直接抛异常。见 [ISerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/ISerializationProcessor.java#L126-L153)。

---

## 3. 快照写入

### 3.1 触发

`ExchangeApi.submitCommand(ApiPersistState)` → `publishPersistCmd`：

```java
long secondSeq = ringBuffer.next(2);
long firstSeq = secondSeq - 1;
// firstSeq: PERSIST_STATE_MATCHING
// secondSeq: PERSIST_STATE_RISK
seqConsumer.accept(firstSeq, secondSeq);
ringBuffer.publish(firstSeq, secondSeq);
```

见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L388-L424)。

- 两条命令**原子发布**，保证顺序进入同一批处理。
- `ApiPersistState.dumpId` 作为 `snapshotId`，`saveState` 的两个 Future 通过 `thenCombineAsync(CommandResultCode::mergeToFirstFailed)` 合并。见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L213-L224)。

### 3.2 ME 快照

`MatchingEngineRouter.processOrder` 对 `PERSIST_STATE_MATCHING`：

```java
boolean isSuccess = serializationProcessor.storeData(
        cmd.orderId, seq, cmd.timestamp,
        SerializedModuleType.MATCHING_ENGINE_ROUTER, shardId, this);
UnsafeUtils.setResultVolatile(cmd, isSuccess, ACCEPTED, STATE_PERSIST_MATCHING_ENGINE_FAILED);
```

见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L204-L214)。

- 每个 ME shard 写自己的快照文件。
- 返回 `ACCEPTED`（而非 `SUCCESS`），因为后续 RE 快照成功才是整体成功。

### 3.3 RE 快照

`RiskEngine.preProcessCommand` 对 `PERSIST_STATE_RISK`：

```java
boolean isSuccess = serializationProcessor.storeData(
        cmd.orderId, seq, cmd.timestamp, MODULE_RE, shardId, this);
UnsafeUtils.setResultVolatile(cmd, isSuccess, SUCCESS, STATE_PERSIST_RISK_ENGINE_FAILED);
```

见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L293-L302)。

### 3.4 文件格式与落盘

`DiskSerializationProcessor.storeData`（[DiskSerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L125-L173)）：

- 文件路径：`{storageFolder}/{exchangeId}_snapshot_{snapshotId}_{RE|ME}{instanceId}.ecs`。见 [resolveSnapshotPath](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L744-L747)。
- 使用 `StandardOpenOption.CREATE_NEW`：**目标文件已存在会失败**（防止覆盖旧快照）。
- 数据用 `LZ4FrameOutputStream`（4MB 块）+ `WireType.RAW` 写入，`wire.writeBytes(obj)` 触发模块的 `writeMarshallable`。
- 同时在 `{exchangeId}.eca` 追加一行审计日志（`synchronized` 保护）。见 [storeData](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L162-L172)。
- 默认存储目录 `./dumps`，`journalFileMaxSize=4000MB`，`journalBufferSize=256KB`，压缩阈值 2048 字节。见 [DiskSerializationProcessorConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessorConfiguration.java#L46-L56)。

---

## 4. 快照加载

在 `MatchingEngineRouter` 与 `RiskEngine` 的构造器中：

```java
if (ISerializationProcessor.canLoadFromSnapshot(serializationProcessor, initStateCfg, shardId, MODULE_ME)) {
    DeserializedData deserialized = serializationProcessor.loadData(
        initStateCfg.getSnapshotId(), MATCHING_ENGINE_ROUTER, shardId, bytesIn -> { ... });
    ...
}
```

见 [MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L120-L161)、[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L114-L173)。

`loadData` 用 `LZ4FrameInputStream` + `WireType.RAW` 读回，并回调 `initFunc` 重建对象。见 [DiskSerializationProcessor.loadData](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L175-L203)。

- 构造发生在 `ExchangeCore` 的 `loaderExecutor` 中，各 shard **并行加载**。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L129-L159)。
- 加载时会校验 `shardId`、`shardMask`，不一致抛异常。
- 订单簿通过 `IOrderBook.create(...)` 按实现类型重建，`DirectOrder` 重新插入并建立索引。见 [OrderBookDirectImpl.java 构造器](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L82-L101)。

---

## 5. 日志写入

### 5.1 Handler 挂载

开启 `enableJournaling` 时，`ExchangeCore` 把 `serializationProcessor::writeToJournal` 作为 G 之后的消费者：

```java
boolean enableJournaling = serializationCfg.isEnableJournaling();
final EventHandler<OrderCommand> jh = enableJournaling ? serializationProcessor::writeToJournal : null;
if (enableJournaling) afterGrouping.handleEventsWith(jh);
```

见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L171-L176)。

`writeToJournal(OrderCommand, long dSeq, boolean eob)` 的方法签名正好匹配 Disruptor `EventHandler.onEvent(event, sequence, endOfBatch)`。

### 5.2 编码与刷盘

[`writeToJournal`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L239-L381)：

1. 若 `enableJournalAfterSeq == -1` 或 `dSeq + baseSeq <= enableJournalAfterSeq` → 跳过（回放期间/启用前不写）。
2. `SHUTDOWN_SIGNAL` → 强制 flush 后返回。
3. `!cmdType.isMutate()`（如查询）→ 跳过。
4. 首次写入时 `startNewFile(timestamp)`。
5. 写公共头：`cmdType`、`baseSeq + dSeq`、`timestamp`、`serviceFlags`、`eventsGroup`。
6. 按命令类型写各字段（`MOVE/CANCEL/REDUCE/PLACE/BALANCE_ADJUSTMENT/ADD_USER/BINARY_DATA_COMMAND` 等），见同文件 L285-L357。
7. 特殊收尾：
   - `PERSIST_STATE_RISK` → `registerNextSnapshot(...)`、`baseSnapshotId = cmd.orderId`、`filesCounter = 0`、`flushBufferSync(true)`（切新文件）。
   - `RESET` → `flushBufferSync(true)`。
   - `eob` 或缓冲区到达阈值 → `flushBufferSync(false)`。
8. `flushBufferSync`：小批量直接 `channel.write`；超过压缩阈值用 LZ4 压缩块写入；文件超过 `journalFileMaxSize` 或强制切文件时 `startNewFile`。见 [flushBufferSync](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L649-L697)。
9. `startNewFile` 使用 `RandomAccessFile(fileName, "rwd")`，即每次写入同步到磁盘。见 [startNewFile](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L699-L716)。

文件命名：`{exchangeId}_journal_{snapshotId}_{partitionId:04X}.ecj`。见 [resolveJournalPath](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L753-L755)。

### 5.3 只记录「输入」

日志记录的是命令输入（以及 `serviceFlags/eventsGroup`），不记录结果码/事件/订单簿中间状态。这是「确定性回放」的基础：同一输入序列 + 同一初始状态 → 同一最终状态。

---

## 6. 启动恢复流程

```java
public synchronized void startup() {
    if (!started) {
        disruptor.start();
        started = true;
        serializationProcessor.replayJournalFullAndThenEnableJouraling(
                exchangeConfiguration.getInitStateCfg(), api);
    }
}
```

见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L221-L229)。

### 6.1 回放

[`replayJournalFull`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L406-L446)：

1. 若 `journalTimestampNs == 0` → 直接返回 `baseSeq`（不读日志）。
2. `api.groupingControl(0, 0)`：**关闭分组**，同时让 `ResultsHandler` 抑制结果分发。
3. 按 `partitionCounter = 1,2,...` 逐个读取日志文件，直到 `FileNotFoundException`。
4. `readCommands` 反序列化每条命令，调用对应的 `api.xxx(serviceFlags, eventsGroup, timestampNs, ...)` 重放；遇到 `RESERVED_COMPRESSED` 则递归解压。见 [readCommands](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L449-L632)。
5. 返回最后一条命令的 `seq`。

### 6.2 重新开启日志

```java
public void replayJournalFullAndThenEnableJouraling(InitialStateConfiguration cfg, ExchangeApi api) {
    long seq = replayJournalFull(cfg, api);
    enableJournaling(seq, api);
}
```

`enableJournaling` 设置 `enableJournalAfterSeq = seq` 并 `api.groupingControl(0, 1)` 恢复分组与结果分发。见 [DiskSerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L383-L387) 与 [L636-L639](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L636-L639)。

### 6.3 回放期间的规则

- `GroupingProcessor.groupingEnabled=false` 时：清空 `matcherEvent/marketData` 后 `continue`，不覆盖回放命令自带的 `eventsGroup/serviceFlags`。见 [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L145-L155)。
- `ResultsHandler.processingEnabled=false`：不向用户派发结果，但 `ExchangeApi.processResult` 仍然执行（回放命令没有注册 promise，因此无副作用）。见 [ResultsHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/ResultsHandler.java#L18-L28)。
- R1/ME/R2 正常执行，从而重建订单簿、账户、持仓。

---

## 7. 一致性设计

### 7.1 序列与基准

- 日志记录 `baseSeq + dSeq`，`baseSeq` 来自 `InitialStateConfiguration.snapshotBaseSeq`，用于把「进程内 ring buffer 序列」对齐到「全局逻辑序列」。见 [DiskSerializationProcessor 构造器](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L94-L123)。
- 快照记录当时的 `seq`，日志从该 `seq` 之后继续；回放从 `snapshotId` 对应的日志文件开始。

### 7.2 快照与日志的衔接

- `PERSIST_STATE_MATCHING` 与 `PERSIST_STATE_RISK` 成对发布；ME 先写、RE 后写。
- `PERSIST_STATE_RISK` 写入日志时触发 `registerNextSnapshot` 并**切换到以新 snapshotId 命名的新日志文件**，从而保证「快照点之后」的日志与快照严格对应。
- `SnapshotDescriptor` / `JournalDescriptor` 维护快照与日志的链表关系；`SnapshotDescriptor.createNext` 记录 `seq`。见 [SnapshotDescriptor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/SnapshotDescriptor.java#L10-L47)、[JournalDescriptor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/JournalDescriptor.java#L5-L16)。

### 7.3 报告与状态哈希

`StateHashReportQuery` 可在快照/回放后校验各模块状态哈希是否一致（阶段六第 8 节）。

---

## 8. 异常处理

### 8.1 运行时异常

- 默认异常处理器 `DisruptorExceptionHandler`：记录日志 → 发布 `SHUTDOWN_SIGNAL` → `disruptor.shutdown()`。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L119-L126)。
- `GroupingProcessor` 的 `catch (Throwable)` 只推进序列并继续（该条命令被跳过）。见 [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L245-L253)。
- `TwoStepMasterProcessor` / `TwoStepSlaveProcessor` 的 `catch (Throwable)` 调用 `exceptionHandler.handleEventException(...)`。见 [TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L149-L154)、[TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L107-L112)。

### 8.2 关停

`shutdown()` 发布 `SHUTDOWN_SIGNAL` 并调用 `disruptor.shutdown(timeout)`：

- 日志 handler 收到 `SHUTDOWN_SIGNAL` 会 flush；
- 各处理器序列对齐后 Disruptor 退出；
- 超时抛 `IllegalStateException`。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L240-L271)、[DiskSerializationProcessor.writeToJournal](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L256-L262)。

### 8.3 崩溃恢复的边界

- 进程崩溃后没有自动恢复逻辑；需要运维重新构造 `ExchangeCore` 并配置 `lastKnownStateFromJournal(...)`。
- 未提交到磁盘的日志（缓冲区中）会丢失；`RandomAccessFile("rwd")` 只保证已 `write` 的部分落盘。
- 没有 WAL 之外的事务/幂等层；`balanceAdjustment` 的 `adjustmentsCounter` 提供重复调整保护。见 [UserProfileService.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/UserProfileService.java#L77-L107)。

---

## 9. 不确定项 / 风险

1. **回放是异步的**：`replayJournalFull` 通过 `api` 向 ring buffer 投递命令后立即返回，不等待处理完成；`startup()` 在投递完 `groupingControl(0,1)` 后即返回。若调用方在 `startup()` 返回后立刻提交新命令，正确性依赖「ring buffer 内命令顺序」与「回放命令先入队」；源码未显式 join 回放完成。
2. **`journalTimestampNs` 仅用于「是否为 0」的判断**：`replayJournalFull` 读取并忽略其具体数值，`readCommands` 也没有按时间戳截断。`InitialStateConfiguration` 注释中「到达该时间戳停止回放」的语义**未实现**（`replayJournalStep` 直接抛 `UnsupportedOperationException`）。见 [InitialStateConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/InitialStateConfiguration.java#L36-L46)、[DiskSerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java#L402-L404)。
3. **快照两阶段非原子**：ME 快照成功而 RE 快照失败时，`resultCode` 通过 `mergeToFirstFailed` 反映失败，但 ME 快照文件已落盘；再次以同一 `snapshotId` 重试会因 `CREATE_NEW` 失败。需要运维清理后重试。
4. **在消费者线程内调用 `disruptor.shutdown()` 的潜在阻塞**：异常处理器运行在消费者线程，`shutdown()` 等待所有消费者结束（含当前线程），源码未规避。
5. **`EVENTS_POOLING=false`** 时 `SharedPool` 不参与事件复用，但不影响持久化。
6. `DummySerializationProcessor` 的所有方法抛 `UnsupportedOperationException`（`replayJournalFullAndThenEnableJouraling` 除外，为空实现）；默认配置下如果误调用持久化接口会直接失败。见 [DummySerializationProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/journaling/DummySerializationProcessor.java#L12-L59)。
