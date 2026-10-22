# 连接与信道隔离模型 (Connection vs Channel Architecture)

## 1. Connection 全局单例复用

- **Connection 是昂贵 TCP 资源**：握手包含 TLS 协商与 AMQP 认证，耗时几十毫秒且单个连接占用 100~500KB 内存；
- **绝对禁止**：在每次发送消息或接口调用时临时新建/销毁 Connection；
- **标准实践**：整个进程/容器维护单个长连接，全局单例复用。

---

## 2. Channel 线程/协程严格隔离

- **Channel 绝对线程不安全**：严禁多个并发线程或协程共享同一个 Channel 发送/消费消息。多协程并发写入会导致底层帧交织错乱（Frame Interleaving），直接触发致命的 `Channel.close (504 CHANNEL_ERROR)`；
- **标准实践**：每个工作线程或协程独立打开专属 Channel，处理完毕后关闭或归还池化。
