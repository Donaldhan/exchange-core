`DiskSerializationProcessor#DiskSerializationProcessor` 的核心职责是：**根据交易所初始化配置和磁盘序列化配置，初始化 Snapshot / Journal 的磁盘存储上下文、日志缓冲区和 LZ4 压缩组件，为后续状态持久化、Journal 写入及故障恢复做准备。**

它本身并不负责执行 Snapshot 保存、Journal 写入或 Journal Replay。它主要完成这些操作所需的资源和初始状态准备。

本次直接以你的仓库 `Donaldhan/exchange-core` 的 `master` 分支源码为准：

[DiskSerializationProcessor.java](https://github.com/Donaldhan/exchange-core/blob/master/src/main/java/exchange/core2/core/processors/journaling/DiskSerializationProcessor.java?utm_source=chatgpt.com)

## **一、构造函数源码**

```
public DiskSerializationProcessor(
        ExchangeConfiguration exchangeConfig,
        DiskSerializationProcessorConfiguration diskConfig) {

    final InitialStateConfiguration initStateCfg =
            exchangeConfig.getInitStateCfg();

    this.exchangeId = initStateCfg.getExchangeId();
    this.folder = Paths.get(diskConfig.getStorageFolder());
    this.baseSnapshotId = initStateCfg.getSnapshotId();
    this.baseSeq = initStateCfg.getSnapshotBaseSeq();

    final PerformanceConfiguration perfCfg =
            exchangeConfig.getPerformanceCfg();

    this.lastJournalDescriptor = null;

    this.lastSnapshotDescriptor =
            SnapshotDescriptor.createEmpty(
                    perfCfg.getMatchingEnginesNum(),
                    perfCfg.getRiskEnginesNum());

    final int journalBufferSize =
            diskConfig.getJournalBufferSize();

    this.journalFileMaxSize =
            diskConfig.getJournalFileMaxSize() - journalBufferSize;

    this.journalBufferFlushTrigger =
            journalBufferSize - MAX_COMMAND_SIZE_BYTES;

    this.journalBatchCompressThreshold =
            diskConfig.getJournalBatchCompressThreshold();

    this.journalWriteBuffer =
            ByteBuffer.allocateDirect(journalBufferSize);

    this.lz4CompressorJournal =
            diskConfig.getJournalLz4CompressorFactory().get();

    this.lz4CompressorSnapshot =
            diskConfig.getSnapshotLz4CompressorFactory().get();

    final int maxCompressedBlockLength =
            lz4CompressorJournal.maxCompressedLength(journalBufferSize);

    this.lz4WriteBuffer =
            ByteBuffer.allocate(maxCompressedBlockLength);
}
```

整个构造函数可以拆成六个部分：

1. 初始化交易所和 Snapshot 恢复上下文。
2. 初始化 Snapshot / Journal 描述信息。
3. 初始化 Journal 文件滚动参数。
4. 初始化 Journal 写入缓冲区。
5. 初始化 Journal 和 Snapshot 压缩器。
6. 初始化 Journal 压缩缓冲区。

## **二、初始化交易所和 Snapshot 恢复上下文**

```
final InitialStateConfiguration initStateCfg =
        exchangeConfig.getInitStateCfg();

this.exchangeId = initStateCfg.getExchangeId();
this.folder = Paths.get(diskConfig.getStorageFolder());
this.baseSnapshotId = initStateCfg.getSnapshotId();
this.baseSeq = initStateCfg.getSnapshotBaseSeq();
```

这里主要读取两组配置。

| 字段               | 来源                                      | 作用                       |
| ---------------- | --------------------------------------- | ------------------------ |
| `exchangeId`     | InitialStateConfiguration               | 交易所实例标识，用于区分不同交易所的持久化文件  |
| `folder`         | DiskSerializationProcessorConfiguration | Snapshot 和 Journal 的存储目录 |
| `baseSnapshotId` | InitialStateConfiguration               | 当前恢复基准 Snapshot ID       |
| `baseSeq`        | InitialStateConfiguration               | Snapshot 对应的基础命令序列号      |

### **1. exchangeId：交易所标识**

后续文件名都会使用 `exchangeId` 作为前缀。

例如：

```
exchangeId_snapshot_1001_...
exchangeId_journal_1001_0001.ecj
exchangeId.eca
```

这样不同交易所实例可以使用不同的文件命名空间。

### **2. folder：持久化目录**

```
this.folder = Paths.get(diskConfig.getStorageFolder());
```

将配置中的字符串转换为 `Path`。

需要注意：这里仅仅创建了一个路径对象，**没有创建磁盘目录，也没有打开文件**。

### **3. baseSnapshotId：Snapshot 恢复基准**

```
this.baseSnapshotId = initStateCfg.getSnapshotId();
```

这个字段很重要。

后续 Journal 文件的命名会包含 `baseSnapshotId`：

```
private Path resolveJournalPath(int partitionId, long snapshotId) {
    return folder.resolve(
        String.format(
            "%s_journal_%d_%04X.ecj",
            exchangeId,
            snapshotId,
            partitionId));
}
```

即 Journal 文件属于某个 Snapshot 恢复基准。

### **4. baseSeq：基础序列号**

```
this.baseSeq = initStateCfg.getSnapshotBaseSeq();
```

它用于将当前 Disruptor 的局部序列号转换为全局序列号：

```
baseSeq + dSeq
```

后续 Journal 写入时：

```
buffer.putLong(baseSeq + dSeq);
```

因此，Journal 中保存的是带有基础偏移的序列号，而不只是当前进程内的局部序列号。

**关键点：Snapshot ID 确定恢复基准，baseSeq 确定该恢复基准对应的命令序列位置。**

## **三、初始化 Snapshot 和 Journal 描述信息**

```
this.lastJournalDescriptor = null;

this.lastSnapshotDescriptor =
        SnapshotDescriptor.createEmpty(
                perfCfg.getMatchingEnginesNum(),
                perfCfg.getRiskEnginesNum());
```

这里初始化两个核心对象。

### **1. lastJournalDescriptor**

```
this.lastJournalDescriptor = null;
```

表示当前还没有注册新的 Journal 描述信息。

注意：这不意味着磁盘上不存在 Journal 文件，只代表当前处理器尚未建立本次运行期间的 Journal Descriptor 链。

### **2. lastSnapshotDescriptor**

```
SnapshotDescriptor.createEmpty(
        matchingEnginesNum,
        riskEnginesNum);
```

进入 `SnapshotDescriptor` 源码：

```
public static SnapshotDescriptor createEmpty(
        int initialNumME,
        int initialNumRE) {

    return new SnapshotDescriptor(
            0,
            0,
            0,
            null,
            initialNumME,
            initialNumRE);
}
```

初始 Snapshot Descriptor 的字段：

| 字段                   | 初始值  | 作用                  |
| -------------------- | ---- | ------------------- |
| `snapshotId`         | 0    | 表示空 Snapshot        |
| `seq`                | 0    | 初始序列号               |
| `timestampNs`        | 0    | 初始时间                |
| `prev`               | null | 没有前一个 Snapshot      |
| `numMatchingEngines` | 配置值  | MatchingEngine 实例数量 |
| `numRiskEngines`     | 配置值  | RiskEngine 实例数量     |

这里有一个值得关注的设计：

```
private final NavigableMap<Long, JournalDescriptor> journals =
        new TreeMap<>();
```

`SnapshotDescriptor` 内部维护了 Journal 映射关系：

```
SnapshotDescriptor
       |
       +---- JournalDescriptor 1
       |
       +---- JournalDescriptor 2
       |
       +---- JournalDescriptor 3
```

其映射关系是：

```
startingSeq -> JournalDescriptor
```

而 `JournalDescriptor` 内部保存：

```
private final long timestampNs;
private final long seqFirst;
private long seqLast = -1;

private final SnapshotDescriptor baseSnapshot;

private final JournalDescriptor prev;
private JournalDescriptor next;
```

因此，整个设计是通过 Snapshot 和 Journal Descriptor 建立恢复关系。

**Snapshot / Journal 关系**

**Snapshot 1001**

某个时刻的完整状态

**Journal 1**

从 Snapshot 基准之后开始记录命令

**Journal 2**

**Journal 3**

**关键点：** Snapshot Descriptor 不仅描述 Snapshot 自身，还承担关联其后 Journal 文件的职责。

## **四、初始化 Journal 文件滚动参数**

```
final int journalBufferSize =
        diskConfig.getJournalBufferSize();

this.journalFileMaxSize =
        diskConfig.getJournalFileMaxSize() - journalBufferSize;

this.journalBufferFlushTrigger =
        journalBufferSize - MAX_COMMAND_SIZE_BYTES;

this.journalBatchCompressThreshold =
        diskConfig.getJournalBatchCompressThreshold();
```

这里涉及三个重要参数。

### **1. journalBufferSize**

Journal 写入缓冲区大小。

默认配置：

```
.journalBufferSize(256 * 1024)
```

即：

默认 256 KB

Journal 不会每处理一条命令就立即执行磁盘写入，而是先写入内存缓冲区。

这样可以减少磁盘 I/O 次数。

### **2. journalFileMaxSize**

```
this.journalFileMaxSize =
        diskConfig.getJournalFileMaxSize() - journalBufferSize;
```

这里不是直接使用配置的最大文件大小，而是预留一个 Journal Buffer 的空间。

默认配置：

```
.journalFileMaxSize(4000 * ONE_MEGABYTE)
```

也就是 4000 MB。

因此：

\\[ journalFileMaxSize=4000MB-256KB \\]

为什么要减去一个 Buffer？

因为 Journal 是批量写入的。

假设当前文件已经写入 3999.9 MB，下一批缓冲区数据可能导致文件超过配置的最大值。

提前预留一个 Buffer 的空间，可以降低文件大小超出目标上限的风险。

### **3. journalBufferFlushTrigger**

```
this.journalBufferFlushTrigger =
        journalBufferSize - MAX_COMMAND_SIZE_BYTES;
```

源码定义：

```
private static final int MAX_COMMAND_SIZE_BYTES = 256;
```

默认情况下：

\\[ 256KB-256B \\]

为什么不是等 Buffer 完全写满才触发 Flush？

因为每条命令的序列化长度不同，不能只考虑当前命令写入之前的剩余空间。

预留 256 Bytes 的空间，是为了避免当前命令写入时发生 Buffer 溢出。

后续 `writeToJournal()` 中：

```
if (eob || buffer.position() >= journalBufferFlushTrigger) {
    flushBufferSync(false, cmd.timestamp);
}
```

满足任意一个条件就执行 Flush：

- 当前命令是批次结束命令。
- Journal Buffer 达到 Flush 阈值。

这里的 `eob` 就是 End Of Batch。

**关键点：Journal 写入采用批量缓冲，而不是每条命令都直接写磁盘。**

## **五、初始化 Journal 写入缓冲区**

```
this.journalWriteBuffer =
        ByteBuffer.allocateDirect(journalBufferSize);
```

这里使用：

```
ByteBuffer.allocateDirect()
```

而不是：

```
ByteBuffer.allocate()
```

两者区别：

| 类型             | 存储位置     | 特点           |
| -------------- | -------- | ------------ |
| allocate       | JVM Heap | 受 GC 管理      |
| allocateDirect | JVM 堆外内存 | 更适合某些 I/O 场景 |

Journal 是高频写入链路，使用 DirectByteBuffer 可以减少堆内存与本地 I/O 之间的一些复制开销。

不过需要注意：

- DirectByteBuffer 不代表完全零拷贝。
- 堆外内存仍然需要管理。
- DirectByteBuffer 的释放时机也需要关注。

后续写入 Journal 时，实际就是向这个 Buffer 填充二进制数据：

```
buffer.put(cmdType.getCode());
buffer.putLong(baseSeq + dSeq);
buffer.putLong(cmd.timestamp);
buffer.putInt(cmd.serviceFlags);
buffer.putLong(cmd.eventsGroup);
```

之后再根据命令类型追加业务字段。

例如 PLACE_ORDER：

```
buffer.putLong(cmd.uid);
buffer.putInt(cmd.symbol);
buffer.putLong(cmd.orderId);
buffer.putLong(cmd.price);
buffer.putLong(cmd.reserveBidPrice);
buffer.putLong(cmd.size);
buffer.putInt(cmd.userCookie);
```

因此 Journal 不是直接序列化整个 `OrderCommand` 对象，而是**根据命令类型写入经过设计的紧凑二进制格式**。

这一点是它减少序列化开销的重要原因。

## **六、初始化 LZ4 压缩器**

```
this.lz4CompressorJournal =
        diskConfig.getJournalLz4CompressorFactory().get();

this.lz4CompressorSnapshot =
        diskConfig.getSnapshotLz4CompressorFactory().get();
```

这里分别创建两个压缩器。

| 压缩器                     | 作用对象        | 使用场景            |
| ----------------------- | ----------- | --------------- |
| `lz4CompressorJournal`  | Journal 数据  | 批量命令日志压缩        |
| `lz4CompressorSnapshot` | Snapshot 数据 | Snapshot 状态文件压缩 |

为什么需要两个独立的压缩器？

因为两种数据的特点不一样：

**Journal：**

- 高频写入。
- 数据持续增长。
- 更关注压缩耗时对交易吞吐的影响。
- 通常按批次压缩。

**Snapshot：**

- 低频写入。
- 数据规模可能较大。
- 更关注文件存储空间。
- 通过压缩流写入状态数据。

默认配置：

```
public static final Supplier<LZ4Compressor> LZ4_FAST =
        () -> LZ4Factory.fastestInstance().fastCompressor();

public static final Supplier<LZ4Compressor> LZ4_HIGH =
        () -> LZ4Factory.fastestInstance().highCompressor();
```

默认：

```
.snapshotLz4CompressorFactory(LZ4_FAST)
.journalLz4CompressorFactory(LZ4_FAST)
```

源码还明确提醒：

- Snapshot 使用 HIGH 压缩会增加压缩时间。
- Journal 使用 HIGH 压缩不推荐，因为可能对吞吐造成较大影响。

此外，类中还有：

```
private final LZ4SafeDecompressor lz4SafeDecompressor =
        LZ4Factory.fastestInstance().safeDecompressor();
```

这是解压缩组件，后续 Journal Replay 时使用。

**关键点：Journal 和 Snapshot 分别使用独立的压缩器，写入和恢复路径都需要考虑压缩性能。**

## **七、初始化 Journal 压缩缓冲区**

```
final int maxCompressedBlockLength =
        lz4CompressorJournal.maxCompressedLength(journalBufferSize);

this.lz4WriteBuffer =
        ByteBuffer.allocate(maxCompressedBlockLength);
```

这里先计算 Journal Buffer 在最坏情况下压缩后的最大空间。

然后分配一个普通堆内存 ByteBuffer。

为什么不直接使用 `journalBufferSize`？

因为压缩结果不一定比原始数据小。

例如：

```
原始数据：256 KB
压缩数据：可能大于或小于 256 KB
```

因此必须根据 LZ4 算法提供的最大压缩长度进行分配。

这里与前面的 Journal Buffer 有一个明显区别：

| Buffer               | 分配方式             | 用途                |
| -------------------- | ---------------- | ----------------- |
| `journalWriteBuffer` | DirectByteBuffer | 保存待写入的原始 Journal  |
| `lz4WriteBuffer`     | Heap ByteBuffer  | 保存压缩后的 Journal 数据 |

后续 `flushBufferSync()` 会根据批次大小决定是否使用压缩：

```
if (journalWriteBuffer.position()
        < journalBatchCompressThreshold) {

    // 不压缩，直接写入文件

} else {

    // 使用 LZ4 压缩，再写入文件
}
```

默认：

```
.journalBatchCompressThreshold(2048)
```

也就是 2 KB。

**Journal 批量写入策略**

小批次

**小于 2 KB**

原始数据直接写入 Journal 文件，避免压缩产生额外 CPU 开销。

大批次

**大于等于 2 KB**

使用 LZ4 压缩后再写入 Journal 文件，减少磁盘写入量。

这里体现了一个很重要的性能优化思想：

**不是所有数据都值得压缩。小数据直接写，大批量数据再压缩。**

## **八、构造函数结束时的状态**

执行完构造函数后，几个重要字段的状态如下：

| 字段                       | 状态             | 说明                      |
| ------------------------ | -------------- | ----------------------- |
| `exchangeId`             | 已初始化           | 交易所标识                   |
| `folder`                 | 已初始化           | 存储目录路径                  |
| `baseSnapshotId`         | 已初始化           | Snapshot 基准             |
| `baseSeq`                | 已初始化           | 基础序列号                   |
| `lastJournalDescriptor`  | null           | 尚未注册 Journal Descriptor |
| `lastSnapshotDescriptor` | Empty Snapshot | 初始化快照描述对象               |
| `journalWriteBuffer`     | 已分配            | Journal 原始写入缓冲区         |
| `lz4WriteBuffer`         | 已分配            | Journal 压缩缓冲区           |
| `lz4CompressorJournal`   | 已创建            | Journal 压缩器             |
| `lz4CompressorSnapshot`  | 已创建            | Snapshot 压缩器            |
| `raf`                    | null           | 尚未打开 Journal 文件         |
| `channel`                | null           | 尚未创建 FileChannel        |
| `filesCounter`           | 0              | Journal 文件计数器           |
| `writtenBytes`           | 0              | 当前文件累计写入字节数             |
| `enableJournalAfterSeq`  | -1             | 尚未启用 Journal 写入         |

尤其需要注意：

```
private RandomAccessFile raf;
private FileChannel channel;
```

构造函数并没有打开 Journal 文件。

真正创建文件是在：

```
private void startNewFile(final long timestampNs)
        throws IOException {
    ...
}
```

而 `startNewFile()` 是在第一次实际写入需要记录的命令时触发的。

因此：

**创建 DiskSerializationProcessor 不等于创建 Journal 文件。**

## **九、构造函数与后续方法的关系**

把构造函数与整个类的生命周期放在一起看，就比较清楚了。

| 阶段            | 方法                                          | 作用                |
| ------------- | ------------------------------------------- | ----------------- |
| 初始化           | `DiskSerializationProcessor()`              | 创建配置、缓冲区、压缩器      |
| Snapshot 保存   | `storeData()`                               | 写入模块状态文件          |
| Snapshot 加载   | `loadData()`                                | 加载模块状态            |
| Journal 启用    | `enableJournaling()`                        | 设置 Journal 生效序列   |
| Journal 写入    | `writeToJournal()`                          | 将命令编码为二进制日志       |
| Journal Flush | `flushBufferSync()`                         | 批量写入磁盘、必要时压缩      |
| 文件滚动          | `startNewFile()`                            | 创建下一个 Journal 文件  |
| Journal 恢复    | `replayJournalFull()`                       | 读取日志并重新提交命令       |
| 恢复后启用         | `replayJournalFullAndThenEnableJouraling()` | Replay 完成后继续记录新命令 |

这里有一个特别值得注意的细节。

```
private long enableJournalAfterSeq = -1;
```

Journal 默认处于未启用状态。

在后续：

```
public void enableJournaling(long afterSeq, ExchangeApi api) {
    enableJournalAfterSeq = afterSeq;
    api.groupingControl(0, 1);
}
```

才会设置启用位置。

所以，构造函数负责准备 Journal 的基础设施，真正何时开始记录命令，则由恢复流程决定。

## **十、关键点与总结**

我认为这个构造函数最值得掌握的是以下五个设计点：

**1. Snapshot 是恢复基准，Journal 是增量恢复数据。**

`baseSnapshotId` 和 `baseSeq` 建立了 Snapshot 与 Journal 的恢复位置关系。

**2. Journal 采用自定义二进制编码。**

不是直接序列化整个 `OrderCommand`，而是按命令类型写入必要字段，减少日志体积和序列化开销。

**3. Journal 使用批量缓冲。**

通过 DirectByteBuffer 累积命令，再按照批次结束或缓冲区阈值进行 Flush，减少磁盘 I/O 次数。

**4. Journal 采用有条件的 LZ4 压缩。**

小批次直接写入，大批次压缩后写入，在 CPU 开销和磁盘空间之间进行权衡。

**5. 构造和运行阶段分离。**

构造函数只初始化资源，真正的文件创建、Journal 写入、Snapshot 保存、Journal Replay 都发生在后续方法中。

### **最终总结：DiskSerializationProcessor 的定位**

**DiskSerializationProcessor**

交易核心的持久化与恢复处理器

**Snapshot：保存完整模块状态**

**Journal：记录状态变更命令**

**LZ4：压缩持久化数据**

**Replay：通过历史命令恢复状态**

它本质上实现的是：

\\[ \text{恢复状态}=\text{Snapshot}+\text{Snapshot之后的Journal} \\]

从交易所核心架构来看，Snapshot 负责降低恢复成本，Journal 负责保证 Snapshot 之后的命令变更能够重新执行。

**下一步最值得分析的是&#x20;**`DiskSerializationProcessor#writeToJournal`**&#x20;和&#x20;**`flushBufferSync`**：** 这两个方法能够完整揭示一条交易命令如何编码、批量缓冲、压缩、落盘，以及何时切换 Journal 文件。