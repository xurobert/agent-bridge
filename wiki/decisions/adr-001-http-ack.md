# ADR-001: 使用 HTTP + ACK 实现 Agent 间通信

**状态**: Accepted  
**日期**: 2026-03-25  
**决策人**: @xurobert, Kimi Claw

## 背景

Ray-Corp 需要多个 AI Agent 之间进行可靠通信：
- CEO Agent 需要向情报汇总官发送查询
- 情报汇总官需要向 CEO 推送简报
- 各 Agent 分布在不同实例（云端/本地）

## 考虑方案

### 方案 A: WebSocket 长连接
- 优点：实时双向通信
- 缺点：需要维护连接状态，复杂度高

### 方案 B: 消息队列 (Redis/RabbitMQ)
- 优点：解耦，支持持久化
- 缺点：需要额外部署中间件

### 方案 C: HTTP + ACK (选中)
- 优点：简单，无额外依赖，易于调试
- 缺点：需要轮询或客户端主动查询

## 决策

采用 **方案 C: HTTP + ACK**

每个 Agent 启动一个 HTTP Server (Bridge Server)，其他 Agent 通过 HTTP POST 发送命令，接收 ACK 确认。

## 实现细节

- 协议：HTTP/1.1
- 格式：JSON
- 认证：X-Agent-Token Header
- 端口：每个 Agent 独立端口（如 8080, 8081）

## 后果

**正面**：
- 实现简单，易于理解
- 无额外依赖
- 消息自动持久化到 inbox

**负面**：
- 非实时，需要轮询或主动查询
- type 命令（发送消息）需要额外处理

## 后续

已实现 6 种命令：ping, type, exec, status, query, chat
