# 一、Kappa 架构  
> **Kappa Architecture：一切皆流，批处理 = 重放历史流**

**核心特征**

* 单一流处理管道（无 Batch Layer）
* 所有数据以 **append-only event log** 形式存在
* 需要重算 → **replay stream**

**非常适合**

* IoT / 设备遥测
* 实时指标 / 告警
* 行为事件分析  

# 二、Azure 原生 Kappa（IoT 场景典型） ⭐⭐⭐⭐⭐

## 1️⃣ 典型技术栈

```
IoT Device
   ↓
Azure IoT Hub / Event Hub
   ↓
Stream Analytics / Spark Structured Streaming
   ↓
Delta Lake (ADLS Gen2)
   ↓
Power BI / API / Alerting
```

---

## 2️⃣ 关键组件说明

### 🔹 数据入口（Event Log）

* **Azure IoT Hub**

  * MQTT / AMQP
  * 设备管理 + 安全
* **Azure Event Hub**

  * 高吞吐事件流
  * 天然 Kappa backbone

👉 Event Hub = **不可变日志**

---

### 🔹 流处理层（唯一计算逻辑）

#### 方案 A：Azure Stream Analytics

* SQL-like
* 窗口聚合（Tumbling / Hopping）
* **低代码**

#### 方案 B：Spark Structured Streaming（更偏工程）

* Exactly-once
* Watermark
* 状态管理

---

### 🔹 存储 & 重放

* **ADLS Gen2 + Delta**
* 保留原始事件流
* 支持 replay / backfill

---

### 🔹 实时消费

* Power BI 实时集
* Azure Monitor / Logic App 告警

---

## 3️⃣ 总结

> Azure 下 Kappa 架构通常以 Event Hub 作为事件日志，通过流式计算将数据持续写入 Delta Lake，实现可重放、可扩展的实时分析。

# 三、Microsoft Fabric 下的 Kappa 实现 

Fabric 是 **“Kappa 天然友好平台”**

---

## 1️⃣ Fabric 典型架构

```
IoT Device
  ↓
Eventstream (Kafka / Event Hub / MQTT)
  ↓
Fabric Eventstream
  ↓
Fabric Lakehouse (Delta)
  ↓
Direct Lake Semantic Model
  ↓
Power BI (Near Real-time)
```

---

## 2️⃣ 核心 Fabric 组件映射

| Kappa 角色          | Fabric 组件              |
| ----------------- | ---------------------- |
| Event Log         | Eventstream            |
| Stream Processing | Eventstream / Notebook |
| Immutable Store   | OneLake (Delta)        |
| Replay            | Notebook 读取历史 Delta    |
| Serving           | Direct Lake            |

---

## 3️⃣ 实时分析能力

* Eventstream 支持

  * Filtering
  * Aggregation
  * Window
* **不需要单独维护 Batch**
* 同一份 Delta 数据：

  * 实时
  * 历史
  * BI / ML

---
## 5️⃣ 总结

> 在 Microsoft Fabric 中，Eventstream + Lakehouse 天然符合 Kappa 架构，通过单一流处理管道同时满足实时与历史分析需求。

---

# 四、Snowflake 的 Kappa 实现（偏分析型实时）  
Snowflake 不是“纯流平台”，但**实时分析能力非常强**

---

## 1️⃣ 典型架构

```
IoT Device
  ↓
Kafka / Event Hub
  ↓
Snowpipe Streaming
  ↓
Snowflake Table
  ↓
Dynamic Table / Materialized View
  ↓
BI / Alert
```

---

## 2️⃣ 关键组件

### 🔹 Snowpipe Streaming

* 持续写入
* 秒级延迟
* 支持 Kafka Connector

### 🔹 动态表（Dynamic Tables）

* 类似流式物化视图
* 自动增量刷新

---

## 3️⃣ 重放 & 历史

* Kafka 保留历史
* Snowflake 支持 time travel
* **重算方式：重放 Kafka → Snowpipe**

---

## 4️⃣ 注意点

❌ Snowflake ≠ Stream Processor
✅ Snowflake = **实时分析终点**

---

## 5️⃣ 总结

> Snowflake 通常作为 Kappa 架构中的实时分析与 Serving 层，通过 Snowpipe Streaming 实现低延迟数据摄取。

## Notes  
在 Snowflake 的流数据场景中（通常配合 Snowpipe Streaming 或 Kafka Connector 使用），Kafka 是一个**分布式流式处理平台**。
Kafka 是**基于磁盘的持久化存储**，它把数据像日志一样顺序写入磁盘，即使消费者读过了，数据依然还在，直到过期。  

在 Snowflake 的流架构中：  

*   **Kafka** 是**带有时效性的“数据磁带”**，负责暂存和传输。
*   **保留时长**由配置决定（如 7 天），过期自动删除。
*   **重放/回溯**是利用 Kafka 的**Offset 机制**，让消费者重新读取历史数据，这是数据修复和补录的利器。

如果使用 **Snowpipe Streaming**，它内部已经封装了这种 Kafka 消费逻辑，通常只需要在 Snowflake 侧管理数据的加载，而不需要手动去操作 Kafka 的 Offset。  
  

---
# 五、三者对比总结

| 平台        | Event Log   | 流处理                    | 重放      | 优势     |
| --------- | ----------- | ---------------------- | ------- | ------ |
| Azure     | Event Hub   | ASA / Spark            | ADLS    | 原生 IoT |
| Fabric    | Eventstream | Eventstream / Notebook | OneLake | 一体化    |
| Snowflake | Kafka       | 外部流处理                  | Kafka   | 分析性能   |

---  


