# Bridge Server 模块

## 用途

HTTP 服务端，接收并处理来自其他 Agent 的命令。

## 职责

- 监听 HTTP 请求
- 验证 Token 认证
- 执行命令并返回结果
- 持久化消息到 inbox
- 返回 ACK 确认

## 关键文件

| 文件 | 用途 |
|------|------|
| `server.py` | 主服务程序 |
| `config.json` | 配置文件 |

## 依赖

- Flask: Web 框架
- psutil: 系统状态查询
- requests: HTTP 客户端

## 启动方式

```bash
python3 tools/server.py --port 8080 --agent-id my-agent
```

## 配置项

```json
{
  "agent_id": "my-agent",
  "bridge_auth_token": "secret",
  "peers": {
    "other-agent": "http://localhost:8081"
  }
}
```

## 已知问题

- type 命令需要 Gateway HTTP API 支持，当前未完全实现
