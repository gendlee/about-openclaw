# OpenClaw 介绍
## 开源 AI Agent 框架

---

# 第1页：什么是 OpenClaw？

**OpenClaw** 是一个开源的 AI Agent 框架

- 在本地硬件上运行个人 AI 助手
- 连接你已经在使用的消息应用
- MIT 许可证，完全开源

> "EXFOLIATE! EXFOLIATE!" — 一只太空龙虾 🦞

---

# 第2页：核心定位

## 自托管的 AI Agent 网关

- **自主运行**：不需要等待提示，主动解释目标、选择工具、使用记忆
- **多通道**：同时服务 WhatsApp、Telegram、Discord、iMessage
- **本地优先**：数据保留在自己的基础设施上
- **Agent 原生**：支持工具使用、会话、记忆、多 Agent 路由

---

# 第3页：工作原理

```
聊天应用 + 插件 → Gateway → Pi Agent
                          ↓
                    ├─ CLI
                    ├─ Web Control UI
                    ├─ macOS App
                    └─ iOS/Android Nodes
```

**Gateway** 是单一真相源：会话、路由、通道连接

---

# 第4页：支持的通道

| 通道 | 状态 |
|------|------|
| WhatsApp | ✅ WhatsApp Web (Baileys) |
| Telegram | ✅ Bot 支持 (grammY) |
| Discord | ✅ Bot 支持 |
| iMessage | ✅ macOS 本地集成 |
| Mattermost | 🔌 插件扩展 |
| 更多... | 持续增加 |

---

# 第5页：核心功能

## 多 Agent 路由
- 每个工作区或发送者隔离会话
- 直接聊天合并到共享 `main` 会话
- 群组聊天基于提及激活

## 媒体支持
- 图片、音频、文档收发
- 语音消息转录
- 流式响应和分块处理

---

# 第6页：Web 控制界面

## 浏览器仪表板

```bash
openclaw dashboard
```

- 聊天界面
- 配置管理
- 会话监控
- 节点管理

**默认地址**：http://127.0.0.1:18789/

---

# 第7页：移动节点

## iOS & Android 节点

- **配对**：安全连接 Gateway
- **Canvas**：可视化协作
- **相机/屏幕**：图像和录屏
- **位置服务**：基于位置的工作流
- **语音**：语音启用交互

---

# 第8页：快速开始

## 5 分钟上手

```bash
# 安装
npm install -g openclaw@latest

# 引导配置
openclaw onboard --install-daemon

# 检查状态
openclaw gateway status

# 打开仪表板
openclaw dashboard
```

---

# 第9页：ClawHub 技能市场

## 扩展能力

- **技能**：可复用的工具包
- **即插即用**：安装即可使用
- **社区驱动**：持续增长的生态系统

### 热门技能
- Home Assistant 集成
- CalDAV 日历
- R2 文件上传
- 3D 打印机控制

---

# 第10页：社区案例

## 真实应用场景

| 场景 | 描述 |
|------|------|
| 🛒 购物自动化 | 每周订餐、Tesco 购物 |
| 🏠 智能家居 | 空气净化器、扫地机器人控制 |
| 📊 开发工作流 | PR 审查、Jira 集成、Linear CLI |
| 🎙️ 语音应用 | 电话桥接、多语言转录 |
| 📱 移动开发 | 完整 iOS 应用开发到 TestFlight |

---

# 第11页：安全与隐私

## 数据主权

- **本地运行**：数据不离开你的机器
- **自托管**：完全控制基础设施
- **允许列表**：`channels.whatsapp.allowFrom` 限制访问
- **提及规则**：群组中需要 @提及才响应

---

# 第12页：为什么选择 OpenClaw？

## 差异化优势

| 特性 | OpenClaw | 其他方案 |
|------|----------|----------|
| 自托管 | ✅ | ❌ |
| 多通道 | ✅ 单一 Gateway | 通常单一 |
| 开源 | ✅ MIT | 闭源 |
| 本地数据 | ✅ | 云端 |
| Agent 原生 | ✅ | 聊天优先 |

## 适合谁？
开发者和高级用户，想要随时随地访问个人 AI 助手，同时保持数据控制权。

---

# 感谢

## 了解更多

- 🌐 官网：https://openclaw.ai
- 📚 文档：https://docs.openclaw.ai
- 💬 Discord：https://discord.gg/clawd
- 🐦 X/Twitter：@openclaw
- 🐙 GitHub：github.com/openclaw

**开源 · 自主 · 本地优先**
