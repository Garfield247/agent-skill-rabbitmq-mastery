# 消息标准契约与消费端幂等防重 (Schema & Idempotency)

## 1. 业务消息体标准契约 (JSON Schema)

所有业务消息必须具备标准外层元数据包装：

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

---

## 2. 消费端两级幂等防重设计

网络重发不可避免，消费者必须实现绝对幂等：
1. **前置 Redis 快速去重**：
   - 消费前执行 `SET "idemp:msg:" + msg_id 1 NX EX 86400`；
   - 写入失败说明已在处理或已完成，直接 `basicAck` 丢弃重复消息；
2. **底层数据库唯一约束**：
   - 本地事务中插入 `consumed_messages (msg_id UNIQUE)` 消费记录表，利用 DB 唯一索引保障事务级绝对幂等。
