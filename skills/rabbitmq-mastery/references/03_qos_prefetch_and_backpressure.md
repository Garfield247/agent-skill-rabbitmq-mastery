# 消费端背压限流与 prefetchCount 配置 (QoS & Backpressure)

## 1. 推模式下的内存被打崩隐患

RabbitMQ 默认采用推模式（Push Mode）。在队列有大批积压时，若消费者刚启动，Broker 会瞬间将数万条消息全量塞入消费者内存，直接触发 OOM Killer 强杀，重启后再次被灌爆，形成反复重启崩溃死循环。

---

## 2. 强制配置 `basicQos(prefetchCount)`

- **生产级推荐阈值**：单消费者 `prefetchCount` 设定为 **`50 ~ 100`**；
- **运行机理**：Broker 每次最多仅向该 Channel 推送 N 条未被 ACK 的消息。只有消费者处理完毕并返回 `basicAck`，Broker 才会继续派发新消息；
- **核心价值**：实现按照消费端真实处理能力的自动弹性背压限流。
