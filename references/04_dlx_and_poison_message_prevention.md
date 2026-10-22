# 毒丸死循环防护与死信队列 DLX 架构 (Poison Messages & DLX)

## 1. 🚨 警惕“毒丸消息”引发的无限死循环

```python
# ❌ 绝命死穴：无论发生任何异常，都无脑 requeue=True
except Exception:
    channel.basic_nack(delivery_tag, requeue=True)
```

如果消息包含不可逆的脏数据（毒丸），导致业务代码必抛异常，该消息被拒绝后立即重新插入队列头部，瞬间再次推送、再次崩溃，导致 CPU 100% 打满、日志每秒暴刷数万条。

---

## 2. 死信队列 (DLX) 标准救治架构

1. **重试上限限制**：结合 Redis 计数器或消息 Header 的 `x-death`，最多重试 3 次；
2. **拒绝丢入死信**：超限后必须显式调用：
   ```python
   # ✅ 拒绝且不放回原队列，触发自动流入死信交换机
   channel.basic_nack(delivery_tag=tag, requeue=False)
   ```
3. **死信交换机声明**：队列绑定 `x-dead-letter-exchange` 和 `x-dead-letter-routing-key`，死信进入独立队列由人工介入审查。
