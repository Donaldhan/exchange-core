## 一、这个 feature 是怎么被跑起来的

`risk.feature` 只是数据，执行者仍是上一轮分析过的 Cucumber glue：

- 三个 Runner 都选了它：[RunCukeNaiveTests.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/RunCukeNaiveTests.java#L21-L24)、`RunCukesDirectLatencyTests`、`RunCukesDirectThroughputTests`（三者只是 `testPerformanceConfiguration` 不同）。
- 所有步骤实现在 [OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L66-L275)。

`risk.feature` 只有 2 个 Scenario：`@BasicRiskCheck`（基础风控）与 `@MoveOrdersUpAndDown`（改价与风控上限）。两个场景用的都是 `ETH_XBT`。

## 二、先固定数值口径

`SYMBOLSPEC_ETH_XBT`（[TestConstants.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/util/TestConstants.java#L160-L169)）：

| 参数 | 值 | 含义 |
| --- | --- | --- |
| type | `CURRENCY_EXCHANGE_PAIR` | 现货，走 `placeExchangeOrder` |
| base / quote | ETH / XBT | 1 ETH = 1e6 szabo，1 XBT = 1e8 satoshi |
| baseScaleK | 100_000 | 1 lot = 0.1 ETH |
| quoteScaleK | 10 | 价格 1 = 10 satoshi |
| takerFee / makerFee | 0 / 0 | 本场景无手续费干扰 |

风控冻结金额只有三条公式（[CoreArithmeticUtils.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/utils/CoreArithmeticUtils.java#L24-L43)）：

- ASK 冻结：`size * baseScaleK` = size × 100_000 szabo
- BID 冻结：`size * (reserveBidPrice * quoteScaleK + takerFee)`
- maker 成交退款：`size * ((bidderHoldPrice - 成交价) * quoteScaleK)`

注意 **BID 冻结按 `reserveBidPrice` 而非 `price`**，见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L466-L471)。

## 三、Scenario 1：@BasicRiskCheck 逐步拆解

| 步骤 | 断言/事实 | 源码位置 |
| --- | --- | --- |
| Alice 入金 2,000,000 XBT；Bob 入金 699,999 ETH（=699,999 szabo） | `ADD_USER` + `BALANCE_ADJUSTMENT` 批量同步提交 | [OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L114-L134) → `submitCommandsSync` |
| Alice BID 30000@7 reserve 30000 → `RISK_NSF` | 需冻结 7×(30000×10)=**2,100,000** > 2,000,000 | [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L491-L503) |
| 再次断言余额仍 2,000,000、无挂单 | 失败时余额被回滚、订单未进簿 | 同上 L496-L499 |
| 加 100,000 XBT | 余额变 2,100,000 | [OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L242-L250) |
| Alice BID 成功 → 余额 0、挂单 101 | 恰好冻结全部 2,100,000 | 快照断言见 L188-L235 |
| Bob ASK 30000@7 → `RISK_NSF` | 需冻结 7×100_000=**700,000** > 699,999（差 1 szabo 就是不够） | [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L482) |
| 加 1 ETH 后 Bob ASK 成功，IOC 全部吃掉 101 | 成交价 30000，量 7 | [OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L308-L321) |
| Alice ETH=700,000；Bob XBT=2,100,000 | taker 卖出所得 7×30000×10=2,100,000；maker 买入得 7×100_000=700,000 | [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L687-L736) |
| 双方都无挂单 | Alice 的 BID 被完全成交，Bob 是 IOC | `fetchIndexedOrders().size()==0` |

这个场景本质是**边界值测试**：2,000,000 与 2,100,000 差 100,000；699,999 与 700,000 差 1 szabo，用来证明冻结是用「严格大于才拒绝」的语义。

## 四、Scenario 2：@MoveOrdersUpAndDown 逐步拆解

1. **Alice 卖单边界**：100,000,000 szabo（100 ETH）。ASK 1001 → 冻结 100,100,000 → `RISK_NSF`；ASK 1000 → 恰好 100,000,000 → 成功，余额 0。
2. **改价不影响冻结**：202 从 30000 改到 40000、20000，余额始终 0、`reservePrice` 始终 30000。原因是 `RiskEngine.preProcessCommand` 对 `MOVE_ORDER` **直接 return false 并跳过风控**（[RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L232-L238)），改价只走撮合引擎。
3. **Bob 买单 reserve 校验**：
    - reserve 19000：冻结 500×190,000=95,000,000 > 94,000,000 → `RISK_NSF`；
    - reserve 18500：冻结 92,500,000，余 1,500,000 → 成功；订单簿为 `bid 18000@500 / ask 20000@1000`，不成交。
4. **改价超限**：203 改到 18501 > reserveBidPrice 18500 → `MATCHING_MOVE_FAILED_PRICE_OVER_RISK_LIMIT`。这个检查在**订单簿**里做，而不是风控引擎：
    - [OrderBookNaiveImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookNaiveImpl.java#L396-L399)
    - [OrderBookDirectImpl.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/orderbook/OrderBookDirectImpl.java#L412-L415)

   两种实现判断条件完全一致，都要求 `CURRENCY_EXCHANGE_PAIR && BID && newPrice > reserveBidPrice`。
5. **改到 18500、17500 均合法**，余额与挂单均不变（尚未成交）。
6. **Alice 把 ASK 改到 16900 触发成交**：此时簿上 bid=17500，成交价取 **maker 价 17500**，量 500，`bidderHoldPrice=18500`（Bob 的冻结价）。
    - Alice（taker 卖）+500×17500×10 = 87,500,000 XBT → 断言命中；
    - Bob（maker 买）退款 500×(18500−17500)×10 = 5,000,000，余额 1,500,000→6,500,000；得 500×100_000=50,000,000 ETH → 断言命中；
    - 退款公式见 [RiskEngine.java](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L710-L720)。
    - Alice 的 202 变为 `filled=500`，簿上剩 `ask 16900@500`。
7. **撤剩余 500**：产生 `REDUCE` 事件，释放 500×100_000=50,000,000 szabo ETH → Alice ETH=50,000,000，XBT 保持 87,500,000，无挂单。撤单步骤断言见 [OrderStepdefs.java](file:///System/Volumes/Data/resource/github/exchange-core/src/test/java/exchange/core2/tests/steps/OrderStepdefs.java#L252-L274)。

## 五、这个 feature 实际覆盖的风控规则

| 规则 | 触发条件 | 代码 |
| --- | --- | --- |
| 现货 BID 资金不足 | `balance - size*(reservePrice*quoteScaleK+fee) < 0` | RiskEngine L466-L503 |
| 现货 ASK 持仓不足 | `balance - size*baseScaleK < 0` | RiskEngine L482 |
| ASK 价格低于手续费 | `price*quoteScaleK < takerFee` | RiskEngine L476-L480（本场景 fee=0，未覆盖） |
| 改价越过 reserve 上限 | `BID && newPrice > reserveBidPrice` | OrderBookNaiveImpl L397 / OrderBookDirectImpl L413 |
| 成交后按 `bidderHoldPrice` 差额退款 | maker 买成交价低于冻结价 | RiskEngine L710-L720 |

## 六、几个容易踩的点

1. **所有失败都被压成 `RISK_NSF`**：[placeOrderRiskCheck](file:///System/Volumes/Data/resource/github/exchange-core/src/main/java/exchange/core2/core/processors/RiskEngine.java#L379-L387) 把任何非 `VALID_FOR_MATCHING_ENGINE` 的结果统一返回 `RISK_NSF`。所以测试里写 `due to RISK_NSF` 时，看不出究竟是 NSF 还是 `RISK_INVALID_RESERVE_BID_PRICE`/`RISK_ASK_PRICE_LOWER_THAN_FEE`。
2. **BID 必须带 `reservePrice >= price`**，否则下单会被拒（表现仍是 `RISK_NSF`）。feature 中每笔 BID 都显式给了 reserve，并非多余装饰。
3. **改价不做余额重算**，只做 reserve 上限校验；因此 Alice 改价后 `reservePrice` 仍显示 30000（快照断言的就是这个字段，见 `OrderStepdefs` L227 `order.getReserveBidPrice()`）。
4. **`Then` 依赖上一条命令的 `matcherEvents`**：`No trade events`、`fully matched` 断言读的是上一次 place/move 命令 `extractEvents()` 的结果，中间插入了查询步骤不会覆盖它，但插入新的下单/改价会覆盖。
5. **`A client X orders:` 只查活跃挂单**（ME 段 `findUserOrders`），且场景 1 第 14-15 行的空表（只有表头）实际是**空循环、不做任何断言**——真正校验「没有订单」的是下一行的 `does not have active orders`（`fetchIndexedOrders().size()==0`）。
6. `move` 步骤走 `submitCommandSync`（同步等结果），`place` 走 `submitCommandAsyncFullResponse(...).join()`；断言体都运行在 E 阶段回调线程，失败会以 `CompletionException` 冒到 Cucumber 线程。

跑单个 feature 的最小命令（未实际执行，仅给出）：

```bash
mvn -Dtest=RunCukeNaiveTests test
```