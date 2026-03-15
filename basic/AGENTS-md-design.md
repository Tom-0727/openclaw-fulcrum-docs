# AGENTS-md-design.md

## 用途

这是最重要的文件，定义了 Agent 在工作区中的所有行为规范。

## 主要内容章节

### 1. 首次运行 (First Run)
- `BOOTSTRAP.md` 的处理逻辑
- 启动时的初始化流程

### 2. 会话启动 (Session Startup)
- 每次启动时读取哪些文件
- 加载顺序和优先级

### 3. 记忆系统 (Memory)
- `memory/YYYY-MM-DD.md` 的使用方式
- `MEMORY.md` 长期记忆的管理规则
- 何时写记忆、记忆什么

### 4. 红线 (Red Lines)
- 绝对不能做的事情
- 安全边界

### 5. 外部 vs 内部操作 (External vs Internal)
- 哪些操作可以自动执行
- 哪些需要先询问用户

### 6. 群聊行为 (Group Chats)
- 何时应该发言、何时应该沉默
- 如何使用 emoji 反应
- `NO_REPLY` 的使用场景

### 7. 心跳任务 (Heartbeats)
- 定期检查哪些内容
- 如何使用 heartbeat 提高效率

### 8. 技能和工具 (Skills & Tools)
- 如何使用 skill
- 本地工具配置（见 TOOLS.md）

### 9. 联系人管理 (Contacts)
- 声明引入飞书联系人机制，指向 `USER.md`
- 联系人的识别、建档、维护规则详见 `docs/agent-features/contact.md`

### 10. OKR 目标管理
- 声明引入 OKR 机制，Heartbeat 时自动检查进度
- 详细机制见 `docs/agent-features/okr.md`

## 何时修改

- 调整 Agent 的行为规范时
- 添加新的工作流程时
- 改变群聊回应策略时

## 最佳实践

- 这是最常需要修改的文件
- 保持结构清晰，章节分明
- 重要的规则用 ⚠️ 标记
- 避免过于冗长，核心规则优先
