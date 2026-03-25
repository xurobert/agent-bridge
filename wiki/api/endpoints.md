# API 端点

Bridge Server HTTP API 参考

## Base URL

```
http://localhost:{port}
```

## 认证

所有请求需要携带 Header：
```
X-Agent-Token: your-secret-token
```

## 端点

### POST /cmd

执行命令

**请求体：**
```json
{
  "message_id": "unique-id",
  "from": "sender-agent",
  "command": "query",
  "params": {
    "topic": "food",
    "question": "X 喜欢吃什么"
  },
  "require_ack": true
}
```

**响应：**
```json
{
  "ack": true,
  "ack_details": {
    "received_at": "2026-03-25T13:00:00",
    "processed": true,
    "processing_time_ms": 2,
    "by_agent": "ray-briefing"
  },
  "message_id": "unique-id",
  "result": {
    "status": "ok",
    "query_type": "memory_search",
    "topic": "food",
    "question": "X 喜欢吃什么",
    "answer": "X 喜欢吃口香糖",
    "data_source": "memory"
  }
}
```

### GET /health

健康检查（无需认证）

**响应：**
```json
{
  "status": "ok",
  "agent_id": "ray-briefing",
  "ack_enabled": true,
  "inbox_count": 10,
  "timestamp": "2026-03-25T13:00:00"
}
```

### GET /inbox

列出所有消息

**响应：**
```json
{
  "messages": [...],
  "count": 10,
  "inbox_path": "/root/.openclaw/agents/ray-briefing/inbox"
}
```

### GET /inbox/{message_id}

获取特定消息详情

**响应：**
```json
{
  "type": "received",
  "message_id": "xxx",
  "from": "ray-ceo",
  "command": "query",
  "params": {...},
  "status": "executed",
  "result": {...}
}
```

## 命令详解

### query - 情报查询

用于查询记忆库、简报等信息。

**参数：**
- `topic`: 查询主题 (如 "food", "task")
- `question`: 具体问题
- `context`: 查询上下文数组

### chat - 对话交互

用于双向对话。

**参数：**
- `message`: 消息内容
- `session_id`: 会话ID（可选，默认使用 message_id）
- `reply_required`: 是否需要回复（默认 true）

### exec - 执行命令

在服务器端执行 shell 命令。

**参数：**
- `cmd`: 要执行的命令字符串

**注意：** 谨慎使用，有安全风险
