# 部署指南

生产环境部署 Agent Bridge

## 系统要求

- Python 3.8+
- 网络可访问（用于 Agent 间通信）
- 磁盘空间（用于 inbox 存储）

## 安装步骤

### 1. 克隆仓库

```bash
cd ~/.openclaw/skills
git clone https://github.com/xurobert/agent-bridge.git
cd agent-bridge
```

### 2. 安装依赖

```bash
pip install flask psutil requests
```

### 3. 配置

```bash
cp config.json.example config.json
# 编辑 config.json 设置你的 token 和 peers
```

### 4. 启动服务

```bash
# 使用 nohup 后台运行
nohup python3 tools/server.py --port 8080 --agent-id my-agent > /tmp/bridge.log 2>&1 &
echo $! > /tmp/bridge.pid
```

## 使用 Systemd（推荐）

创建服务文件 `/etc/systemd/system/agent-bridge.service`：

```ini
[Unit]
Description=Agent Bridge Server
After=network.target

[Service]
Type=simple
User=your-user
WorkingDirectory=/home/your-user/.openclaw/skills/agent-bridge
Environment=OPENCLAW_STATE_DIR=/home/your-user/.openclaw
ExecStart=/usr/bin/python3 tools/server.py --port 8080 --agent-id my-agent
Restart=always

[Install]
WantedBy=multi-user.target
```

启动服务：
```bash
sudo systemctl enable agent-bridge
sudo systemctl start agent-bridge
```

## 监控

### 查看日志
```bash
tail -f /tmp/bridge.log
```

### 健康检查
```bash
curl http://localhost:8080/health
```

### 查看 inbox
```bash
ls ~/.openclaw/agents/my-agent/inbox/
```
