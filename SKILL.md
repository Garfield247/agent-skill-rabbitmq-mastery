---
name: rabbitmq-mastery
description: >-
  RabbitMQ 生产级高可用架构、消息 100% 可靠性与事件驱动工程规范技能。
  当任务涉及 RabbitMQ/AMQP 消息生产消费、延迟/死信队列 (DLX)、Confirm/Ack 可靠投递或异步削峰解耦时自动激活。
  涵盖连接复用与 Channel 隔离模型、消息 100% 零丢失闭环 (Confirm + 3层持久化 + 手动 Ack 铁律)、
  消费端背压限流 (QoS Prefetch 防打崩)、死信队列 (DLX) 与毒丸死循环防护、消息体标准契约与消费幂等防重。
---

# RabbitMQ 生产级高可靠消息中间件工程规范 (RabbitMQ Mastery Skill)

本技能定义了基于 **RabbitMQ** 构建高性能异步解耦、削峰填谷与 100% 零丢失事件驱动架构时的核心门禁与渐进式手册索引。

---

## 1. 核心铁律与绝对红线 (Core Redlines)

1. 🚨 **Connection 单例复用与 Channel 协程隔离**：
   - 全局进程/容器只维护极少量的 Connection 单例长连接，严禁频繁新建销毁；
   - Channel 绝对非线程安全，**严禁跨线程/协程共享 Channel**，防止底层帧交织触发 504 错误。
2. 🚨 **消息零丢失三层闭环与严禁自动应答**：
   - 生产端必须开启 `Publisher Confirms`；Broker 端必须开启 Exchange、Queue 与 Message 三层持久化；
   - **坚决禁止消费端开启 `autoAck = true`**，必须在本地业务执行完毕且数据库事务提交后才显式 `basicAck`。
3. 🚨 **消费端背压限流门禁 (QoS Prefetch)**：
   - 必须显式配置 `basicQos(prefetchCount = 50~100)`，按能力弹性拉取，严禁无限制推送推爆内存 OOM。
4. 🚨 **毒丸死循环防护与死信队列 DLX**：
   - 消费异常时**严禁无脑 `requeue = true`**（防毒丸死循环打满 CPU）；
   - 必须设置重试次数上限（≤3 次），超限后调用 `basicNack(requeue = false)` 流入死信队列。
5. 🚨 **标准契约与消费幂等防重**：
   - 消息体统一封装 `trace_id`、`msg_id`；
   - 消费端通过 Redis 防重锁与数据库唯一索引保障绝对幂等。

---

## 2. 标准开发工作流 (Standard Workflow)

1. **拓扑声明**：声明持久化交换机、队列与绑定关系，并挂载 DLX 死信交换机；
2. **可靠发送**：通过长连接 Channel 发送持久化消息（`deliveryMode = 2`），监听 Confirm ACK；
3. **限流订阅**：消费者设置 `basicQos(50)` 后开始订阅；
4. **幂等执行**：核对 `msg_id` 防重，执行业务本地事务；
5. **显式应答**：事务成功后返回 `basicAck`，可恢复异常指数重试，超限转入死信。

---

## 3. 渐进式专业参考手册 (Progressive Disclosure References)

根据具体涉及的业务场景，**按需查阅 `references/` 目录下的专门规约**，严禁将全量子文档一次性无脑全部展开：

| 场景模块 | 参考子文档 | 核心涵盖规范 |
| :--- | :--- | :--- |
| **连接复用与信道隔离** | [01_connection_and_channel_isolation.md](references/01_connection_and_channel_isolation.md) | • Connection 全局单例模型<br>• Channel 线程/协程独立隔离防 504 帧交织崩溃 |
| **零丢失三位一体闭环** | [02_zero_loss_three_layer_pipeline.md](references/02_zero_loss_three_layer_pipeline.md) | • Publisher Confirms 生产端确认<br>• 交换机/队列/消息三层持久化<br>• 严禁 `autoAck = true` 手动应答铁律 |
| **QoS 背压与防打崩** | [03_qos_prefetch_and_backpressure.md](references/03_qos_prefetch_and_backpressure.md) | • 消息堆积推模式打爆消费者机理<br>• `basicQos(50~100)` 背压限流标准 |
| **死信队列与毒丸防护** | [04_dlx_and_poison_message_prevention.md](references/04_dlx_and_poison_message_prevention.md) | • 毒丸消息与无限死循环反模式剖析<br>• 重试上限与 `requeue = false` 自动入死信 |
| **消息契约与幂等防重** | [05_message_schema_and_idempotency.md](references/05_message_schema_and_idempotency.md) | • 业务消息标准 JSON 契约格式<br>• Redis 快速去重与数据库唯一索引双重幂等 |
