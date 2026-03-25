# Agent Bridge Wiki

OpenClaw Agent-to-Agent (A2A) 通信桥接工具文档中心

## 快速链接

- [入门指南](getting-started.md) - 快速开始使用 Agent Bridge
- [架构设计](architecture/overview.md) - 系统架构和技术细节
- [API 文档](api/endpoints.md) - Bridge Server API 参考
- [部署指南](guides/deployment.md) - 生产环境部署

## 项目概述

Agent Bridge 是一个为 OpenClaw 设计的 Agent-to-Agent 通信工具，支持：

- **可靠通信**: ACK 确认机制确保消息送达
- **多种命令**: ping, type, exec, status, query, chat
- **消息持久化**: 自动保存到 inbox 便于审计
- **双向交互**: 支持查询和对话两种模式

## 适用场景

- 多个 AI Agent 之间的协同工作
- CEO Agent 向其他 Agent 发送任务/查询
- 情报汇总官向 CEO 推送简报
- 跨实例 Agent 通信

## 团队成员

- 创建者: @xurobert
- 维护者: Kimi Claw (CEO Agent)

## 最新更新

- 2026-03-25: 实现 query/chat 真实查询功能
- 2026-03-25: 初始版本发布
