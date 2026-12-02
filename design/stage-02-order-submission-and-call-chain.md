# 阶段二：订单提交入口及完整调用链

> 目标：说明一次下单请求从网关 API 到撮合完成、再到结果回调的完整方法级调用链。
> 结论均给出源码位置；不确定处标注。

---

## 1. 结论速览

1. 对外入口是 `ExchangeApi`，由 `ExchangeCore.getApi()` 暴露。见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L236-L238)。
2. 所有命令最终被翻译为 **`OrderCommand`** 并写入 **`RingBuffer<OrderCommand>`**（Disruptor）。
3. 下单主链路（同步语义由 Future 模拟）：
   `ExchangeApi.submitCommandAsync` → `NEW_ORDER_TRANSLATOR` → RingBuffer →
   `GroupingProcessor` → `RiskEngine.preProcessCommand`(R1) → `MatchingEngineRouter.processOrder` → `IOrderBook.newOrder` →
   `RiskEngine.handlerRiskRelease`(R2) → `ResultsHandler` → `ExchangeApi.processResult` → 完成 `CompletableFuture`。
4. 异步结果并不直接 return，而是通过 **`seq -> Consumer<OrderCommand>` 的 `promises` 映射**在链路末端回填。见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L58-L73)。

---

## 2. 提交入口（接口）

`ExchangeApi` 提供三类提交方式（见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L75-L211)）：

| 方法 | 行为 | 返回 |
|---|---|---|
| `submitCommand(ApiCommand)` | fire-and-forget，不注册 promise | `void` |
| `submitCommandAsync(ApiCommand)` | 注册 promise，完成时给 `CommandResultCode` | `CompletableFuture<CommandResultCode>` |
| `submitCommandAsyncFullResponse(ApiCommand)` | 注册 promise，完成时给整个 `OrderCommand` | `CompletableFuture<OrderCommand>` |
| `submitCommandsSync(...)` | 批量提交，末尾用 `ApiNop` 或最后一个命令的 Future `.join()` 做同步屏障 | `void` |

另有细粒度方法：`placeNewOrder`、`cancelOrder`、`moveOrder`、`reduceOrder`、`requestOrderBookAsync`、`processReport` 等（同文件后半部分）。

### 2.1 promise 注册机制

核心私有方法：

```java
private <T extends ApiCommand, R> CompletableFuture<R> submitCommandAsync(
        EventTranslatorOneArg<OrderCommand, T> translator,
        T apiCommand,
        Function<OrderCommand, R> responseTranslator) {
    final CompletableFuture<R> future = new CompletableFuture<>();
    ringBuffer.publishEvent((cmd, seq, apiCmd) -> {
        translator.translateTo(cmd, seq, apiCmd);
        promises.put(seq, orderCommand -> future.complete(responseTranslator.apply(orderCommand)));
    }, apiCommand);
    return future;
}
```

见 [ExchangeApi.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L198-L211)。

关键点：
- `promises` 是 `ConcurrentHashMap<Long, Consumer<OrderCommand>>`（同文件 L59）。
- 在 **publish 的 EventTranslator 内部**用 `seq` 作为 key 注册，确保 key 与实际 ring buffer 序列号一致。
- 结果回填发生在链路末端的 `api.processResult(seq, cmd)`（`ExchangeCore` 尾部 handler 调用），见 [ExchangeCore.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeCore.java#L203-L208)。

---

## 3. PLACE_ORDER 完整调用链

### 3.1 时序（方法级）

```
[Gateway Thread]
ExchangeApi.submitCommandAsync(ApiPlaceOrder)
  └─ submitCommandAsync(NEW_ORDER_TRANSLATOR, api)
      └─ ringBuffer.publishEvent(translator, api)
          ├─ NEW_ORDER_TRANSLATOR.translateTo(cmd, seq, api)
          │    cmd.command = PLACE_ORDER
          │    cmd.resultCode = NEW
          │    price/reserveBidPrice/size/orderId/action/orderType/symbol/uid/userCookie/timestamp
          └─ promises.put(seq, future::complete)

[Disruptor Threads]
GroupingProcessor.processEvents()
  └─ 设置 cmd.eventsGroup / cmd.serviceFlags
  └─ 清理旧 cmd.matcherEvent / cmd.marketData

── 并行 ──
[Journaling Thread]  serializationProcessor.writeToJournal(cmd, seq, eob)   (可选)
[Risk R1 Thread]     TwoStepMasterProcessor.processEvents()
                       └─ RiskEngine.preProcessCommand(seq, cmd)
                            └─ PLACE_ORDER → placeOrderRiskCheck(cmd)
                                 ├─ UserProfileService.getUserProfile
                                 ├─ SymbolSpecificationProvider.getSymbolSpecification
                                 ├─ placeExchangeOrder(...) / canPlaceMarginOrder(...)
                                 └─ cmd.resultCode = VALID_FOR_MATCHING_ENGINE 或 RISK_*

[Matching Engine Thread]
MatchingEngineRouter.processOrder(seq, cmd)
  └─ symbolForThisHandler(cmd.symbol)? → processMatchingCommand(cmd)
       └─ IOrderBook.processCommand(orderBook, cmd)
            └─ (resultCode == VALID_FOR_MATCHING_ENGINE) → orderBook.newOrder(cmd)
                 └─ OrderBookDirectImpl.newOrder → newOrderPlaceGtc / newOrderMatchIoc / newOrderMatchFokBudget
                      └─ tryMatchInstantly(...) 生成 MatcherTradeEvent 链
       └─ (可选) cmd.marketData = orderBook.getL2MarketDataSnapshot(depth)

[Risk R2 执行于 R1 线程] TwoStepSlaveProcessor.handlingCycle()
  └─ RiskEngine.handlerRiskRelease(seq, cmd)
       ├─ 消费 cmd.matcherEvent（TRADE / REDUCE / REJECT）
       └─ 更新 UserProfile.accounts / positions / fees / lastPriceCache

[Results Thread]
ResultsHandler.onEvent(cmd, seq, eob)
  ├─ resultsConsumer.accept(cmd, seq)      // SimpleEventsProcessor / 用户回调
  └─ ExchangeApi.processResult(seq, cmd)   // promises.remove(seq).accept(cmd)
       └─ future.complete(resultCode)      // 回到 Gateway
```

### 3.2 关键源码位置

| 步骤 | 位置 |
|---|---|
| 翻译为 `OrderCommand` | [ExchangeApi.java `NEW_ORDER_TRANSLATOR`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L427-L440) |
| 分组/清脏数据 | [GroupingProcessor.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/GroupingProcessor.java#L114-L255) |
| R1 预风控 | [RiskEngine.java `preProcessCommand`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L305) |
| 下单风控分支 | [RiskEngine.java `placeOrderRiskCheck`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L358-L388) |
| 现货冻结 | [RiskEngine.java `placeExchangeOrder`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L430-L504) |
| 路由 | [MatchingEngineRouter.java `processOrder`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L216) |
| 分片判定 | [MatchingEngineRouter.java `symbolForThisHandler`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L233-L235) |
| 命令分派到订单簿 | [IOrderBook.java `processCommand`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210) |
| 撮合入口 | [OrderBookDirectImpl.java `newOrder`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L104-L121) |
| R2 清算 | [RiskEngine.java `handlerRiskRelease`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L558-L622) |
| 结果派发 | [ResultsHandler.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/ResultsHandler.java#L18-L28) |
| Future 完成 | [ExchangeApi.java `processResult`](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/ExchangeApi.java#L64-L73) |

---

## 4. 其他命令链路差异

| 命令 | R1 行为 | 撮合行为 | R2 行为 |
|---|---|---|---|
| `PLACE_ORDER` | 资金/保证金校验，写 `VALID_FOR_MATCHING_ENGINE` | `newOrder` 撮合或挂单 | 处理 TRADE/REJECT 事件，结算 |
| `CANCEL_ORDER` | 直接 `return false`（不做风控） | `cancelOrder`：校验 `orderId + uid` | 处理 REDUCE 事件，释放冻结 |
| `REDUCE_ORDER` | 直接 `return false` | `reduceOrder` | 处理 REDUCE 事件 |
| `MOVE_ORDER` | 直接 `return false` | `moveOrder`：内部校验 reserveBidPrice | 处理可能的 TRADE 事件 |
| `ORDER_BOOK_REQUEST` | 直接 `return false` | 直接填 `cmd.marketData` | `marketData` 更新 `lastPriceCache`（仅保证金模式） |
| `ADD_USER` / `BALANCE_ADJUSTMENT` / `SUSPEND_USER` / `RESUME_USER` | 在 `RiskEngine` 内处理 | 忽略 | 无事件 |
| `BINARY_DATA_COMMAND` / `BINARY_DATA_QUERY` | `BinaryCommandsProcessor.acceptBinaryFrame` | 同样 `acceptBinaryFrame`（按 shard 汇总） | 仅当为 BINARY_EVENT 时跳过 |
| `PERSIST_STATE_MATCHING` | 返回 `true`（强制推进 sequence） | `storeData` 写 ME 快照 | — |
| `PERSIST_STATE_RISK` | `storeData` 写 RE 快照 | — | — |

依据：`RiskEngine.preProcessCommand` 的 switch（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L305)）；`MatchingEngineRouter.processOrder`（[MatchingEngineRouter.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/MatchingEngineRouter.java#L171-L216)）；`IOrderBook.processCommand`（[IOrderBook.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/IOrderBook.java#L176-L210)）。

---

## 5. 线程切换点

一次下单至少跨越以下线程（默认 1 ME + 1 RE + 开启 journaling 时）：

1. Gateway 线程：`ExchangeApi` 发布命令。
2. `GroupingProcessor` 线程：分组/清脏数据。
3. `Journaling` 线程（可选）：写日志。
4. `R1_x` 线程：预风控（`RiskEngine`）。
5. `ME_x` 线程：撮合（`MatchingEngineRouter`）。
6. `R1_x` 线程（复用）：R2 清算（由 master 调用 slave 的 `handlingCycle`，见阶段四）。
7. Results 线程：结果派发与 Future 完成。

**注意**：Future 完成发生在 Results 线程，而不是调用方线程；调用方 `.get()` 会阻塞等待。此外 R2 清算与 Results 是 ME 之后的**并列消费者**，二者无先后约束（详见阶段四、六的并发分析）。

---

## 6. 并发安全要点

- `promises` 使用 `ConcurrentHashMap`，因为注册在 Gateway 线程、移除在 Results 线程。
- `OrderCommand` 是 ring buffer 预分配对象，**跨阶段共享同一实例**；阶段间通过 Disruptor `SequenceBarrier` 建立 happens-before（阶段四详述）。
- `resultCode` 在 `BinaryCommandsProcessor` 场景会被多个分片写，代码用 `UnsafeUtils.setResultVolatile` 做 CAS/volatile 写。见 [UnsafeUtils.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/UnsafeUtils.java#L40-L75)。
- 业务状态（`UserProfile`、`IOrderBook`）按 shard 归属单线程访问，正常路径不加锁。

---

## 7. 不确定项

1. `submitCommandsSync(List)` 只对最后一个命令 `.join()`，若前序命令异常，前序 Future 不会被等待；其语义依赖调用方保证。这是源码字面行为，未发现额外保护。
2. 结果回调与 R2 清算的先后顺序：从 Disruptor 图看二者均为 ME 之后的并列处理器，未显式排序；见阶段四第 6 节的推断与标注。
