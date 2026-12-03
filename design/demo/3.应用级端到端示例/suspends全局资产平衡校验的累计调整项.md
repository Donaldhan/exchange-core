`suspends` 对应的是 **用户账户因 Suspend 操作而从 Exchange Core 内存账户中转出的资产金额的累计统计**。

它不是订单冻结资金，也不是手续费，更不是用户被风控冻结的资金。

这里有一个容易混淆的地方：Exchange Core 有两个名字相近、但含义不同的操作。

1. `SUSPEND_USER`：暂停用户，将不活跃用户的 Profile 从 Core 中移除，以减少内存占用。
2. `BalanceAdjustmentType.SUSPEND`：余额调整类型，用来记录 Suspend 操作造成的账户余额变化。

源码注释明确说明：Suspend 用户前，应先使用 `BalanceAdjustmentType.SUSPEND` 将账户余额调整为 0；恢复用户时再将 Profile 合并回来。

[image](https://www.google.com/s2/favicons?domain=https://www.javadoc.io\&sz=32)

javadoc.io+1



## **1. 用一个完整例子理解**

假设 Alice 有 100 USDT，最初通过充值进入 Exchange Core。

**初始充值：**

```
adjustBalance(
    alice,
    USDT,
    100,
    ADJUSTMENT
);
```

RiskEngine 中的处理逻辑：

```
case ADJUSTMENT:
    adjustments.addToValue(currency, -amountDiff);
    break;
```

所以：

| 项目             | USDT  |
| -------------- | ----- |
| Alice 账户余额     | 100   |
| ordersBalances | 0     |
| adjustments    | -100  |
| suspends       | 0     |
| **全局合计**       | **0** |

这里的 `-100` 是充值调整项的反向记录。

## **2. Alice 暂停使用交易所**

假设 Alice 长期不活跃，系统准备将她的 Profile 从 Exchange Core 中移除。

首先将余额转出：

```
adjustBalance(
    alice,
    USDT,
    -100,
    SUSPEND
);
```

对应源码：

```
case SUSPEND:
    suspends.addToValue(currency, -amountDiff);
    break;
```

因为 `amountDiff = -100`，所以：

\\[ suspends = 0 - (-100) = 100 \\]

此时：

| 项目             | USDT  |
| -------------- | ----- |
| Alice 账户余额     | 0     |
| ordersBalances | 0     |
| adjustments    | -100  |
| suspends       | +100  |
| **全局合计**       | **0** |

然后执行：

```
SUSPEND_USER
```

将 Alice 的用户 Profile 移出 Core 的活跃用户数据结构。

关键点

Alice 的 100 USDT 并没有被销毁，而是已经转出 Core 的账户余额管理范围。`suspends = 100` 就是这个余额转出操作的反向统计记录。

## **3. Alice 再次回来交易**

假设 Alice 重新登录，系统需要恢复她的账户。

先恢复余额：

```
adjustBalance(
    alice,
    USDT,
    100,
    SUSPEND
);
```

那么：

\\[ suspends = 100 - 100 = 0 \\]

同时 Alice 的账户余额增加 100。

| 项目             | USDT  |
| -------------- | ----- |
| Alice 账户余额     | 100   |
| ordersBalances | 0     |
| adjustments    | -100  |
| suspends       | 0     |
| **全局合计**       | **0** |

然后执行：

```
RESUME_USER
```

恢复或合并 Alice 的 UserProfile。

## **4. 三种概念不要混淆**

| 概念               | 作用                           | 是否属于冻结资金 |
| ---------------- | ---------------------------- | -------- |
| `ordersBalances` | 未完成订单占用的资金                   | 是        |
| `suspends`       | Suspend 用户时转出 Core 账户余额的反向统计 | 否        |
| `SUSPEND_USER`   | 移除不活跃用户的 Profile             | 否        |

还有一个容易忽略的细节：`SUSPEND_USER` 本身并不负责扣除用户余额。余额归零和统计 `suspends` 是通过前面的 `BALANCE_ADJUSTMENT` 命令完成的。

**从交易所架构角度理解：**

这相当于 Exchange Core 为不活跃用户设计了一套轻量级的账户生命周期管理机制：

```
活跃用户
   |
   | 余额转出（SUSPEND adjustment）
   v
账户余额归零
   |
   | SUSPEND_USER
   v
移除内存中的 UserProfile
   |
   | 用户重新活跃
   v
恢复余额（SUSPEND adjustment）
   |
   | RESUME_USER
   v
恢复 / 合并 UserProfile
```

所以，`suspends` 本质上是一个**用于全局资产平衡校验的累计调整项**，而不是一个真正存储用户冻结资产的账户。它和你在交易所设计中考虑的冷数据用户账户归档、活跃账户内存化管理有相似之处。