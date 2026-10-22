# 消息 100% 零丢失三位一体闭环 (Zero Message Loss Pipeline)

## 1. 零丢失三位一体闭环架构

```text
生产端 Publisher Confirms
  ↓
Broker 磁盘三层持久化 (Exchange + Queue + Message deliveryMode=2)
  ↓
消费端事务提交后显式 BasicAck (严禁 autoAck)
```

---

## 2. 三大核心环节

1. **生产端确认 (Publisher Confirms)**：
   - 严禁盲发消息（Fire-and-Forget）；
   - 必须等待收到 Broker 的 `ACK` 才算成功，收到 `NACK` 或超时触发重发补偿。
2. **Broker 三层持久化**：
   - Exchange 声明 `durable = true`；
   - Queue 声明 `durable = true`；
   - 消息投递模式 `deliveryMode = 2` (Persistent)。
3. **消费端手动确认 (Manual ACK - 绝对红线)**：
   - **🚨 绝对禁止开启 `autoAck = true`**：自动确认模式下消息刚推到套接字就会从队列抹除，若消费者随后崩溃，消息将永久蒸发丢失；
   - **唯一正解**：业务执行完毕且数据库事务成功提交后，才显式调用 `basicAck`。
