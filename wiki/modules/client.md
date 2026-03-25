# Bridge Client 模块

## 用途

Python 客户端，用于向其他 Agent 的 Bridge Server 发送命令。

## 职责

- 封装 HTTP 请求
- 处理 ACK 超时
- 记录审计日志
- 提供简洁的 API

## 使用方法

```python
from tools.bridge import send_command

# 发送命令
result = send_command(
    target="ray-briefing",
    command="query",
    params={"question": "X 喜欢吃什么"}
)
```

## 返回值

```python
{
  "success": True,
  "message_id": "xxx",
  "ack": {
    "received": True,
    "processed": True,
    "processing_time_ms": 2
  },
  "response": {...}  # 命令执行结果
}
```

## 配置

自动加载 `~/.openclaw/skills/agent-bridge/config.json`

## 日志

审计日志保存到 `~/.openclaw/logs/agent-bridge.log`
