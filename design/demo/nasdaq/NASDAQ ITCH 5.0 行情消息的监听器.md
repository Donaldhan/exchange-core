`exchange.core2.tests.nasdaq.ITCH50StatListener` 的作用是：**作为 NASDAQ ITCH 5.0 行情消息的监听器，接收逐笔订单流消息，按股票统计消息数量和价格区间等信息。**

它属于 Exchange Core 的测试代码（`src/test/java`），主要用于处理和分析 NASDAQ 历史行情数据，辅助验证交易引擎对真实市场订单流的处理能力。

它不是 Exchange Core 核心撮合引擎的一部分，也不是生产环境的行情推送服务。

可以先把它理解为：

> NASDAQ ITCH 数据流的统计适配器：接收订单新增、成交、撤单、改单等消息，按股票代码归类并累计统计数据。

源码：[ITCH50StatListener.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/nasdaq/ITCH50StatListener.java?utm_source=chatgpt.com)。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **1. 它在整个数据处理流程中的位置**

**NASDAQ ITCH 5.0 原始行情数据**

股票订单、成交、撤单、改单等消息

**NasdaqReader / ITCH50Parser**

读取文件、解析二进制协议、识别消息类型

**ITCH50StatListener**

接收消息回调，按股票累计消息数量和价格统计

**printStat()**

输出达到统计阈值的股票统计结果

这里要注意：`ITCH50StatListener` 并没有直接把所有 ITCH 消息转换为 Exchange Core 的下单命令。源码中确实保留了将 `AddOrder` 转换为 `api.placeNewOrder()` 的代码，但目前是注释状态。

这意味着它目前主要负责统计，而不是完整的行情回放撮合。

## **2. 两个核心统计结构**

### **2.1&#x20;**`symbolStat`**：按股票统计消息**

```
private final Map<Integer, StockStat> symbolStat = new HashMap<>();
```

Key 是 `stockLocate`，也就是 ITCH 协议中用于标识股票的内部编号。

Value 是 `StockStat`，其字段如下：

| 字段            | 含义            |
| ------------- | ------------- |
| `stockLocate` | 股票内部编号        |
| `minPrice`    | 观察到的最低价格      |
| `maxPrice`    | 观察到的最高价格      |
| `priceStep`   | 根据价格数据推断的价格步长 |
| `priceAvg`    | 价格平均值         |
| `counter`     | 收到的消息总数       |
| `priceSample` | 是否收到过价格样本     |
| `counters`    | 每种消息类型的数量     |

其中 `counters` 使用 `ByteIntHashMap`，以消息类型 byte 为 Key，消息数量为 Value。

例如：

```
stockLocate = 8491

AddOrder     = 584748
OrderDelete  = 582044
OrderCancel  = 5589
Trade        = 244
```

这表示该股票接收到了大量订单新增、删除、撤单等消息。

### **2.2&#x20;**`symbolDescr`**：保存股票基本信息**

```
private final IntObjectHashMap<StockDescr> symbolDescr =
        new IntObjectHashMap<>();
```

它保存股票的描述信息：

```
public static class StockDescr {
    final String name;
    final byte etpFlag;
    final long etpLeverageFactor;
}
```

这些信息来自 ITCH 的 `StockDirectory` 消息：

```
@Override
public void stockDirectory(ITCH50.StockDirectory itchMsg) {
    symbolDescr.put(
        itchMsg.stockLocate,
        new StockDescr(
            ASCII.unpackLong(itchMsg.stock),
            itchMsg.etpFlag,
            itchMsg.etpLeverageFactor
        )
    );
}
```

因此两个 Map 的职责不同：

- `symbolDescr`：股票是什么。
- `symbolStat`：这只股票产生了多少行情消息，以及价格统计情况。

## **3. 最核心的方法：updateStat()**

```
private void updateStat(byte msgType, int stockLocate) {
    updateStat(msgType, stockLocate, Long.MIN_VALUE);
}
```

真正执行统计的是重载方法：

```
private void updateStat(
        byte msgType,
        int stockLocate,
        long longPrice) {

    final StockStat stockStat =
        symbolStat.computeIfAbsent(stockLocate, StockStat::new);

    stockStat.counter++;
    stockStat.counters.addToValue(msgType, 1);

    if (longPrice != Long.MIN_VALUE) {
        stockStat.priceSample = true;

        int msgPrice = (int) longPrice;

        // 推断价格步长
        while (stockStat.priceStep != 1
                && msgPrice % stockStat.priceStep != 0) {
            stockStat.priceStep /= 10;
        }

        stockStat.minPrice =
            Math.min(stockStat.minPrice, msgPrice);

        stockStat.maxPrice =
            Math.max(stockStat.maxPrice, msgPrice);

        // 更新价格平均值
        ...
    }
}
```

可以分成三个步骤：

1. 找到对应股票的统计对象，没有则创建。
2. 总消息数加一，对应消息类型的数量加一。
3. 如果消息携带价格，则更新价格统计。

例如收到一条 `AddOrder`：

```
@Override
public void addOrder(ITCH50.AddOrder message) {
    updateStat(
        ITCH50.MESSAGE_TYPE_ADD_ORDER,
        message.stockLocate,
        message.price
    );
}
```

收到一条 `OrderCancel`：

```
@Override
public void orderCancel(ITCH50.OrderCancel message) {
    updateStat(
        ITCH50.MESSAGE_TYPE_ORDER_CANCEL,
        message.stockLocate
    );
}
```

区别在于：

- `AddOrder`：统计消息数量，同时统计价格。
- `OrderCancel`：只统计消息数量，不更新价格。

## **4. 它监听哪些 NASDAQ 消息？**

这个类实现了 `ITCH50Listener`，所以它接收的是 ITCH 5.0 协议解析后的各种消息回调。

| 回调方法                     | 业务含义          | 是否统计价格  |
| ------------------------ | ------------- | ------- |
| `stockDirectory`         | 股票基本信息        | 否       |
| `stockTradingAction`     | 股票交易状态        | 否       |
| `addOrder`               | 新增订单          | 是       |
| `addOrderMPID`           | 带市场参与者标识的新增订单 | 否       |
| `orderExecuted`          | 订单执行          | 否       |
| `orderExecutedWithPrice` | 带成交价格的订单执行    | 是       |
| `orderCancel`            | 部分撤销订单数量      | 否       |
| `orderDelete`            | 删除订单          | 否       |
| `orderReplace`           | 修改订单          | 是       |
| `trade`                  | 成交消息          | 当前未统计价格 |
| `crossTrade`             | 集合竞价等交叉成交     | 当前未统计价格 |
| `brokenTrade`            | 撤销或更正的成交      | 否       |
| `noii`                   | 净订单不平衡信息      | 否       |
| `rpii`                   | 零售价格改善指示信息    | 否       |

这些回调方法并不意味着每一种消息都会改变订单簿。它们是不同的市场数据事件，具体业务含义需要结合 ITCH 协议理解。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)

GitHub



## **5. 一个值得注意的细节：它并不是完整的行情统计系统**

阅读这个类时，我建议特别留意三个地方。

**第一，价格平均值的计算需要谨慎。**

源码使用：

```
stockStat.priceAvg =
    Float.isNaN(stockStat.priceAvg)
        ? msgPrice
        : (stockStat.priceAvg * stockStat.counter + msgPrice)
            / (float) (stockStat.counter + 1);
```

这里的 `counter` 是所有消息的数量，而不是价格样本数量。因此，当非价格消息穿插在价格消息之间时，这个平均值并不是严格意义上的价格样本算术平均值。

**第二，**`printStat()`**&#x20;有输出门槛。**

```
if (v.counter > 500000) {
    log.info("{} {}", symbolDescr.get(k), v);
}
```

只有消息总数超过 500,000 的股票才会打印统计信息。这意味着它更偏向于分析大量历史行情数据，而不是实时输出每条行情。

**第三，向 Exchange Core 提交订单的代码目前被注释了。**

在 `addOrder()` 里可以看到一段：

```
// api.placeNewOrder(
//     ...
//     message.orderReferenceNumber,
//     ...
// );
```

这段代码说明作者曾考虑将 NASDAQ 的真实订单流转换成 Exchange Core 的订单命令，用于驱动撮合引擎。

但当前版本并没有真正执行这段逻辑。

## **6. 从交易所架构角度，应该怎样理解它？**

这个类很有学习价值，因为它涉及真实证券交易所的行情接入。

可以把它与一个完整的 CEX 行情系统做对比：

| 处理环节   | ITCH50StatListener 当前实现 | 完整交易所系统             |
| ------ | ----------------------- | ------------------- |
| 行情协议解析 | 由 Parser 完成             | 行情接入层               |
| 消息分发   | Listener 回调             | 行情事件总线              |
| 订单新增   | 统计数量                    | 更新订单簿               |
| 订单撤销   | 统计数量                    | 更新订单簿               |
| 成交处理   | 统计数量                    | 更新成交记录、行情           |
| 行情统计   | 按股票统计                   | 成交量、VWAP、OHLC、盘口深度等 |
| 撮合回放   | 注释代码中有相关尝试              | 历史订单流回放引擎           |

**我的建议：** 继续看同目录下的 `NasdaqReader`。它和 `ITCH50StatListener` 是配套的：前者负责读取、解析 ITCH 数据，后者负责消费解析后的消息。理解这两个类后，你就能看到 Exchange Core 如何尝试利用真实证券市场的历史订单流进行数据分析和撮合引擎测试。

源码：[NasdaqReader.java](https://github.com/exchange-core/exchange-core/blob/master/src/test/java/exchange/core2/tests/nasdaq/NasdaqReader.java?utm_source=chatgpt.com)。