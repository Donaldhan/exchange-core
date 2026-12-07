这个 `testMultiBuy` 是一个**多档卖盘被一笔买单连续吃掉，并验证不同订单类型在数量不足或预算不足时如何产生拒绝事件**的集成测试辅助方法。

它重点验证三个问题：

1. 一笔 BID 买单能否按照价格优先、时间优先，依次撮合多个 ASK 卖单。
2. 当买单数量超过卖盘总量时，GTC、IOC、FOK_BUDGET 的处理有什么区别。
3. `TradeEvent`、`RejectEvent` 和命令结果之间是什么关系。

先说明：`testMultiBuy` 本身是 `private` 辅助方法，不是直接由 JUnit 执行的测试入口。多个 `@Test` 方法会传入不同的交易品种、订单类型和拒绝原因来调用它。源码见 [ITExchangeCoreIntegrationRejection.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/integration/ITExchangeCoreIntegrationRejection.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **1. 初始化：先构造四笔卖单**

方法首先根据拒绝原因确定买单数量：

```
final long size = 40L
    + (rejectionCause == REJECTION_BY_SIZE ? 1 : 0);
```

因此：

- `NO_REJECTION`：买单数量为 40。
- `REJECTION_BY_SIZE`：买单数量为 41。
- `REJECTION_BY_BUDGET`：买单数量为 40，但预算会少 1。

随后创建四笔 ASK GTC 卖单：

```
UID_1: ASK GTC, orderId=101, price=160000, size=7
UID_2: ASK GTC, orderId=202, price=159900, size=10
UID_3: ASK GTC, orderId=303, price=160000, size=3
UID_3: ASK GTC, orderId=304, price=160500, size=20
```

卖盘结构如下：

| 价格     | 订单 ID | 用户    | 数量     |
| ------ | ----- | ----- | ------ |
| 159900 | 202   | UID_2 | 10     |
| 160000 | 101   | UID_1 | 7      |
| 160000 | 303   | UID_3 | 3      |
| 160500 | 304   | UID_3 | 20     |
| **合计** |       |       | **40** |

注意：同一价格下，订单 101 先于订单 303 入簿，因此先成交 101，再成交 303。

这里体现了订单簿的两个撮合原则：

- **价格优先**：卖价越低，越先成交。
- **时间优先**：同一价格下，先挂单的先成交。

因此买单从 159900 开始，依次吃掉 160000 和 160500 的卖单。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **2. 买单如何提交？**

```
long price = 160500L;

if (orderType == FOK_BUDGET) {
    price = 160000L * 7L
          + 159900L * 10L
          + 160000L * 3L
          + 160500L * 20L
          + (rejectionCause == REJECTION_BY_BUDGET ? -1 : 0);
}

container.submitCommandSync(
    builderPlace(symbolId, UID_4, BID, orderType)
        .orderId(405L)
        .price(price)
        .reservePrice(price)
        .size(size)
        .build(),
    CommandResultCode.SUCCESS
);
```

这里有一个重要区别：

- 普通 GTC、IOC：`price=160500`，代表买单的最高成交价格。
- FOK_BUDGET：`price` 表示整笔买单允许的**总成交预算**，而不是单价。

FOK_BUDGET 的正常预算计算：

\\[ 159900\times10+160000\times7+160000\times3+160500\times20 =6,409,000 \\]

所以：

- 正常预算：6,409,000。
- 预算拒绝场景：6,408,999。

这里将预算设置为刚好够成交的数值，或者故意少 1，来验证预算边界。

## **3. 正常撮合过程：40 LOT 全部成交**

以 `NO_REJECTION` 为例，买单是：

```
UID_4
orderId = 405
action  = BID
size    = 40
price   = 160500
```

撮合过程：

## **买单 405 的撮合流水**

1. **撮合订单 202**

   卖价 159900，成交 10 LOT。

   卖单全部成交
2. **撮合订单 101**

   卖价 160000，成交 7 LOT。

   卖单全部成交
3. **撮合订单 303**

   卖价 160000，成交 3 LOT。

   卖单全部成交
4. **撮合订单 304**

   卖价 160500，成交 20 LOT。

   卖单全部成交

**累计成交数量**

# **40 LOT**

四笔 Maker 订单均完全成交，买单也完全成交。

源码对 `TradeEvent` 的断言验证了：

```
assertThat(tradeEvent.getTotalVolume(), Is.is(40L));
assertThat(tradeEvent.getTakerOrderId(), Is.is(405L));
assertThat(tradeEvent.getTakerUid(), Is.is(UID_4));
assertThat(tradeEvent.getTakerAction(), Is.is(OrderAction.BID));
assertThat(tradeEvent.isTakeOrderCompleted(),
           Is.is(rejectionCause == NO_REJECTION));
```

其中 `tradeEvent.getTrades()` 包含四条成交记录，每条记录对应一笔 Maker 订单。

这里要注意：**四笔 Maker 订单的成交被封装在一个 TradeEvent 中，而不是四个 TradeEvent。**

## **4. 数量不足时：41 LOT 买单如何处理？**

这是这个测试最值得关注的地方。

卖盘只有 40 LOT，但是买单请求 41 LOT。

不同订单类型会有不同表现：

| 订单类型       | 成交数量 | 剩余数量 | 处理结果               |
| ---------- | ---- | ---- | ------------------ |
| GTC        | 40   | 1    | 剩余 1 LOT 挂入买盘      |
| IOC        | 40   | 1    | 剩余 1 LOT 产生 REJECT |
| FOK_BUDGET | 0    | 41   | 整笔订单拒绝             |

分别解释。

### **4.1 GTC：剩余数量继续挂单**

GTC 的语义是：

- 能成交的部分立即成交。
- 未成交的部分继续留在订单簿。

因此：

```
买单请求：41 LOT
实际成交：40 LOT
剩余数量：1 LOT
```

最终：

- 四笔卖单全部成交。
- 买单 405 剩余 1 LOT，继续挂在 BID 订单簿。
- 不产生 `RejectEvent`。

源码中：

```
assertThat(
    tradeEvent.isTakeOrderCompleted(),
    Is.is(rejectionCause == NO_REJECTION)
);
```

由于 `rejectionCause == REJECTION_BY_SIZE`，所以 `isTakeOrderCompleted()` 为 `false`。

注意，这里的 `false` 不代表撮合失败，而是表示 Taker 买单没有完全成交。

### **4.2 IOC：剩余数量直接拒绝**

IOC 的语义是：

- 立即成交能成交的数量。
- 剩余数量不挂单，直接取消。

所以：

```
买单请求：41 LOT
实际成交：40 LOT
剩余数量：1 LOT
```

最终：

- 四笔卖单全部成交。
- 买单剩余 1 LOT 被拒绝。
- 产生一条 `RejectEvent`。

源码验证：

```
assertThat(rejectEvent.getRejectedVolume(), Is.is(1L));
assertThat(rejectEvent.getOrderId(), Is.is(405L));
assertThat(rejectEvent.getUid(), Is.is(UID_4));
```

这里的 `RejectEvent` 表示买单剩余的 1 LOT 没有被执行，不是说整笔买单都失败了。

### **4.3 FOK_BUDGET：必须全部成交，否则整笔拒绝**

FOK_BUDGET 要求整笔订单立即全部成交，并且总成交金额不能超过预算。

它有两种拒绝情况：

**情况一：数量不足**

```
买单数量：41 LOT
卖盘数量：40 LOT
预算：足够
```

虽然预算足够，但是卖盘数量不够，无法全部成交。

结果：

- 不发生任何成交。
- 整笔 41 LOT 被拒绝。
- 产生 `RejectEvent`，`rejectedVolume=41`。

**情况二：预算不足**

```
买单数量：40 LOT
卖盘数量：40 LOT
预算：6,408,999
实际成交所需：6,409,000
```

虽然数量足够，但是预算少 1，无法满足预算限制。

结果：

- 不发生任何成交。
- 整笔 40 LOT 被拒绝。
- 产生 `RejectEvent`，`rejectedVolume=40`。

源码中对此有明确验证：

```
if (orderType == FOK_BUDGET && rejectionCause != NO_REJECTION) {
    // no trades for FoK
    verify(handler, never()).tradeEvent(any());
}
```

也就是说，FOK_BUDGET 在这两种拒绝情况下都不会出现部分成交。

## **5. 为什么 CommandResultCode 仍然是 SUCCESS？**

你可能注意到了，提交买单时，无论是否会产生拒绝事件，代码都要求：

```
CommandResultCode.SUCCESS
```

这其实是 Exchange Core 中非常重要的一个概念：

**命令处理成功，不代表订单一定完全成交。**

可以这样理解：

| 返回/事件                       | 表达的含义              |
| --------------------------- | ------------------ |
| `CommandResultCode.SUCCESS` | 命令通过处理流程，成功执行了订单操作 |
| `TradeEvent`                | 订单产生了实际成交          |
| `RejectEvent`               | 订单有部分或全部数量没有被执行    |
| `ReduceEvent`               | 订单数量被减少或取消         |

因此：

- IOC 成交 40、拒绝 1：命令结果仍然可以是 SUCCESS。
- FOK_BUDGET 整单拒绝：命令结果也可以是 SUCCESS。
- 这里的拒绝是撮合执行层面的结果，不等同于 API 命令处理失败。

源码中还特意验证：

```
verify(handler, times(5)).commandResult(commandResultCaptor.capture());
verify(handler, never()).reduceEvent(any());
```

五次命令结果对应四笔卖单和一笔买单。这个测试也没有发生 `ReduceEvent`。

## **6. 最后：为什么检查全局余额为零？**

```
assertTrue(container.totalBalanceReport().isGlobalBalancesAllZero());
```

这里的 `isGlobalBalancesAllZero()` 不是说所有用户的余额都变成 0，而是检查系统的全局货币余额统计是否平衡。

订单成交后，资产会在买卖双方之间转移，同时手续费计入手续费账户。即使订单被拒绝，未成交部分也不能凭空产生或丢失资金。

因此，这个断言是在验证撮合和资产结算后的全局资金守恒。

## **7. 把这个测试总结成一张表**

| 场景   | 买单数量 | 买单类型       | 预期成交 | 预期拒绝    |
| ---- | ---- | ---------- | ---- | ------- |
| 正常成交 | 40   | GTC        | 40   | 0       |
| 正常成交 | 40   | IOC        | 40   | 0       |
| 正常成交 | 40   | FOK_BUDGET | 40   | 0       |
| 数量不足 | 41   | GTC        | 40   | 0（剩余挂单） |
| 数量不足 | 41   | IOC        | 40   | 1       |
| 数量不足 | 41   | FOK_BUDGET | 0    | 41      |
| 预算不足 | 40   | FOK_BUDGET | 0    | 40      |

这套测试还分别对现货交易对 `SYMBOLSPECFEE_XBT_LTC` 和保证金合约 `SYMBOLSPECFEE_USD_JPY` 执行，以验证两种交易模式下的订单撮合和拒绝行为。

**我的理解重点：** 这个测试不只是验证订单类型的语义，还验证了撮合引擎的原子性边界：

- GTC、IOC 允许部分成交。
- FOK_BUDGET 要么全部成交，要么全部不成交。
- IOC 的未成交部分产生 RejectEvent。
- GTC 的未成交部分保留在订单簿，不产生 RejectEvent。
- FOK_BUDGET 整单失败时，不允许留下部分成交。

源码中还有一个对应的 `testMultiSell`，它从买盘角度验证同样的逻辑。下一步可以把 `testMultiSell` 与这个 `testMultiBuy` 对照阅读，理解 BID/ASK 两个方向的撮合对称性。