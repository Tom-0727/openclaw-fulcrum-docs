# workspace-filesystem.md

本文介绍 OpenClaw 中每个 Agent 的 workspace 目录结构、各文件的用途，以及修改的最佳实践。

---

## 目录结构概览

```
~/.openclaw/workspace/           # 主 Agent (main) 的工作区
~/.openclaw/workspace-jove/      # Jove Agent 的工作区
~/.openclaw/workspace-elonix/    # Elonix Agent 的工作区
~/.openclaw/workspace-shanor/    # Shanor Agent 的工作区

每个工作区目录下可能包含：
├── AGENTS.md          # 核心：工作区规则和行为配置
├── SOUL.md            # 核心：Agent 的身份和人格
├── USER.md            # 核心：当前用户/主人的信息
├── IDENTITY.md        # 核心：Agent 的身份标识（名字、emoji 等）
├── TOOLS.md           # 可选：本地工具/环境的具体配置
├── HEARTBEAT.md       # 可选：心跳任务清单
├── MEMORY.md          # 可选：长期记忆（仅主会话加载）
├── BOOTSTRAP.md       # 可选：首次运行的引导脚本（用完即删）
├── memory/            # 目录：每日记忆文件
├── contacts/          # 目录：联系人信息
├── okr/               # 目录：OKR 目标管理
└── .openclaw/         # 目录：内部状态（勿手动修改）
```

---

## 其他目录说明

### contacts/ —— 联系人

存储飞书等渠道的联系人信息，详见 `docs/agent-features/contact.md`。

```
contacts/feishu/ou_xxx.md
```

### okr/ —— OKR 目标管理

存储目标管理相关文件，详见 `docs/agent-features/okr.md`。

### .openclaw/ —— 内部状态

**不要手动修改**，包含：
- workspace-state.json（工作区状态）
- 其他运行时状态

---

## 修改的最佳实践

### 1. 修改优先级

| 文件 | 修改频率 | 风险 |
|------|---------|------|
| AGENTS.md | 高 | 中 |
| SOUL.md | 中 | 低 |
| USER.md | 中 | 低 |
| TOOLS.md | 低 | 低 |
| HEARTBEAT.md | 低 | 低 |
| MEMORY.md | 中 | 中 |
| memory/ | 高 | 低 |

### 2. 修改流程

1. **先备份**：复杂修改前可以 commit 一下
2. **小步迭代**：每次只改一个文件的一个部分
3. **验证效果**：通过对话测试行为是否符合预期
4. **更新文档**：如果改了规则，更新相应的说明

### 3. 常见修改场景

#### 场景 A：改变 Agent 的群聊行为
→ 修改 `AGENTS.md` 中的 `### 💬 Know When to Speak!` 部分

#### 场景 B：给 Agent 设定新身份
→ 修改 `SOUL.md` + `IDENTITY.md`

#### 场景 C：记录新的用户偏好
→ 修改 `USER.md`

#### 场景 D：添加定期检查任务
→ 修改 `HEARTBEAT.md`

#### 场景 E：Agent 需要记住重要信息
→ 创建或更新 `memory/YYYY-MM-DD.md`
→ 提炼到 `MEMORY.md`

### 4. 注意事项

- **敏感信息**：不要在 workspace 文件中记录密码、API Key 等敏感信息
- **主会话 vs 共享上下文**：`MEMORY.md` 只在主会话加载，群聊不应该看到用户的私人信息
- **保持简洁**：文件太大会增加 token 消耗和加载时间
- **删除 BOOTSTRAP**：引导完成后务必删除

---

## 相关资源

- OpenClaw 官方文档：https://docs.openclaw.ai
- AGENTS.md 模板：~/.npm-global/lib/node_modules/openclaw/docs/reference/templates/AGENTS.md
- SOUL.md 模板：~/.npm-global/lib/node_modules/openclaw/docs/reference/templates/SOUL.md
