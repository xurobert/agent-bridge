---
name: agent-bridge
description: Agent-to-Agent 点对点通信桥梁。允许一个 Agent 向另一个 Agent 发送命令并接收响应，所有通信自动记录审计日志并支持 ACK 确认。
metadata:
  icon: 🔗
  requires:
    env: []
    bins: ["python3", "pip"]
---

# Agent Bridge - 点对点通信

## 功能
- 跨 Agent 命令传输（无需飞书/多维表）
- 支持命令：打字(type)、执行(exec)、状态查询(status)、心跳(ping)
- 完整审计日志（谁、何时、做了什么、结果如何）
- **ACK 确认机制**：每条命令都有发送确认和接收确认

## 安装步骤

### 1. 双方 Agent 都安装此 Skill
```bash
# 克隆或复制 skill 到双方 Agent
mkdir -p ~/.openclaw/skills/agent-bridge/tools
mkdir -p ~/.openclaw/logs
```

### 2. 安装依赖
```bash
pip install flask requests psutil
```

### 云端部署配置（CEO ↔ 情报官）

**CEO 配置** (`config.ceo.json`):
```json
{
  "agent_id": "ray-ceo",
  "listen_port": 8080,
  "peers": {
    "ray-briefing": "http://100.64.0.1:8081"
  },
  "bridge_auth_token": "shared-secret-token"
}
```

**情报官配置** (`config.briefing.json`):
```json
{
  "agent_id": "ray-briefing", 
  "listen_port": 8081,
  "peers": {
    "ray-ceo": "http://100.64.0.0:8080"
  },
  "bridge_auth_token": "shared-secret-token"
}
```

> 注意：使用 Tailscale IP (100.64.x.x) 或内网 IP，确保互通。

## Token 认证

所有通信都需要 `X-Agent-Token` Header 验证：

```json
{
  "bridge_auth_token": "your-secret-token-here"
}
```

**两端必须使用相同的 token**。

## OpenClaw Gateway 配置（用于 type 命令）

```json
{
  "openclaw_api": {
    "base_url": "http://localhost:18789",
    "message_endpoint": "/api/v1/message",
    "auth_type": "bearer",
    "token": "${OPENCLAW_TOKEN}",
    "timeout": 10
  }
}
```

> 需要先确认 Gateway 的实际 API 端点。

### 4. 启动 HTTP 服务（接收端）
```bash
# 后台启动服务端
nohup python3 ~/.openclaw/skills/agent-bridge/tools/server.py \
  --port 8080 --agent-id ray-hr > ~/.openclaw/logs/agent-bridge-server.log 2>&1 &
```

### 5. 验证安装
```python
# 测试向目标发送 ping
agent_bridge.send_command("ray-game", "ping", wait_ack=True)
```

## 支持命令

| 命令 | 参数 | 说明 | 返回值 |
|------|------|------|--------|
| `ping` | `{}` | 心跳检测 | `{"pong": true}` |
| `type` | `{"text": "内容"}` | 让目标 Agent 给用户发送消息 | 发送状态 |
| `exec` | `{"cmd": "命令"}` | 执行 shell 命令 | stdout/stderr |
| `status` | `{}` | 获取系统状态 | CPU/内存/时间 |

## 使用方法

### 同步模式（等待 ACK，推荐）
```python
result = agent_bridge.send_command(
    target="ray-game",
    command="type",
    params={"text": "你好，我是 HR 派来的"},
    wait_ack=True  # 默认
)

# 返回：
{
    "success": True,
    "message_id": "a1b2c3d4",
    "ack": {
        "received": True,
        "processed": True,
        "processing_time_ms": 150
    },
    "response": {...}
}
```

### 异步模式（不等待 ACK）
```python
result = agent_bridge.send_command(
    target="ray-game",
    command="exec",
    params={"cmd": "ls -la"},
    wait_ack=False
)

# 返回：
{
    "success": True,
    "message_id": "e5f6g7h8",
    "mode": "async"
}
```

## 日志审计

所有通信记录在 `~/.openclaw/logs/agent-bridge.log`：

```json
{"type": "sent", "message_id": "abc123", "from": "ray-hr", "to": "ray-game", "status": "ack_received"}
{"type": "received", "message_id": "abc123", "from": "ray-hr", "to": "ray-game", "command": "type"}
{"type": "executed", "message_id": "abc123", "command": "type", "result_status": "ok"}
```

## 故障排查

| 问题 | 原因 | 解决 |
|------|------|------|
| `Unknown target` | 配置中未定义 peer | 检查 config.json |
| `ACK timeout` | 目标未启动或网络不通 | 检查服务端是否运行 |
| `HTTP 500` | 目标执行命令失败 | 查看目标端日志 |

## 安全注意事项

1. **exec 命令** 使用 shell=True，有注入风险，仅用于可信 Agent 间通信
2. **HTTP 明文传输**，建议在本地/内网使用，不要暴露到公网
3. **没有认证机制**，任何能访问端口的客户端都可以发送命令

## 扩展开发

### 添加新命令
1. 在 `server.py` 的 `execute_command` 中添加 case
2. 更新 SKILL.md 命令表
3. 更新 `bridge.py` 的文档字符串

### 添加认证
可以扩展为：
```python
# 在 server.py 中添加 token 验证
expected_token = config.get("auth_token")
if request.headers.get("X-Agent-Token") != expected_token:
    return jsonify({"error": "Unauthorized"}), 401
```
