# 入门指南

快速开始使用 Agent Bridge

## 安装

```bash
cd ~/.openclaw/skills
git clone https://github.com/xurobert/agent-bridge.git
```

## 配置

1. 复制示例配置：
```bash
cd agent-bridge
cp config.json.example config.json
```

2. 编辑 `config.json`：
```json
{
  "agent_id": "my-agent",
  "bridge_auth_token": "your-secret-token",
  "peers": {
    "ray-ceo": "http://localhost:8080",
    "ray-briefing": "http://localhost:8081"
  }
}
```

## 启动 Bridge Server

```bash
python3 tools/server.py --port 8080 --agent-id my-agent
```

## 发送第一个命令

```python
from tools.bridge import send_command

# 发送 ping 命令
result = send_command(
    target="ray-briefing",
    command="ping"
)
print(result)  # {'pong': True}

# 发送查询
result = send_command(
    target="ray-briefing",
    command="query",
    params={
        "topic": "food",
        "question": "X 喜欢吃什么"
    }
)
print(result['answer'])  # X 喜欢吃口香糖
```

## 下一步

- 阅读 [架构设计](architecture/overview.md) 了解工作原理
- 查看 [API 文档](api/endpoints.md) 了解所有命令
