# **Exchange Core 中 Snapshot 和 Journal 的问题，以及生产化改造方案**

结合前面分析的 `ExchangeApi#submitPersistCommandAsync`、`DiskSerializationProcessor#storeData`、`writeToJournal`、`replayJournalFullAndThenEnableJournaling`，我认为当前实现已经具备了一个交易引擎持久化方案的基本骨架：

- **Snapshot**：保存 MatchingEngine 和 RiskEngine 各分片的内存状态。
- **Journal**：记录可重放的状态变更命令。
- **Recovery**：加载 Snapshot，再重放后续 Journal，恢复引擎状态。

但需要明确：**具备 Snapshot + Journal，不等于已经具备生产级的持久化与灾难恢复能力。**

当前实现更接近一个单机、单进程、依赖本地文件系统的状态恢复机制。用于生产环境时，主要风险集中在一致性边界、持久化可靠性、恢复校验、故障恢复和可观测性几个方面。

我把问题分为两部分：先分析当前实现的风险，再给出可落地的生产化架构。

## **一、当前实现存在的主要问题**

### **1. Snapshot 缺少跨引擎、跨分片的原子提交**

这是我认为当前实现最需要优先解决的问题。

当前一次 Snapshot 不是一个文件，而是一组文件：

```
exchange_snapshot_100_ME0.ecs
exchange_snapshot_100_ME1.ecs
exchange_snapshot_100_RE0.ecs
exchange_snapshot_100_RE1.ecs
```

其中：

- `ME` 保存订单簿和撮合相关状态。
- `RE` 保存用户、余额、持仓、品种规格和风控相关状态。
- 每个 shard 独立执行 `storeData()`。
- `submitPersistCommandAsync()` 等待两类命令的结果，再合并返回。

问题在于：**多个文件分别写成功，不代表整个 Snapshot 作为一个整体成功。**

例如：

| 模块 | Shard | 持久化结果 |
| -- | ----- | ----- |
| ME | 0     | 成功    |
| ME | 1     | 成功    |
| RE | 0     | 成功    |
| RE | 1     | 失败    |

这时磁盘上已经存在部分 Snapshot 文件，但整体 Snapshot 不完整。

更重要的是，`PERSIST_STATE_RISK` 在 Journal 侧负责注册 Snapshot 元信息、切换 Journal 基准。如果这个过程与所有 Snapshot 文件的成功状态没有形成统一的提交协议，就可能出现：

- Snapshot 元信息已经注册，但部分文件不存在。
- 文件存在，但 Snapshot 没有被正式提交。
- 恢复程序选择了一个不完整的 Snapshot。
- 运维人员误把文件存在当成 Snapshot 完整。

当前恢复时会按 module 和 shard 检查文件，因此缺失文件有机会被发现；但这不等于具备完整的原子提交机制。

**生产化改造：引入 Snapshot Manifest（快照清单）和两阶段提交。**

建议增加：

```
snapshot-100/
    ME0.ecs
    ME1.ecs
    RE0.ecs
    RE1.ecs
    manifest.json
```

Manifest 至少记录：

```
{
  "snapshotId": 100,
  "baseSequence": 12345678,
  "timestamp": 1798000000000,
  "topologyVersion": 1,
  "formatVersion": 1,
  "modules": [
    {
      "module": "ME",
      "shardId": 0,
      "file": "ME0.ecs",
      "size": 123456,
      "checksum": "..."
    },
    {
      "module": "RE",
      "shardId": 0,
      "file": "RE0.ecs",
      "size": 123456,
      "checksum": "..."
    }
  ],
  "status": "COMMITTED"
}
```

提交流程：

```
              创建 Snapshot
                    |
                    v
             PREPARING 状态
                    |
          +---------+---------+
          |                   |
          v                   v
      ME Shards           RE Shards
          |                   |
          v                   v
       写入文件              写入文件
          |                   |
          +---------+---------+
                    |
                    v
          校验所有分片文件
          文件大小 / Checksum
                    |
                    v
          生成 COMMITTED Manifest
                    |
                    v
           原子发布 Snapshot
                    |
                    v
          更新 Snapshot 元信息
                    |
                    v
          切换 Journal 基准
```

只有全部分片完成、文件校验通过后，才能将 Snapshot 标记为 `COMMITTED`。

这里需要特别注意：不能仅依赖 `PERSIST_STATE_RISK` 作为 Snapshot 的提交标志。它可以继续承担 Journal 切换边界的作用，但必须有一个明确的协调机制，确认所有 ME、RE 分片的持久化结果。

### **2. Snapshot 和 Journal 的一致性边界不够明确**

当前通过两条连续命令建立持久化边界：

```
PERSIST_STATE_MATCHING
          |
          v
PERSIST_STATE_RISK
```

MatchingEngine 保存订单簿，RiskEngine 保存账户和风控状态。

随后 `writeToJournal()` 在处理 `PERSIST_STATE_RISK` 时：

```
registerNextSnapshot(
    cmd.orderId,
    baseSeq + dSeq,
    cmd.timestamp);

baseSnapshotId = cmd.orderId;
filesCounter = 0;

flushBufferSync(true, cmd.timestamp);
```

这段逻辑承担了非常重要的职责：

1. 注册新 Snapshot。
2. 更新 Journal 的 Snapshot 基准。
3. 刷新当前 Journal Buffer。
4. 切换到新的 Journal 文件序列。

但这里有一个需要特别关注的事实：

**Journal Handler 与引擎处理链路是并行的，并不是等所有 Snapshot 文件写入成功之后才执行 Journal 切换。**

因此，当前机制存在一个需要通过协调协议解决的问题：

- Journal 侧认为 Snapshot 边界已经发生。
- 但某个引擎 shard 的 Snapshot 可能仍然失败。
- 甚至可能出现 Journal 已切换，而 Snapshot 尚未整体提交的情况。

此外，MatchingEngine 和 RiskEngine 虽然通过连续命令建立了逻辑顺序，但物理文件写入并不构成跨模块的事务。

生产环境应当把以下三个概念分开：

| 概念               | 含义                         |
| ---------------- | -------------------------- |
| Snapshot Capture | 各引擎捕获某个逻辑序列位置的状态           |
| Snapshot Commit  | 所有分片文件完成持久化并经过校验           |
| Journal Cutover  | Journal 确认新 Snapshot 的日志起点 |

建议使用明确的 `snapshotEpoch` 和 `baseSequence`。

例如：

```
Snapshot 100
    baseSequence = 1000000
    status = COMMITTED

Journal 100
    sequence > 1000000

Snapshot 200
    baseSequence = 2000000
    status = COMMITTED

Journal 200
    sequence > 2000000
```

恢复时严格按照：

```
加载 Snapshot 200
        |
        v
校验所有 Snapshot 分片
        |
        v
读取 Journal 200
        |
        v
从 baseSequence + 1 开始重放
```

而不是简单地根据目录中最新的文件名选择快照。

### **3. Journal 的刷盘不等于持久化确认**

当前 Journal 采用：

```
Command
   |
   v
Journal Buffer
   |
   v
LZ4 Compression
   |
   v
File Output
```

优点是：

- 自定义紧凑二进制格式。
- 批量写入。
- 支持 LZ4 压缩。
- 减少频繁磁盘 I/O。

但是需要区分几个不同层次：

| 层次                    | 意义                  |
| --------------------- | ------------------- |
| 写入内存 Buffer           | 数据只在进程内存中           |
| 写入 OS Page Cache      | 数据进入操作系统缓存          |
| 文件 Flush              | 将用户态缓冲数据提交给底层流      |
| `fsync` / `fdatasync` | 请求操作系统将文件数据持久化到存储设备 |
| 远端副本确认                | 数据已经在其他故障域具备可恢复副本   |

当前源码中的 `flushBufferSync()` 和 `OutputStream.flush()`，不能直接等价于 `fsync`。

因此，必须进一步确认底层文件写入路径是否调用了 `FileChannel.force()` 或等价的持久化操作。

如果没有，那么可能发生：

```
命令写入 Journal Buffer
        |
        v
Journal 文件写入成功
        |
        v
API 返回成功
        |
        v
机器突然掉电
        |
        v
部分数据仍未真正落盘
```

生产化改造建议：

- 使用 `FileChannel.force(false)` 或经过验证的等价机制。
- 使用 Group Commit，避免每条命令都单独 `fsync`。
- 明确 Journal 的持久化确认语义。
- 为每个 Journal Segment 增加完整性校验。

这里需要强调：**不能为了降低延迟而把“写入内存”当成“持久化成功”。**

### **4. Journal 缺少足够强的完整性与损坏检测机制**

当前 Journal 是自定义二进制格式，包含：

- Command Type
- Sequence
- Timestamp
- Service Flags
- Events Group
- 对应命令的 Payload

它能够重放业务命令，但生产环境还需要处理磁盘损坏、部分写入、文件截断和数据篡改等问题。

例如：

```
Journal Segment
+----------------------+
| Header               |
+----------------------+
| Record 1             |
+----------------------+
| Record 2             |
+----------------------+
| Record 3             |
+----------------------+
| Partial Record 4     |
+----------------------+
```

如果机器在 Record 4 写入过程中崩溃，恢复时必须准确判断：

- 前面哪些记录完整？
- 最后一条记录是否完整？
- 是否存在数据损坏？
- 是否可以安全地从最后一个完整记录继续？

建议 Journal 采用明确的 Record Framing：

```
+-----------------------+
| Magic                 |
+-----------------------+
| Format Version        |
+-----------------------+
| Record Length         |
+-----------------------+
| Sequence              |
+-----------------------+
| Command Type          |
+-----------------------+
| Payload               |
+-----------------------+
| CRC32C / Checksum     |
+-----------------------+
```

Segment 级别还应增加：

- Segment Header。
- 起始和结束 Sequence。
- 文件长度。
- Segment Checksum。
- Snapshot ID。
- 格式版本。

恢复时：

1. 检查 Segment Header。
2. 检查记录长度。
3. 校验 Checksum。
4. 检查 Sequence 连续性。
5. 识别末尾不完整记录。
6. 对中间损坏、Sequence 缺失等情况拒绝静默恢复。

对于最后一条不完整记录，可以在有明确边界证明的前提下截断到最后一条完整记录；对于中间损坏，不能直接跳过，否则会造成交易状态不一致。

### **5. Journal Replay 的失败处理不够严格**

当前恢复流程是：

```
加载 Snapshot
      |
      v
启动 Disruptor
      |
      v
Replay Journal
      |
      v
重新启用 Grouping
      |
      v
enableJournaling(lastSeq)
```

Replay 的重要特点是：**它不是直接修改内存状态，而是重新提交历史命令，让命令经过正常的 Disruptor 处理链路。**

这是合理的设计，因为可以复用原来的业务处理逻辑。

但当前有几个生产风险：

**第一，Sequence Gap 处理。**

此前源码分析发现，Sequence Gap 目前是 WARN，而不是立即终止恢复。

这对生产环境来说过于宽松。

假设：

```
1001
1002
1003
1005
1006
```

缺失 1004，恢复程序如果继续运行，可能得到一个缺少状态变更的引擎。

正确策略：

- 对必须连续的 Journal Sequence，发现 Gap 就停止恢复。
- 对重复记录，依据协议判断是否允许。
- 对非法顺序、错误 Snapshot ID，停止恢复。
- 不允许以 WARN 代替一致性校验。

**第二，Replay 缺少完善的恢复进度与检查点。**

建议记录：

```
snapshotId
snapshotBaseSequence
journalStartSequence
journalLastSequence
replayCurrentSequence
replayCompletedSequence
```

这样可以知道：

- 从哪个 Snapshot 开始。
- 当前重放到哪里。
- 还剩多少 Journal。
- 恢复是否完成。

**第三，Replay 速度与 RTO。**

如果 Snapshot 距离当前状态过远，Journal 数量可能非常庞大。

例如：

```
Snapshot Sequence = 1,000,000
Latest Sequence   = 9,000,000
```

恢复需要重放 800 万条命令。

即使每条命令平均只需要几十微秒，累计时间也可能达到分钟甚至更长，复杂命令和磁盘 I/O 还会进一步增加时间。

因此需要定期 Snapshot，并测量实际 Replay TPS，而不能只看 Journal 文件大小。

### **6. Snapshot 恢复存在版本兼容性问题**

当前恢复逻辑会检查：

```
if (shardId != bytesIn.readInt()) {
    throw ...
}

if (shardMask != bytesIn.readLong()) {
    throw ...
}
```

这可以避免不同分片拓扑直接加载同一份状态。

但生产环境还需要考虑：

- 程序升级。
- Java 类结构变化。
- 序列化字段变化。
- Command Type 变化。
- Journal Payload 编码变化。
- 订单簿数据结构变化。
- 风控模型变化。

例如：

```
版本 V1 Snapshot
        |
        v
版本 V2 程序启动
        |
        v
直接反序列化
        |
        v
字段含义或结构发生变化
        |
        v
恢复失败或恢复出错误状态
```

建议在 Snapshot 和 Journal 中都引入：

```
engineVersion
snapshotFormatVersion
journalFormatVersion
schemaVersion
topologyVersion
```

升级时明确支持矩阵：

| 场景      | 策略        |
| ------- | --------- |
| 同版本恢复   | 直接恢复      |
| 兼容版本升级  | 使用兼容读取器   |
| 不兼容版本升级 | 执行迁移工具    |
| 分片数量变化  | 执行专门的数据迁移 |
| 未知版本    | 拒绝启动      |

尤其是分片数量发生变化，不能仅通过修改 `numShards` 来完成恢复。

### **7. 缺少独立故障域的备份与灾难恢复能力**

当前 `DiskSerializationProcessor` 主要解决的是本地文件持久化。

但生产环境中，本地磁盘并不可靠：

- 磁盘故障。
- 主机故障。
- 文件系统损坏。
- 机房故障。
- 误删除。
- 文件被覆盖或篡改。

如果 Snapshot 和 Journal 都在同一台机器、同一个磁盘上，那么机器损坏后，可能同时失去恢复所需的全部数据。

建议：

- Snapshot 异步备份到对象存储。
- Journal 持续复制到独立故障域。
- 备份保留多个 Snapshot 版本。
- 对关键数据进行加密和访问控制。
- 定期执行备份恢复演练。
- 对备份文件执行周期性完整性检查。

**本地 Snapshot + 本地 Journal 解决进程重启问题，不等于解决主机或机房级灾难恢复问题。**

## **二、生产环境建议采用的整体架构**

我建议保留 Exchange Core 当前的核心思路：引擎内存状态 + Snapshot + Journal Replay，不要轻易改变撮合主链路。

但需要在持久化层增加一套独立的协调与可靠性机制。

### **1. 推荐架构**

**Exchange Core**

GroupingProcessor → RiskEngine → MatchingEngineRouter → RiskEngine

**Snapshot Manager**

协调各引擎分片快照、校验、Manifest 提交

**Journal Manager**

顺序追加、Group Commit、Checksum、Segment 管理

**Durability Layer**

本地持久化

低延迟

本地 WAL / Snapshot 文件、fsync、原子文件发布

远端持久化

容灾

Journal 复制、对象存储 Snapshot、独立故障域

**Recovery Manager**

Manifest 校验 → Snapshot 加载 → Journal 校验与重放 → 状态核验 → 对外服务

这里的核心原则是：

- Snapshot Manager 负责整个 Snapshot 的生命周期。
- Journal Manager 负责日志的持久化和生命周期。
- Recovery Manager 负责恢复决策和恢复校验。
- 引擎只负责提供状态序列化、反序列化和正常命令处理。

不要让 MatchingEngineRouter 或 RiskEngine 自己承担整个快照提交协议。

### **2. 明确持久化确认语义**

生产环境必须先定义：一笔订单什么时候算真正提交成功？

建议把确认过程分成三个层次：

| 阶段       | 含义              | 能否对外确认 |
| -------- | --------------- | ------ |
| Accepted | 命令进入引擎处理流程      | 否      |
| Applied  | 引擎完成对应业务状态变更    | 视业务而定  |
| Durable  | 对应命令已达到约定的持久化级别 | 可以     |

如果采用主备架构，还可以进一步细分：

```
命令进入主节点
      |
      v
主节点执行命令
      |
      v
写入本地 Journal
      |
      v
本地持久化确认
      |
      v
复制到备节点
      |
      v
备节点持久化确认
      |
      v
向客户端返回成功
```

这里需要注意一个关键点：

当前 Exchange Core 的 `ResultsHandler` 显式依赖 MatchingEngine handlers 和 Journal Handler，但并没有显式依赖 RiskEngine R2。

因此，不能仅凭 `submitCommandAsync()` 返回，就假定 R2 的全部处理已经完成。

生产化时应该重新定义业务完成条件，并明确以下要求：

1. 撮合处理是否完成？
2. 成交后的资金和持仓结算是否完成？
3. Journal 是否达到持久化要求？
4. 备节点是否已经持久化？
5. 对外返回的成功究竟代表什么？

对于交易所订单，尤其不能将“命令已进入 RingBuffer”当成“订单已经可靠提交”。

**建议将 API 响应和持久化确认语义明确区分，并以业务实际需要定义同步确认点。**

### **3. 采用 Group Commit，平衡吞吐与可靠性**

逐条 `fsync` 对高 TPS 交易系统的性能影响较大，因此建议采用 Group Commit。

例如：

```
命令 A ─┐
命令 B ─┤
命令 C ─┼──> Journal Buffer
命令 D ─┤
命令 E ─┘
             |
             v
       批量写入文件
             |
             v
           fsync
             |
             v
       确认整个批次
```

可以使用两个触发条件：

- 批次大小达到阈值。
- 最早一条未确认命令等待时间达到阈值。

例如：

| 参数                | 示例初始值      |
| ----------------- | ---------- |
| Group Commit 最大批次 | 1–4 MB     |
| 最大等待时间            | 1–5 ms     |
| 本地持久化             | 每批次一次      |
| 远端复制              | 独立批次或流水线复制 |

这些只是压测起点，不是生产标准值。

需要根据业务延迟目标、磁盘性能、网络 RTT 和 TPS 调整。

如果要求 RPO=0，就必须明确：成功响应之前，命令至少已经进入一个能够在主节点故障后保留数据的可靠持久化域。单纯本地 `fsync` 无法解决整机或磁盘故障。

### **4. 主备复制与单主写入**

如果交易引擎需要高可用，建议采用：

```
                 Client
                   |
                   v
              Active Node
                   |
           +-------+-------+
           |               |
           v               v
       Engine          Journal WAL
                           |
                           v
                     Replication
                           |
                           v
                      Standby Node
                           |
                           v
                    Durable Journal
```

核心要求：

- 任意时刻只有一个 Active 节点能够接收并执行交易命令。
- Standby 按相同顺序复制并重放 Journal。
- 只有达到约定复制确认条件，主节点才能对外确认成功。
- 主节点故障后，必须经过选主和 Fencing，避免双主。
- Standby 必须能从已提交 Snapshot 和连续 Journal 恢复。

如果采用共识协议或者具备法定多数确认的复制机制，可以进一步解决主节点切换时的提交安全问题。

但要注意，**不能只复制 Snapshot 文件，而不复制 Snapshot 之后的 Journal。** 否则备节点可能拿到一份旧状态，却没有恢复到最新状态所需的命令。

## **三、Snapshot 和 Journal 的具体改造清单**

| 组件             | 当前实现的主要风险                | 生产化改造                         |
| -------------- | ------------------------ | ----------------------------- |
| Snapshot 生成    | 各模块、各分片独立写文件             | Snapshot Manager 统一协调         |
| Snapshot 提交    | 缺少明确的整体原子提交              | Manifest + COMMITTED 状态       |
| Snapshot 文件    | 缺少统一完整性校验                | 文件长度、Checksum                 |
| Snapshot 边界    | ME、RE 与 Journal 切换需要协调   | 统一 snapshotEpoch、baseSequence |
| Journal 写入     | Buffer 和文件 Flush 不等于可靠落盘 | Group Commit + fsync          |
| Journal 格式     | 需要处理截断和损坏                | Framing + CRC32C              |
| Journal 顺序     | Sequence Gap 不能只 WARN    | 连续性校验，异常停止                    |
| Journal Replay | 缺少充分的恢复校验和进度管理           | Replay Checkpoint + 状态校验      |
| 版本兼容           | 依赖当前序列化结构                | Format Version + Migration    |
| 文件管理           | 需要防止误删和不完整归档             | Segment 生命周期管理                |
| 容灾             | 本地文件不能应对主机故障             | 异地复制和备份                       |
| 高可用            | 本地 Journal 不是主备复制        | Standby + Fencing             |

## **四、还有三个容易忽略的生产问题**

### **1. Journal 失败后，交易引擎必须具备 Fail-stop 能力**

这是生产环境非常重要的保护机制。

假设 Journal Handler 写入失败：

```
订单命令
   |
   +------> MatchingEngine ------> 成功
   |
   +------> RiskEngine ----------> 成功
   |
   +------> Journal Handler -----> 失败
```

此时不能让引擎继续无限制接收新订单。

否则就会出现：

- 内存状态继续变化。
- Journal 不再完整。
- Snapshot 之前的恢复链路失效。
- 进程重启后无法恢复到最后的内存状态。

建议：

1. Journal 写入失败，立即触发持久化故障告警。
2. 禁止继续接收新的交易命令。
3. 根据当前命令的执行状态决定是否进入只读、暂停或故障状态。
4. 通过恢复 Snapshot 和 Journal 重新建立可信状态。
5. 未确认的客户端请求通过业务幂等机制处理。

尤其要注意：不能简单地把 Journal 故障转换成一个普通 `CommandResultCode`，然后继续运行。

**持久化失败应该成为引擎级别的健康状态，而不只是某一笔订单的执行失败。**

### **2. Replay 必须保证业务确定性**

当前 Replay 的方式是重新提交命令，经过正常的业务处理链路。

这要求重放时的输入与原执行环境具有一致性。

例如：

- 交易品种配置。
- 手续费配置。
- 风控配置。
- 价格输入。
- 用户资金调整。
- 外部行情和其他影响撮合结果的输入。
- 业务使用的时间戳。

如果某个业务处理依赖实时外部服务，而不是 Journal 中记录的输入，那么重放可能得到不同结果。

生产化建议：

- 将影响状态变化的外部输入转换为可持久化命令。
- Journal 记录足够的执行上下文。
- 对非确定性逻辑使用明确的输入快照。
- 外部副作用使用 Outbox、幂等键和独立的执行状态管理。
- Replay 阶段禁止直接重复触发真实的外部资金划转、通知等副作用。

例如，链上提币不能因为 Journal Replay 而再次广播交易。应该恢复的是提币业务状态，再由具有幂等保证的外部执行系统决定是否需要继续执行。

### **3. 必须建立恢复后的状态校验机制**

Snapshot 加 Journal Replay 成功，只能证明程序执行到了恢复结束，不代表恢复后的交易状态一定正确。

建议在恢复完成后执行多层校验：

| 校验项                  | 目的                         |
| -------------------- | -------------------------- |
| Journal Sequence     | 确认日志连续且没有遗漏                |
| Snapshot Manifest    | 确认所有模块、分片完整                |
| OrderBook            | 校验订单数量、价格档位、订单状态           |
| UserProfile          | 校验账户余额、冻结金额                |
| Positions            | 校验持仓数量和相关风控字段              |
| Symbol Configuration | 校验交易品种配置                   |
| Risk State           | 校验风控相关状态                   |
| Engine Topology      | 校验 shardId、shardMask 和拓扑版本 |

还可以增加周期性的业务级校验：

```
订单簿剩余数量
        |
        v
用户冻结资金
        |
        v
订单与资金关联关系
        |
        v
成交记录与账户变化
        |
        v
资金和持仓一致性
```

这些校验应当区分启动时强校验和运行期间的异步校验，避免把大规模全量扫描放进交易启动关键路径。

## **五、建议的实施优先级**

我不建议一开始就大规模重构 Exchange Core 的 Disruptor 处理链路。更合理的方式是先加固持久化层，再逐步建设主备高可用。

**P0：数据安全**

最高优先级

- Snapshot Manifest 和原子提交。
- ME、RE、Journal 的统一 Sequence 边界。
- Journal fsync 和持久化确认语义。
- Journal Checksum、Sequence Gap 强校验。
- 持久化失败时 Fail-stop。

  **P1：恢复可靠性**

  第二优先级
- Snapshot / Journal 版本管理。
- Replay Checkpoint 和进度管理。
- 恢复后的状态一致性校验。
- Snapshot 定期生成和 Journal 自动清理。
- 恢复失败时自动选择上一个有效 Snapshot。

  **P2：高可用和容灾**

  第三优先级
- Journal 实时复制到 Standby。
- 主备切换、选主和 Fencing。
- Snapshot 异地备份。
- RPO / RTO 指标和故障演练。

  **P3：性能与运维**

  持续优化
- Group Commit。
- Journal 压缩与文件滚动优化。
- Snapshot 增量化评估。
- Replay 性能优化。
- 持久化延迟、积压量、磁盘空间和恢复时间监控。

## **六、生产环境需要明确的 RPO 和 RTO**

不能只说“支持故障恢复”，而要有明确的目标。

- **RPO（Recovery Point Objective）**：故障后允许丢失多少已确认数据。
- **RTO（Recovery Time Objective）**：故障后允许多长时间恢复服务。

对于交易所核心撮合引擎，我建议把目标定义成：

| 指标             | 建议目标               |
| -------------- | ------------------ |
| 已确认订单的 RPO     | 0                  |
| 主机故障恢复         | 不丢失已确认交易           |
| 进程崩溃恢复         | Snapshot + Journal |
| 主备切换 RTO       | 30 秒以内作为目标         |
| Snapshot 恢复    | 根据数据规模压测确定         |
| Journal Replay | 根据积压量和实际重放 TPS 确定  |

RPO=0 的前提是：已确认的数据已经进入故障后仍然可用的持久化域。仅仅本地 `fsync` 不能保证主机或磁盘故障下的 RPO=0。

RTO 也不能只通过理论估算，需要使用生产规模数据进行故障恢复压测。

## **七、最终总结：当前实现与生产级实现的区别**

**当前 Exchange Core**

- ME、RE 分别进行 Snapshot。
- Journal 记录可重放的状态变更命令。
- Snapshot + Journal Replay 恢复内存状态。
- 通过 Snapshot ID 和 Sequence 管理日志边界。
- 主要解决单进程重启后的状态恢复。

**生产级 Exchange Core**

- Snapshot 有完整性校验和原子提交协议。
- Snapshot、Journal 和业务处理有统一的持久化确认语义。
- Journal 有可靠刷盘、复制、校验和故障处理。
- Replay 有严格的连续性检查和确定性保障。
- 主备之间有一致的日志复制、选主和 Fencing。
- 具备可验证的 RPO、RTO 和灾难恢复能力。

我认为最关键的是下面五点：

1. **Snapshot 必须整体提交。** 不能因为 ME、RE 的文件分别写成功，就认为整个快照成功。
2. **Snapshot 和 Journal 必须有统一的 Sequence 边界。** 保证恢复时不会丢命令、重复执行或加载不一致状态。
3. **Journal 必须真正可靠落盘。** `flush()` 不等于 `fsync()`，本地持久化也不等于异地容灾。
4. **Replay 必须严格校验。** Sequence Gap、数据损坏、版本不兼容不能静默放过。
5. **生产高可用需要主备复制和 Fencing。** Snapshot + Journal 本身不是高可用系统。

**我的最终判断：Exchange Core 当前的 Snapshot + Journal 设计方向是正确的，适合学习和构建单机交易引擎的持久化能力；但如果要承载真实交易资金，优先要补齐 Snapshot 原子提交、Journal 持久化确认、严格恢复校验和主备复制。**

还有一个架构层面的判断值得保留：不要把 Snapshot、Journal 和业务 Ledger 混为一谈。Snapshot + Journal 是撮合引擎的状态恢复机制；Ledger 是资金变化的业务事实记录。两者应当能够通过订单、成交和业务流水建立核对关系，但不能互相替代。

这也是从一个高性能撮合引擎走向真正生产级交易系统时，非常重要的边界。