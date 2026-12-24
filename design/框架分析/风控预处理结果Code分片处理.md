这里 `shardId == 0` 的核心目的，是**避免多个 RiskEngine 分片同时修改同一个&#x20;**`OrderCommand`**&#x20;的全局结果字段&#x20;**`cmd.resultCode`**，造成并发写入和结果覆盖。**

结合这段代码来看：

```
case BINARY_DATA_COMMAND:
case BINARY_DATA_QUERY:
    binaryCommandsProcessor.acceptBinaryFrame(cmd);

    // ignore return result, because it should be set by MatchingEngineRouter
    if (shardId == 0) {
        cmd.resultCode = CommandResultCode.VALID_FOR_MATCHING_ENGINE;
    }
    return false;
```

## **1. 为什么需要单独判断 shardId == 0？**

RiskEngine 是多分片架构。

例如配置了 4 个 RiskEngine 分片：

| RiskEngine   | shardId | 是否执行 acceptBinaryFrame | 是否设置 resultCode |
| ------------ | ------- | ---------------------- | --------------- |
| RiskEngine-0 | 0       | 是                      | 是               |
| RiskEngine-1 | 1       | 是                      | 否               |
| RiskEngine-2 | 2       | 是                      | 否               |
| RiskEngine-3 | 3       | 是                      | 否               |

每个分片都需要接收完整的查询数据帧，因为每个分片拥有独立的用户数据及报告查询处理能力。

但 `cmd` 是 Disruptor RingBuffer 中共享的同一个 `OrderCommand` 对象。

如果每个 RiskEngine 分片都执行：

```
cmd.resultCode = CommandResultCode.VALID_FOR_MATCHING_ENGINE;
```

就会出现多个处理线程同时写入同一个字段的问题。

虽然写入的是相同值，但这仍然属于不必要的并发写操作，也不利于明确结果字段的责任归属。

所以源码约定由 shard 0 代表 RiskEngine 集群写入这个状态。

## **2. 为什么写入的是 VALID_FOR_MATCHING_ENGINE？**

这个状态不是报告查询成功，而是表示：

**RiskEngine 已经完成自己这一阶段的处理，命令需要继续交给 MatchingEngineRouter。**

注意这里的代码注释：

```
// ignore return result, because it should be set by MatchingEngineRouter
```

RiskEngine 虽然调用了：

```
binaryCommandsProcessor.acceptBinaryFrame(cmd);
```

但不使用它的返回值。

原因是：

- RiskEngine 负责执行自己的报告查询，并追加自己的报告结果事件。
- MatchingEngineRouter 负责继续执行查询，并设置最终的 `cmd.resultCode`。

MatchingEngineRouter 中对应代码：

```
final CommandResultCode resultCode =
        binaryCommandsProcessor.acceptBinaryFrame(cmd);

if (shardId == 0) {
    cmd.resultCode = resultCode;
}
```

这里同样只有 shard 0 写入结果。

## **3. 为什么两个引擎都使用 shardId == 0？**

因为 RiskEngine 和 MatchingEngineRouter 是两组独立的分片处理器。

例如：

**RiskEngine 分片**

**RE-0**

写 resultCode

RE-1

RE-2

RE-3

**MatchingEngine 分片**

**ME-0**

写 resultCode

ME-1

ME-2

ME-3

这里的两个 shard 0 并不是同一个处理器，而是各自分片组的第一个处理器。

RiskEngine 的 shard 0 写入 `VALID_FOR_MATCHING_ENGINE`，MatchingEngineRouter 的 shard 0 写入 `acceptBinaryFrame()` 的返回值。

这形成了一个阶段性的结果责任划分。

## **4. 为什么不是每个分片分别返回结果？**

因为报告查询最终需要聚合所有分片的结果。

每个分片的报告数据已经通过：

```
eventsHelper.createBinaryEventsChain(
    cmd.timestamp,
    section,
    bytes);
```

追加到当前命令的事件链中。

最终由 `ExchangeApi.processReport()`：

```
query.createResult(
    OrderBookEventsHelper.deserializeEvents(cmd)
        .values()
        .parallelStream()
        .map(Wire::bytes));
```

统一收集结果。

所以这里存在两类不同的数据：

- `cmd.resultCode`：整个命令处理阶段的状态，不是每个分片的独立报告结果。
- `matcherEvent`：各个分片实际返回的报告数据。

**不要把 shard 0 设置 resultCode 理解为只有 shard 0 执行报告查询。所有分片都会执行，只有 shard 0 负责写这个共享状态字段。**

## **5. 一个值得进一步关注的细节**

这里的设计依赖 Disruptor 的处理器依赖关系和执行顺序。

RiskEngine shard 0 写入 `VALID_FOR_MATCHING_ENGINE`，MatchingEngineRouter shard 0 随后写入最终结果。

因此，必须保证两个阶段的处理顺序正确，避免后一个阶段的结果被前一个阶段覆盖。

另外，`acceptBinaryFrame()` 在最后一帧时可能返回 `SUCCESS`，在非最后一帧时返回 `ACCEPTED`。这两个状态代表的是当前分片的数据接收进度，而不是最终报告内容的完整性。

**总结：**`shardId == 0`**&#x20;是分片组级别的单写者约定。所有分片参与业务处理，但每组只让一个分片负责修改共享的&#x20;**`cmd.resultCode`**，从而避免无意义的并发写入，并明确阶段结果的写入责任。**