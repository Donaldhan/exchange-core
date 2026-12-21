`org.eclipse.collections.impl.map.mutable.primitive.IntObjectHashMap<V>` 是 Eclipse Collections 提供的**原生 int → 对象映射表**。

它可以理解为 JDK `HashMap<Integer, V>` 的一种高性能替代实现：Key 使用 `int` 原生类型存储，不需要将整数包装成 `Integer`；底层采用开放寻址（Open Addressing）哈希表，而不是 `HashMap` 那种数组桶加链表/红黑树的结构。

结合你正在研究的 exchange-core，重点要理解它的三个价值：

1. 减少大量整数 Key 的装箱、拆箱和对象分配。
2. 通过连续数组存储 Key 和 Value，改善缓存局部性。
3. 用开放寻址和探测算法完成查找、插入和删除，减少额外节点对象。

exchange-core 的 `pom.xml` 使用的是 Eclipse Collections **11.0.0**，因此下面以这个版本的 API 为基准，而不是拿最新版的行为直接套用。

[image](https://www.google.com/s2/favicons?domain=https://eclipse.dev\&sz=32)

11.0.0)+1



## **一、类定位与整体结构**

```
public class IntObjectHashMap<V>
        implements MutableIntObjectMap<V>, Externalizable
```

它实现了 `MutableIntObjectMap<V>`，提供可修改的原生 int Key 映射。

常见使用方式：

```
IntObjectHashMap<String> map = new IntObjectHashMap<>();

map.put(1001, "Alice");
map.put(1002, "Bob");

String value = map.get(1001);

boolean exists = map.containsKey(1001);

map.remove(1002);
```

与 JDK 的写法对比：

```
Map<Integer, String> map = new HashMap<>();
map.put(1001, "Alice");
```

两者在业务语义上接近，但底层存储和内存开销不同。

| 对比项      | HashMap            | IntObjectHashMap |
| -------- | ------------------ | ---------------- |
| Key 类型   | `Integer` 对象       | 原生 `int`         |
| Value 类型 | 对象引用               | 对象引用             |
| Key 存储   | Node 中的 Integer 引用 | 原生 int 数组        |
| Value 存储 | Node 中的对象引用        | 对象数组             |
| 冲突处理     | 链表 / 红黑树           | 开放寻址             |
| 节点对象     | 通常每个映射有 Node       | 不需要独立映射节点        |
| 并发安全     | 非线程安全              | 非线程安全            |

它并不是一个线程安全 Map。如果多个线程同时修改同一个实例，需要外部同步，或者使用它提供的 `asSynchronized()` 包装视图。

## **二、核心数据结构：开放寻址**

Eclipse Collections 的 Primitive Map 使用开放寻址和二次探测（Quadratic Probing）。

[image](https://www.google.com/s2/favicons?domain=https://github.com\&sz=32)

GitHub



理解它，首先需要知道底层不是：

```
HashMap
  |
  v
Node[] 
  |
  +--> Node(Integer key, Value)
  |
  +--> Node(Integer key, Value)
```

而是类似下面这种结构：

**IntObjectHashMap 的逻辑存储结构**

**int[] keys**

1001

1002

空槽位

1005

**Object[] values**

"Alice"

"Bob"

空槽位

"Charlie"

示意图：两个数组通过相同下标关联 Key 和 Value，并非源码中的固定槽位示例。

例如：

```
keys[0]   = 1001
values[0] = Alice

keys[1]   = 1002
values[1] = Bob

keys[2]   = 1005
values[2] = Charlie
```

Key 和 Value 通过数组下标关联。

这种设计省去了每个映射单独分配 Node 对象的成本。

### **2.1 Hash 定位**

插入 Key 时，首先根据 Key 计算哈希值，再映射到数组范围内的初始槽位。

概念上：

```
int index = hash(key) & mask;
```

这里的 `mask` 是容量对应的掩码（当容量为 2 的幂时可以用位运算取模）。

### **2.2 Hash 冲突与二次探测**

假设两个 Key 计算出的初始槽位相同：

```
key=1001 -> index=3
key=1005 -> index=3
```

第一个 Key 占用槽位 3。

第二个 Key 发生冲突，不能像链表 HashMap 一样创建一个 Node 挂在槽位 3 上，而是继续寻找其他可用槽位。

二次探测的概念形式：

```
index = (index + probeStep) & mask;
probeStep++;
```

具体探测序列由实现中的探测逻辑决定，不应把这段示意代码当作源码原文。

这样可以在同一数组中找到新的位置。

### **2.3 为什么采用开放寻址？**

优势主要是：

- 不需要额外的 Node 对象。
- 减少对象指针跳转。
- Key 连续存储。
- Value 引用连续存储。
- 对 CPU Cache 更友好。

对于大量整数 Key 的查询场景，这种实现通常具有不错的性能。

但它也有代价：当哈希表越来越满时，探测次数会增加，查找性能会下降。

## **三、核心操作的执行逻辑**

### **3.1 put：插入或更新**

```
map.put(1001, "Alice");
```

逻辑可以理解为：

```
put(key, value)
      |
      v
计算 key 的 hash
      |
      v
计算初始槽位
      |
      v
检查当前槽位
      |
      +---- 槽位为空 ------> 写入 key/value
      |
      +---- key 相同 ------> 更新 value
      |
      +---- key 不同 ------> 二次探测
                              |
                              v
                          找到可用槽位
                              |
                              v
                          写入 key/value
```

如果容量不足，哈希表需要扩容，并重新计算已有元素的槽位。

注意：扩容不仅仅是复制数组，因为数组长度改变后，原来元素的位置可能不再适用，需要重新哈希（Rehash）。

### **3.2 get：查询**

```
String value = map.get(1001);
```

查询过程：

```
get(key)
   |
   v
计算 hash
   |
   v
定位初始槽位
   |
   v
检查 key 是否匹配
   |
   +---- 匹配 ------> 返回 value
   |
   +---- 不匹配
          |
          v
       继续探测
          |
          +---- 找到 key ------> 返回 value
          |
          +---- 遇到真正的空槽位 --> 返回 null
```

平均情况下，查询时间复杂度为 O(1)，但发生大量哈希冲突时，探测次数会增加。

### **3.3 containsKey：判断 Key 是否存在**

```
boolean exists = map.containsKey(1001);
```

它与 `get()` 的区别是：

- `get()` 返回 Value。
- `containsKey()` 判断 Key 是否存在。

当业务允许 Value 为 `null` 时，不能简单用 `get(key) == null` 判断 Key 是否不存在，应使用 `containsKey()`。

### **3.4 remove：删除**

开放寻址结构中的删除比插入和查询更复杂。

假设：

```
槽位 3：Key A
槽位 4：Key B
槽位 5：Key C
```

这三个 Key 因为哈希冲突，被放在连续探测位置。

如果直接清空槽位 4：

```
槽位 3：Key A
槽位 4：空
槽位 5：Key C
```

那么查找 Key C 时，可能在槽位 4 就认为 Key 不存在，无法继续找到槽位 5 的元素。

所以开放寻址哈希表需要区分：

- 从未使用过的空槽位。
- 曾经使用过、后来被删除的槽位。

后者通常称为 Tombstone（删除标记）。

```
remove(key)
    |
    v
找到 key 对应槽位
    |
    v
标记为已删除
    |
    v
size--
```

查询遇到删除标记时，仍然需要继续探测；查询遇到真正的空槽位时，才可以确定 Key 不存在。

### **3.5 compact：压缩和清理**

Eclipse Collections 11.0.0 的 `IntObjectHashMap` 提供：

```
map.compact();
```

官方文档描述其作用是重新哈希所有元素，使用能够容纳当前元素的较小存储结构，并清理删除标记。

[image](https://www.google.com/s2/favicons?domain=https://eclipse.dev\&sz=32)

11.0.0)



可以理解为：

```
原始 Map
  |
  +-- 有效元素
  +-- 已删除槽位
  +-- 未使用槽位
          |
          v
       compact()
          |
          v
     创建更紧凑的数组
          |
          v
     重新放置有效元素
          |
          v
     清除删除标记
```

它适合在大量删除之后进行整理，但不适合在每次删除之后都调用，因为重新哈希本身需要成本。

## **四、重要 API 与适用场景**

| API                           | 作用              | 使用场景       |
| ----------------------------- | --------------- | ---------- |
| `put(int, V)`                 | 插入或更新           | 建立映射       |
| `get(int)`                    | 查询 Value        | 根据 ID 获取对象 |
| `containsKey(int)`            | 判断 Key 是否存在     | 判断映射是否建立   |
| `remove(int)`                 | 删除映射            | 移除元素       |
| `clear()`                     | 清空 Map          | 重置状态       |
| `size()`                      | 获取元素数量          | 统计映射规模     |
| `isEmpty()`                   | 是否为空            | 空状态判断      |
| `getIfAbsent(int, Function0)` | 不存在时执行函数并放入     | 惰性创建对象     |
| `getIfAbsentPut(int, V)`      | 不存在时放入默认对象      | 缓存初始化      |
| `forEachKeyValue(...)`        | 遍历 Key/Value    | 批量处理映射     |
| `keysView()`                  | 获取 Key 的视图      | 遍历 Key     |
| `keyValuesView()`             | 获取 Key/Value 视图 | 遍历映射       |
| `compact()`                   | 压缩并清理删除标记       | 大量删除之后整理   |

其他值得注意的特性：

- 支持 `Externalizable`，可以通过 Java 外部化机制进行序列化。
- 支持 `asSynchronized()`，提供同步包装视图。
- 支持 `asUnmodifiable()`，提供不可修改视图。
- 实现了 Eclipse Collections 的 `RichIterable` 相关接口，因此具有丰富的集合操作能力。

  [image](https://www.google.com/s2/favicons?domain=https://eclipse.dev\&sz=32)

  11.0.0)+1



## **五、结合 exchange-core：它到底用在哪里？**

这部分很重要，因为可以把集合实现和撮合引擎联系起来。

在你的 exchange-core 源码中，`MatchingEngineRouter` 明确使用了：

```
import org.eclipse.collections.impl.map.mutable.primitive.IntObjectHashMap;
```

定义：

```
private final IntObjectHashMap<IOrderBook> orderBooks;
```

也就是说：

**IntObjectHashMap 在这里维护 Symbol ID 到 OrderBook 的映射关系。**

### **5.1 创建订单簿映射表**

没有 Snapshot 时：

```
this.orderBooks = new IntObjectHashMap<>();
```

创建一个空的订单簿 Map。

如果存在 Snapshot，则通过：

```
final IntObjectHashMap<IOrderBook> ob =
    SerializationUtils.readIntHashMap(
        bytesIn,
        bytes -> IOrderBook.create(
            bytes,
            objectsPool,
            eventsHelper,
            loggingCfg));
```

恢复订单簿映射表。

这里不仅恢复 Map 的 Key/Value 关系，还通过 `IOrderBook.create()` 恢复具体的订单簿对象。

### **5.2 添加交易对**

在 `MatchingEngineRouter#addSymbol()` 中：

```
if (orderBooks.get(spec.symbolId) == null) {
    orderBooks.put(
        spec.symbolId,
        orderBookFactory.create(
            spec,
            objectsPool,
            eventsHelper,
            loggingCfg));
} else {
    log.warn(
        "OrderBook for symbol id={} already exists!",
        spec.symbolId);
}
```

逻辑非常直观：

```
新增交易对
    |
    v
获取 symbolId
    |
    v
orderBooks.get(symbolId)
    |
    +---- 不存在
    |       |
    |       v
    |    创建 OrderBook
    |       |
    |       v
    |    orderBooks.put(symbolId, orderBook)
    |
    +---- 已存在
            |
            v
         记录警告
```

### **5.3 撮合时获取订单簿**

在 `MatchingEngineRouter#processMatchingCommand()` 中：

```
final IOrderBook orderBook =
    orderBooks.get(cmd.symbol);

if (orderBook == null) {
    cmd.resultCode =
        CommandResultCode.MATCHING_INVALID_ORDER_BOOK_ID;
} else {
    cmd.resultCode =
        IOrderBook.processCommand(orderBook, cmd);
}
```

每条需要进入撮合引擎的命令，都可以通过 `cmd.symbol` 快速定位对应订单簿。

例如：

```
cmd.symbol = 1001
       |
       v
orderBooks.get(1001)
       |
       v
获取 ETH/USDT OrderBook
       |
       v
IOrderBook.processCommand()
       |
       v
订单簿执行撮合
```

这里的 Key 使用 `int` 类型，正好对应交易对的 `symbolId`。

如果使用 `HashMap<Integer, IOrderBook>`，就需要处理 Integer 包装对象；使用 `IntObjectHashMap` 可以避免这部分 Key 装箱开销。

### **5.4 Snapshot 序列化**

`MatchingEngineRouter#writeMarshallable()`：

```
// write orderBooks
SerializationUtils.marshallIntHashMap(
    orderBooks,
    bytes);
```

恢复时：

```
SerializationUtils.readIntHashMap(...)
```

所以它不仅承担运行时的订单簿查找，还参与订单簿状态的 Snapshot 持久化与恢复。

**IntObjectHashMap 在 MatchingEngineRouter 中的完整职责**

**IntObjectHashMap**

symbolId → IOrderBook

**运行时**

addSymbol 创建订单簿

processMatchingCommand 查询订单簿

RESET 清空订单簿映射

**持久化**

marshallIntHashMap 序列化

readIntHashMap 反序列化

恢复订单簿对象

### **5.5 为什么这个 Map 对撮合引擎很合适？**

MatchingEngineRouter 的主要职责是按 Symbol 分片，每个 Router 负责自己分片内的交易对。

它的核心访问模式是：

```
IOrderBook orderBook = orderBooks.get(cmd.symbol);
```

这是一个非常高频的整数 Key 查询场景。

相比普通 `HashMap<Integer, IOrderBook>`，`IntObjectHashMap` 的优势在于：

1. 不需要为 Key 额外创建 Integer 包装对象。
2. 不需要为每个映射分配 HashMap Node。
3. Key 和 Value 通过数组下标关联，减少指针跳转。
4. 对高频 Symbol → OrderBook 查找更友好。

此外，`MatchingEngineRouter` 内部持有自己的 `orderBooks`，并由对应的 Matching Engine 处理线程访问。这里采用非线程安全 Map，符合单个处理器拥有和维护本地状态的设计思路。

这并不意味着 `IntObjectHashMap` 自身提供了线程安全保证，而是上层处理器架构承担了访问隔离。

## **六、使用时需要注意的问题**

| 问题         | 说明                           |
| ---------- | ---------------------------- |
| 线程安全       | 默认不是线程安全的，不能无保护地并发修改         |
| 哈希冲突       | 冲突越多，探测次数越多                  |
| 容量管理       | 需要避免长期处于高负载状态                |
| 删除标记       | 大量删除可能增加探测成本                 |
| 压缩成本       | `compact()` 会重新哈希，不适合高频调用    |
| Value 生命周期 | Map 删除映射不代表 Value 对象自动销毁     |
| 序列化        | Map 序列化与 Value 对象序列化需要分别保证正确 |

特别是最后一点：在 exchange-core 中，`IntObjectHashMap` 本身只是容器。真正需要恢复的是容器中每一个 `IOrderBook` 的内部状态，而不是只恢复 Symbol ID 与对象引用的关系。

## **七、总结**

我认为理解这个类，抓住四个关键词就足够了：

| 关键词               | 核心含义                       |
| ----------------- | -------------------------- |
| Primitive         | Key 使用原生 int，避免 Integer 装箱 |
| Open Addressing   | 数组内解决 Hash 冲突，不使用独立 Node   |
| Quadratic Probing | 通过探测序列寻找可用槽位               |
| Rehash            | 扩容、压缩时重新计算元素位置             |

**从 exchange-core 的架构角度来看：**

`IntObjectHashMap` 不是一个复杂的业务组件，而是撮合引擎底层的高性能数据结构。它负责把 `symbolId` 快速映射到 `IOrderBook`，支撑订单簿的创建、查询、清理，以及 Snapshot 序列化与恢复。

它体现的设计思路值得借鉴：

**在高频交易核心路径中，优先采用原生类型、连续内存布局和低对象分配的数据结构，减少 GC 压力和不必要的内存访问。**

官方参考：

- [IntObjectHashMap 11.0.0 API 文档](https://eclipse.dev/collections/javadoc/11.0.0/org/eclipse/collections/impl/map/mutable/primitive/IntObjectHashMap.html?utm_source=chatgpt.com)
- [Eclipse Collections：Collection Containers 与 Primitive Maps](https://github.com/eclipse-collections/eclipse-collections/blob/master/docs/2-Collection_Containers.adoc?utm_source=chatgpt.com)