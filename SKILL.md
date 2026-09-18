---
name: rabbitmq-mastery
description: >-
  RabbitMQ 生产级高可用架构、消息 100% 可靠性与事件驱动工程规范技能。
  基于 VMware RabbitMQ 官方生产指南与字节/Uber 高可靠消息实践。
  涵盖连接复用与 Channel 隔离模型、消息 100% 零丢失闭环 (Confirm + 3层持久化 + 手动 Ack 铁律)、
  消费端背压限流 (QoS Prefetch 防打崩)、死信队列 (DLX) 与毒丸死循环防护、消息体标准契约与消费幂等防重。
---

# RabbitMQ 生产级高可靠消息中间件工程规范技能 (RabbitMQ Mastery Skill)

## 概述 (Overview)

本技能定义了基于 **RabbitMQ** 进行微服务异步解耦、削峰填谷、高可靠事件驱动架构开发的权威工程标准。
严格遵循 VMware 官方生产指南及大厂可靠消息工程实践，深刻践行 **“连接全局复用，信道协程隔离；零丢失三层闭环，严禁自动应答；预取背压限流，死信拦截毒丸；消息契约唯一，消费自闭幂等”** 的架构哲学。

---

# 1. 连接与信道生命周期模型 (Connection vs Channel Architecture)

在 AMQP 0-9-1 协议中，**Connection（物理 TCP 连接）与 Channel（轻量级虚拟信道）** 的开销与并发语义有着本质区别：

```mermaid
graph TD
    Client["应用进程 / 容器"] --> Conn["全局单例 Connection (昂贵的 TCP 长连接，全进程复用)"]
    Conn --> Ch1["Channel 1 (工作线程 A 专享)"]
    Conn --> Ch2["Channel 2 (工作线程 B 专享)"]
    Conn --> Ch3["Channel 3 (工作协程 C 专享)"]
    
    Ch1 --> Broker["RabbitMQ Broker"]
    Ch2 --> Broker
    Ch3 --> Broker
```

### 1.1 黄金法则一：Connection 全局单例复用
- **Connection 是高成本资源**：握手过程包含 TCP 握手、TLS 协商、AMQP 协议认证、安全凭据校验，耗时高达数十毫秒，且 Broker 维护单个 Connection 需要占用 100KB~500KB 内存；
- **绝对禁止**：在每次发送消息或处理请求时动态创建并销毁 Connection；
- **标准实践**：整个服务进程/容器内部维护一个或极少数几个长连接，全局单例复用。

### 1.2 黄金法则二：Channel 线程/协程严格隔离
- **Channel 绝对线程不安全**：严禁多个线程或并发协程同时共享同一个 Channel 发送或接收消息，否则底层帧交织（Frame Interleaving）会导致协议序列错乱，触发致命的 `Channel.close (504 CHANNEL_ERROR)` 甚至崩溃；
- **标准实践**：每个工作线程、异步 Worker 或协程在使用时独立打开专用 Channel，处理完毕后归还池化或关闭。

---

# 2. 消息 100% 可靠性与零丢失闭环 (Zero Message Loss Pipeline)

在金融支付、订单履约等核心链路上，消息丢失是不可接受的严重故障。必须构建 **“生产端确认 + Broker 三层持久化 + 消费端手动应答”** 的三位一体闭环：

```mermaid
sequenceDiagram
    autonumber
    actor Prod as 生产者 (Producer)
    participant Broker as RabbitMQ Broker (集群)
    actor Cons as 消费者 (Consumer)
    participant DB as 业务数据库

    Note over Prod, Broker: 环节一: 生产端可靠投递
    Prod->>Broker: basicPublish (消息携带唯一 msg_id)
    Broker-->>Prod: Publisher Confirm (ACK: 已成功持久化到磁盘)

    Note over Broker: 环节二: Broker 三层落盘持久化<br/>Exchange(durable) + Queue(durable) + Message(deliveryMode=2)

    Note over Broker, Cons: 环节三: 消费端手动确认
    Broker->>Cons: push 消息 (单次拉取不超过 QoS 阈值)
    Cons->>DB: 开启本地事务，执行业务逻辑 + 幂等记录落库
    alt 业务处理与事务成功
        Cons->>Broker: basicAck (告诉 Broker 可以安全删除该消息)
    else 业务异常 (可重试)
        Cons->>Broker: basicNack (进入指数退避或死信队列)
    end
```

### 2.1 环节一：生产端确认机制 (Publisher Confirms)
- 严禁盲发消息（Fire-and-Forget）；
- 必须开启 `publisher-confirms`，只有在收到 Broker 明确返回的 `ACK` 后才判定发送成功；若收到 `NACK` 或超时，触发本地重发或持久化补偿表重试。

### 2.2 环节二：Broker 端三层持久化 (Three-Layer Durability)
必须同时满足以下三层持久化，缺一不可：
1. **Exchange 持久化**：`durable = true`；
2. **Queue 持久化**：`durable = true`；
3. **Message 持久化**：投递模式必须设置为 `deliveryMode = 2` (Persistent)。

### 2.3 环节三：消费端手动确认铁律 (Manual ACK - 绝对红线)
- **🚨 绝对禁止开启自动确认（`autoAck = true`）**：
  - 自动确认模式下，Broker 只要把消息推给消费者网络套接字，就会立即从队列中抹掉该消息。如果此时消费者进程崩溃、发生未捕获异常或断电，**消息将直接永久蒸发丢失**！
- **唯一正解：手动确认 (`autoAck = false`)**：
  - 必须在本地业务逻辑处理完成、**数据库事务成功提交后**，才显式调用 `basicAck`。

---

# 3. 消费端背压限流与防打崩 (QoS Prefetch & Backpressure)

RabbitMQ 默认采用推模式（Push Mode）。如果不加控制，Broker 会在瞬间将队列中积压的数十万条消息全量推给消费者！

### 3.1 强制配置 `basicQos(prefetchCount)`
- **灾难后果**：当消费者刚启动或网络恢复瞬间，数万条消息直接灌入内存，瞬间导致消费者内存溢出崩溃（OOM Killer），消费者重启后再次被灌爆，形成“反复重启死循环”；
- **生产级标杆配置**：
  - **单消费者 `prefetchCount` 推荐设置为 `50 ~ 100`**；
  - 含义：Broker 每次最多只能向该 Channel 推送 N 条未被 ACK 的消息。只有消费者处理完一批并发出 `basicAck` 后，Broker 才会继续推送下一批；
  - 真正实现“按能力消费与自动背压限流”。

---

# 4. 死信队列 (DLX) 与毒丸防死循环 (Dead Letter & Poison Messages)

### 4.1 警惕“毒丸消息”引发的无限死循环 (Poison Message Trap)
- **致命反模式**：
  ```python
  # ❌ 致命错误：无论什么异常，都无脑 requeue=True
  except Exception:
      channel.basic_nack(delivery_tag, requeue=True)
  ```
  如果消息体包含导致业务代码必抛异常的脏数据（称为“毒丸”），这行代码会使该消息被拒绝后立即重新插回队列头部，然后瞬间再次推送给消费者，再次崩溃，再次重新入队……**导致消费端 CPU 100% 卡死、日志每秒爆刷数万条**！

### 4.2 死信队列 (DLX) 标准救治架构
1. **重试上限控制**：结合 Redis 计数器或消息 Header 中的 `x-death`，重试最多 3 次；
2. **拒绝丢入死信**：达到重试上限或遇到不可恢复的非法参数时，显式调用：
   ```python
   # ✅ 正确做法：拒绝且不重新放回原队列，触发自动流入死信队列
   channel.basic_nack(delivery_tag=tag, requeue=False)
   ```
3. **死信交换机绑定**：队列声明时配置 `x-dead-letter-exchange` 和 `x-dead-letter-routing-key`，让死信进入独立的监控对账队列排查人工介入。

---

# 5. 消息体标准契约与消费幂等防重 (Schema & Idempotency)

网络抖动与超时重发是分布式环境的常态，“至少一次投递（At Least Once）”不可避免会导致重复消息：

### 5.1 标准消息体契约格式 (JSON Schema)
所有业务消息体必须包含统一的外层元数据包裹：
```json
{
  "trace_id": "01HZZ58YV6K0M2PQ3XYZ123456",
  "msg_id": "msg_order_created_100298",
  "event_type": "order.created",
  "timestamp": 1726646400,
  "payload": {
    "order_id": 100298,
    "user_id": 4567,
    "amount": 299.00
  }
}
```

### 5.2 消费端幂等防重设计
- **前置 Redis 幂等标记**：
  - 消费前执行 `SET "idemp:msg:" + msg_id 1 NX EX 86400`；
  - 如果返回失败，说明该消息已被处理过，直接执行 `basicAck` 丢弃重复投递，防止重复扣款；
- **底层数据库唯一约束**：
  - 本地事务中插入一条消费记录表 `consumed_messages (msg_id UNIQUE)`，利用数据库唯一索引保障绝对的事务级幂等。

---

# 6. RabbitMQ 规范审查 Checklist

- [ ] **连接复用**：Connection 是否为全局长连接复用？
- [ ] **信道隔离**：Channel 是否严格在单一线程/协程中独立使用，杜绝跨并发共享？
- [ ] **零丢失闭环**：是否同时开启了 Publisher Confirms + 交换机/队列/消息持久化 + 消费者手动 BasicAck？
- [ ] **严禁 autoAck**：消费者是否坚决杜绝了 `autoAck = true`？
- [ ] **QoS 限流**：消费者是否显式配置了 `basicQos(50~100)` 防止推爆内存？
- [ ] **防死循环**：消费失败时是否杜绝了无脑 `requeue=true`？是否接入了 DLX 死信队列？
- [ ] **消费幂等**：消息是否具有全局唯一 `msg_id`？消费端是否具备幂等防重机制？
