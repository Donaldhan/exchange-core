
测试使用 `SYMBOLSPECFEE_XBT_LTC`：

| 参数            | 值         | 含义                      |
| ------------- | --------- | ----------------------- |
| Base          | XBT       | 买卖的基础资产                 |
| Quote         | LTC       | 计价资产、手续费币种              |
| `baseScaleK`  | 1,000,000 | 1 LOT = 0.01 BTC        |
| `quoteScaleK` | 10,000    | 每个价格单位对应 10,000 litoshi |
| `takerFee`    | 1,900     | 每 LOT 的 Taker 手续费       |
| `makerFee`    | 700       | 每 LOT 的 Maker 手续费       |

注意：这里的手续费是每 LOT 固定收取的内部最小单位，不是百分比费率。

[image](https://www.google.com/s2/favicons?domain=https://raw.githubusercontent.com\&sz=32)


