# 阶段四：Disruptor 和 RingBuffer

> 目标：说明 Disruptor 的构建参数、处理器拓扑、Sequence/Barrier 的用法、自定义等待策略，以及由此形成的线程模型与并发安全边界。
> 结论均给出源码位置；涉及 Disruptor 内部机制的部分标注「依据 Disruptor 3.4.2 语义推断」。

---

## 1. 结论速览

1. 核心使用 **一个** `Disruptor<OrderCommand>`，缓冲区类型是预分配的 `OrderCommand`（`OrderCommand::new`），生产者模式为 **`ProducerType.MULTI`**。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L92-L101)。
2. 处理器拓扑是一条 **分组 → （日志 ∥ 风控 R1）→ 撮合 ME → （清算 R2 ∥ 结果 E）** 的 DAG。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L162-L211)。
3. `TwoStepMasterProcessor`（R1）与 `TwoStepSlaveProcessor`（R2）构成「**两阶段、同线程**」模型：R2 的实际处理由 R1 线程在组切换时同步调用 `handlingCycle` 驱动，R2 自己的 Disruptor 线程只做初始化后立即退出。见 [TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L98-L163) 与 [TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L77-L114)。
4. `WaitSpinningHelper` 对 Disruptor 的 `SequenceBarrier` 做了二次封装：先自旋、再按需 `yield`、最后可复用 `BlockingWaitStrategy` 的 `Lock/Condition` 阻塞。见 [WaitSpinningHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/WaitSpinningHelper.java#L44-L101)。
5. 业务状态（订单簿、用户账户）按 shard 单线程独占，跨阶段只通过共享的 `OrderCommand` 槽位与 `MatcherTradeEvent` 链传递。

---

## 2. RingBuffer 构建

```java
this.disruptor = new Disruptor<>(
        OrderCommand::new,           // EventFactory：预分配槽位对象
        ringBufferSize,              // 必须是 2 的幂
        threadFactory,               // 可为 AffinityThreadFactory
        ProducerType.MULTI,          // 多网关线程并发写
        coreWaitStrategy.getDisruptorWaitStrategyFactory().get());
this.ringBuffer = disruptor.getRingBuffer();
this.api = new ExchangeApi(ringBuffer, ...);
```

见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L84-L101)。

关键点：

- **对象复用**：RingBuffer 槽位中的 `OrderCommand` 在生命周期内被反复覆盖写；因此每条命令处理前必须重置会被下游读取的字段。这正是 `GroupingProcessor` 清空 `matcherEvent/marketData` 的原因（见第 5 节）。
- **多生产者**：网关线程通过 `ExchangeApi` 并发 `publishEvent`；`ProducerType.MULTI` 需要 `Sequencer` 处理竞争。
- 缓冲区大小由 `PerformanceConfiguration.ringBufferSize` 决定：默认 16K，延迟配置 2K，吞吐配置 64K。见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L116-L162)。

### 2.1 三种发布方式

| 方式 | 源码位置 | 用途 |
|---|---|---|
| `publishEvent(translator, arg)` | `ExchangeApi` 大部分命令 | 单条命令 |
| `ringBuffer.next()` + `get(seq)` + `publish(seq)` | `ExchangeApi.placeNewOrder` | 需要显式拿到 seq（如作为订单号） |
| `ringBuffer.next(n)` + 批量填充 + `publish(low, high)` | `publishBinaryMessageFragment`、`publishPersistCmd` | 大消息分片、两条命令原子发布 |

见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L713-L746)、[publishBinaryMessageFragment](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L336-L386)、[publishPersistCmd](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L388-L424)。

> 注意：`publishBinaryMessageFragment` 把 `isLastFragment && seq == highSeq` 的 `cmd.symbol` 置为 `-1`，这是二进制消息「结束帧」标记，`BinaryCommandsProcessor.acceptBinaryFrame` 依赖它判断消息完整。见 [BinaryCommandsProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/BinaryCommandsProcessor.java#L95-L148)。

---

## 3. 处理器拓扑（DAG）

```
                        ┌──────────────────────────────┐
                        │  G  GroupingProcessor        │  1 个
                        └───────┬──────────────┬───────┘
                                │              │
                                ▼              ▼
                 ┌────────────────────┐   ┌──────────────────────────────┐
                 │ J (可选)           │   │ R1_0 .. R1_{re-1}            │  re 个
                 │ writeToJournal     │   │ TwoStepMasterProcessor       │
                 └─────────┬──────────┘   └──────────────┬───────────────┘
                           │                             ▼
                           │              ┌──────────────────────────────┐
                           │              │ ME_0 .. ME_{me-1}            │  me 个
                           │              │ MatchingEngineRouter         │
                           │              └──────────────┬───────────────┘
                           │                    ┌────────┴────────┐
                           │                    ▼                 ▼
                           │      ┌──────────────────────┐  ┌──────────────────────┐
                           │      │ R2_0 .. R2_{re-1}    │  │ E ResultsHandler     │
                           └─────►│ TwoStepSlaveProcessor│  │ 屏障 = ME（+J）      │
                                  │ handlerRiskRelease   │  │                      │
                                  └──────────────────────┘  └──────────────────────┘
```

> R2 与 E 都是 ME 的下游、彼此并列；J 与 R1 并列，开启 J 时 E 同时等待 J。

对应代码（[ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L162-L211)）：

1. `disruptor.handleEventsWith((rb, bs) -> new GroupingProcessor(...))` —— G。
2. `afterGrouping.handleEventsWith(jh)`（可选）—— J，与 R1 并列。
3. `afterGrouping.handleEventsWith(... new TwoStepMasterProcessor(...))` —— 每个 risk engine 一个 R1。
4. `disruptor.after(procR1.toArray(...)).handleEventsWith(matchingEngineHandlers)` —— 所有 ME 都在**所有 R1** 之后。
5. `disruptor.after(matchingEngineHandlers)` —— 所有 R2 的屏障。
6. `mainHandlerGroup = 开启 J ? disruptor.after(ME + J) : afterMatchingEngine`，再 `handleEventsWith(results)` —— E。
7. `procR1.get(i).setSlaveProcessor(procR2.get(i))` —— 把 R2 绑定为 R1 的从处理器。

**重要拓扑事实**：R2 与 E 都是 ME 的下游消费者、彼此**并列**，图中没有让 E 等待 R2 的依赖。因此「客户端 Future 完成」不保证 R2 清算已完成（见第 7 节）。

---

## 4. 两阶段处理器：`TwoStepMasterProcessor` / `TwoStepSlaveProcessor`

### 4.1 Master（R1）

`processEvents()`（[TwoStepMasterProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepMasterProcessor.java#L98-L157)）：

1. 启动后先等待 `slaveProcessor.isRunning()`，否则 `Thread.yield()`。
2. 循环调用 `waitSpinningHelper.tryWaitFor(nextSequence)` 获取可用序列。
3. 逐条取 `cmd`：
   - **组切换检测**：`if (cmd.eventsGroup != currentSequenceGroup)` → `publishProgressAndTriggerSlaveProcessor(nextSequence)`：
     - `sequence.set(nextSequence - 1)`、
     - `signalAllWhenBlocking()`、
     - **同步调用** `slaveProcessor.handlingCycle(nextSequence)`。
   - 调用 `eventHandler.onEvent(nextSequence, cmd)`（即 `RiskEngine::preProcessCommand`）。
   - 若返回 `true`（`PERSIST_STATE_MATCHING`），立即 `sequence.set(nextSequence - 1)` 并唤醒下游。
   - 遇到 `SHUTDOWN_SIGNAL` 时再次触发 slave，保证收尾。
4. 批量结束后 `sequence.set(availableSequence)`。

### 4.2 Slave（R2）

- `run()` 只做三件事：CAS 设置 `RUNNING`、`nextSequence = sequence.get() + 1`，然后返回。**它不会循环处理事件**。见 [TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L77-L85)。
- 实际处理在 `handlingCycle(processUpToSequence)`：处理 `[nextSequence, processUpToSequence)` 的事件，全部处理完后 `sequence.set(processUpToSequence - 1)` 并返回。见 [TwoStepSlaveProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/TwoStepSlaveProcessor.java#L87-L114)。
- **因此 R2 的业务代码运行在 R1 的线程上**（`handlingCycle` 是普通方法调用）。这也是 `AffinityThreadFactory` 对 `TwoStepSlaveProcessor` 跳过绑核的原因：它不需要独立 CPU。见 [AffinityThreadFactory.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/AffinityThreadFactory.java#L32-L50)。

### 4.3 该设计带来的语义

- 对同一 risk shard：**R1(组 N) → ME(组 N) → R2(组 N) → R1(组 N+1)** 串行发生（R2 在组 N+1 的第一条命令处被触发并完成）。
- 因此同一 shard 的账户状态只被一个线程修改，`UserProfile`/`accounts` 无需加锁。
- 代价：R2 的清算被延迟到「组边界」，组内已成交但未释放的冻结资金需要足够缓冲；这是 `msgsInGroupLimit` / `maxGroupDurationNs` 的设计动机。见 [PerformanceConfiguration.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/config/PerformanceConfiguration.java#L42-L57)。

> 该「R2 在 R1 线程执行」的结论来自 `publishProgressAndTriggerSlaveProcessor` 直接调用 `handlingCycle`，且 `Slave.run()` 不进入处理循环。依据 Disruptor 的 `EventProcessorFactory` 语义，每个自定义 `EventProcessor` 会被提交到执行器并调用一次 `run()`，返回后线程结束（推断）。

---

## 5. `GroupingProcessor`：分组与清脏

职责（[GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L114-L255)）：

1. **分配 `eventsGroup`**：默认按 `msgsInGroupLimit` 条切组；`RESET`、`PERSIST_STATE_MATCHING`、`GROUPING_CONTROL`、以及二进制消息的**最后一帧**会强制开新组。
2. **设置 `serviceFlags`**：每 10ms 置 1，触发下游 ME 附带 L2 快照（`L2_PUBLISH_INTERVAL_NS = 10_000_000`）。
3. **清理脏数据**：`cmd.matcherEvent = null; cmd.marketData = null;`——因为槽位对象复用，必须清除上一轮残留。
4. **`GROUPING_CONTROL`**：`groupingEnabled = (cmd.orderId == 1)`；关闭时后续命令只清数据、不分配组，用于日志回放期间抑制结果与开销。
5. 组大小上限校验：`msgsInGroupLimit` 必须小于 `ringBufferSize / 4`，否则构造函数抛异常。

注意：组边界处 `groupCounter++` 发生在给当前命令赋 `eventsGroup` **之前**，所以触发边界的那条命令属于**新组**。这意味着持久化/查询/重置类命令会先让上一组完成 R2，再在新组中被处理（保证状态一致性）。

---

## 6. 等待策略与 Sequence 语义

`CoreWaitStrategy`（[CoreWaitStrategy.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/common/CoreWaitStrategy.java#L27-L47)）：

| 枚举 | Disruptor WaitStrategy | yield | block | 用途 |
|---|---|---|---|---|
| `BUSY_SPIN` | `BusySpinWaitStrategy` | 否 | 否 | 最低延迟 |
| `YIELDING` | `YieldingWaitStrategy` | 是 | 否 | 折中 |
| `BLOCKING` | `BlockingWaitStrategy` | 否 | 是 | 默认，省 CPU |
| `SECOND_STEP_NO_WAIT` | `null` | 否 | 否 | 仅供 R2 使用（spinLimit=0） |

`WaitSpinningHelper.tryWaitFor`（[WaitSpinningHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/WaitSpinningHelper.java#L62-L95)）：

1. `sequenceBarrier.checkAlert()`。
2. 循环读取 `sequenceBarrier.getCursor()`：先自旋；`spin < yieldLimit` 时 `Thread.yield()`；`block` 模式则**反射取出** `BlockingWaitStrategy` 的 `lock`/`processorNotifyCondition` 并 `await()`。
3. 返回 `sequencer.getHighestPublishedSequence(seq, availableSequence)`，正确处理多生产者下「已发布但未连续」的槽位。
4. `signalAllWhenBlocking()` 直接调用底层策略唤醒等待者。

`extractSequencer` 通过反射访问 `RingBuffer.sequencer`，属于对 Disruptor 内部的耦合（升级 Disruptor 版本时需要回归）。见 [WaitSpinningHelper.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/WaitSpinningHelper.java#L103-L111)。

---

## 7. 线程模型与并发安全

### 7.1 线程清单（Disruptor 消费者线程）

| 阶段 | 数量 | 运行主体 | 处理内容 |
|---|---|---|---|
| G | 1 | `GroupingProcessor.run` | 分组、清脏、serviceFlags |
| J | 0/1 | journaling handler | `ISerializationProcessor.writeToJournal` |
| R1 | `riskEnginesNum` | `TwoStepMasterProcessor` | `RiskEngine.preProcessCommand` |
| ME | `matchingEnginesNum` | ME handler lambda | `MatchingEngineRouter.processOrder` |
| R2 | `riskEnginesNum` | 线程仅初始化后退出；实际由 R1 线程驱动 | `RiskEngine.handlerRiskRelease` |
| E | 1 | Results handler lambda | `ResultsHandler` + `ExchangeApi.processResult` |

另有一个临时 `loaderExecutor`（固定线程池）用于并行构造 ME/RE 并加载快照，构造完成后 `shutdown + awaitTermination(1s)`。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L129-L159) 与 [L213-L218](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L213-L218)。

### 7.2 可见性与数据竞争

- 所有阶段共享同一个 `OrderCommand` 实例。阶段之间的顺序由 Disruptor 的 `Sequence`/`SequenceBarrier` 保证：下游只有在对应 `Sequence` 推进后才读取槽位，`Sequence` 的 volatile 读写提供 happens-before。
- 典型跨线程写入：
  - R1 写 `cmd.resultCode`，ME 读（`PLACE_ORDER` 分支）。
  - ME 写 `cmd.matcherEvent` / `cmd.marketData`，R2 与 E 读。
  - `BinaryCommandsProcessor` 的结果由多个 shard 写，使用 `UnsafeUtils.setResultVolatile` / `appendEventsVolatile` 做 CAS。
- **同一 risk shard 的 R1 与 R2 是同线程**，因此 `RiskEngine` 内部的 `userProfileService`、`lastPriceCache`、`fees` 等无需同步。
- **ME 与 RE 是不同线程**：ME 不直接触碰 RE 状态，只生成事件链；RE 在 R2 消费事件。二者通过序列屏障建立可见性。
- `ResultsHandler` 与 `R2` 并列：E 只读取命令与事件链，不修改账户；`SimpleEventsProcessor` 会把事件复制为不可变 DTO 后回调用户。

### 7.3 背压

- RingBuffer 满时生产者（网关线程）阻塞在 `publishEvent`，直到最慢消费者的 `Sequence` 前进。
- R2 的推进依赖 R1 在组边界触发；若下游长期不推进，R1 的分组推进也会受限，从而对生产者形成背压。

---

## 8. 异常处理

- `ExchangeCore` 设置了默认异常处理器 `DisruptorExceptionHandler`，其 `onException` 会发布 `SHUTDOWN_SIGNAL` 并调用 `disruptor.shutdown()`。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L119-L126) 与 [DisruptorExceptionHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/DisruptorExceptionHandler.java#L26-L45)。
- 各阶段行为不一致：
  - **ME / Journaling / Results** 是标准 `EventHandler`，异常走 Disruptor 默认异常处理器（→ 停机）。
  - **R1 / R2** 在 `catch (Throwable)` 中显式调用 `exceptionHandler.handleEventException(...)`（→ 停机）。
  - **G** 在 `catch (Throwable)` 中只推进 `sequence` 并继续（**跳过该命令，不停机**）。见 [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L245-L253)。

---

## 9. 不确定项 / 风险

1. **在消费者线程内调用 `disruptor.shutdown()` 可能阻塞或死锁**：`DisruptorExceptionHandler.onException` 在消费者线程执行，而 `Disruptor.shutdown()` 会等待所有消费者线程结束（包含当前线程）。源码未做规避，本文不判定实际运行表现。
2. **`SECOND_STEP_NO_WAIT` + `spinLimit=0`** 意味着 R2 的 `tryWaitFor` 不做等待，仅检查一次游标；正确性依赖「master 只在 ME 已完成该区间后才触发」的假设。
3. **`WaitSpinningHelper` 反射访问 Disruptor 私有字段**，升级 Disruptor 版本可能失效。
4. **R2 与 E 无先后依赖**：若调用方在 Future 完成后立刻读取账户余额，可能早于 R2 清算完成。此结论由拓扑推断，未见测试明确覆盖该时序。
