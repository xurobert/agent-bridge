# Agent Bridge

OpenClaw Agent-to-Agent (A2A) 通信桥接工具

## 功能

- **Bridge Server**: HTTP 服务端接收命令
- **Bridge Client**: Python 客户端发送命令
- **命令类型**: ping, type, exec, status, query, chat
- **ACK 确认**: 可靠消息传递
- **消息持久化**: 自动保存到 inbox

## 安装

```bash
cd ~/.openclaw/skills
git clone https://github.com/xurobert/agent-bridge.git
```

## 使用

### 启动 Bridge Server

```bash
python3 tools/server.py --port 8080 --agent-id my-agent
```

### 发送命令

```python
from tools.bridge import send_command

result = send_command(
    target="ray-briefing",
    command="query",
    params={
        "topic": "food",
        "question": "X 喜欢吃什么"
    }
)
```

## 配置

复制 `config.json.example` 到 `config.json` 并填写：

```json
{
  "agent_id": "my-agent",
  "bridge_auth_token": "your-secret-token",
  "peers": {
    "other-agent": "http://localhost:8081"
  }
}
```

## License

MIT
