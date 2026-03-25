# 架构设计

Agent Bridge 系统架构概述

## 整体架构

```
┌─────────────┐      HTTP POST      ┌─────────────┐
│   CEO Agent │ ──────────────────> │   Bridge    │
│  (Client)   │   /cmd endpoint     │   Server    │
└─────────────┘                     └──────┬──────┘
                                           │
                                           │ execute
                                           │ command
                                           ▼
                                    ┌─────────────┐
                                    │   Inbox     │
                                    │  Storage    │
                                    └─────────────┘
```

## 核心组件

### 1. Bridge Server (`server.py`)

- HTTP 服务端，监听指定端口
- 接收命令并执行
- 返回 ACK 确认
- 持久化消息到 inbox

### 2. Bridge Client (`bridge.py`)

- Python 客户端类
- 封装 HTTP 请求
- 处理 ACK 超时
- 记录审计日志

### 3. 轮询工具 (`agent-bridge-poller.py`)

- 定期检查 inbox
- 处理待发送消息
- 转发到目标 Agent

## 数据流

```
1. 发送方 ──POST /cmd──> Bridge Server
2. Server ──save──────> Inbox
3. Server ──execute───> Command Handler
4. Server ──ACK───────> 发送方
```

## 支持的命令

| 命令 | 用途 | 参数 |
|------|------|------|
| `ping` | 心跳检测 | - |
| `type` | 发送消息 | `text` |
| `exec` | 执行命令 | `cmd` |
| `status` | 状态查询 | - |
| `query` | 情报查询 | `topic`, `question`, `context` |
| `chat` | 对话交互 | `message`, `session_id` |

## 安全设计

- Token 认证 (`X-Agent-Token` header)
- 消息持久化防丢失
- ACK 确认机制
- 超时重试支持

## 目录结构

```
~/.openclaw/agents/{agent_id}/
├── inbox/           # 接收的消息
├── outbox/          # 待发送的消息
└── sent/            # 已发送的消息
```
