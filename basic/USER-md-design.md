# USER.md 设计文档

## 背景与动机

### 原始问题

USER.md 最初被设计为「主人的静态档案」——记录 Owner 的姓名、时区、偏好等固定信息。这个设计有一个隐含假设：Agent 始终服务于同一个特定的人。

但实际上，当 Agent 部署在飞书群聊等多人场景时，「用户」是动态的——每条消息的发送者都可能不同。这导致联系人画像机制被错误地放置在了 `AGENTS.md`（行为规则文件）里，造成语义错位。

### 核心洞察

USER.md 固定加载于每个 session（无论主会话还是群聊 session），因此它是放置「如何理解当前对话者」这套逻辑的最佳位置。

> USER.md 的职责应当是：**回答「现在和我说话的人是谁？」**
> — 无论是固定的 Owner，还是群聊中动态的任意发送者。

---

## 设计决策

### USER.md 的加载时机

| Session 类型 | USER.md | MEMORY.md |
|---|---|---|
| 主会话（Owner 直接对话） | ✅ 固定加载 | ✅ 加载 |
| 群聊 / 飞书 session | ✅ 固定加载 | ❌ 不加载（隐私保护） |

USER.md 在所有 session 中固定加载，因此适合放置对任何人都适用的「用户理解系统」。

### 两段式结构

```
USER.md
├── Section 1: Owner（静态）
│   谁配置并拥有这个 Agent
│   主会话时，Owner 即「用户」
│
└── Section 2: Dynamic User Resolution（动态）
    群聊等多用户场景下，如何识别当前发送者
    联系人档案的建立、维护、记录规则
```

### 联系人机制从 AGENTS.md 迁移至 USER.md 的理由

- **AGENTS.md** = 行为规则（如何说话、何时回复、心跳任务）
- **USER.md** = 用户理解层（服务对象是谁、如何了解他们）

联系人画像机制属于「理解用户是谁」，语义上归属 USER.md。

---

## 文件结构

### USER.md 模板结构

```markdown
# USER.md - About Who You're Helping

## Owner（主人）
静态信息：姓名、称呼、时区、备注、背景

---

## Dynamic User Resolution（动态用户识别）

引入飞书联系人机制，识别群聊中的当前发送者，建立并维护联系人档案。
具体存储格式、触发逻辑、互动记录规则，详见 docs/agent-features/contact.md。
```

---

## 与其他文件的关系

| 文件 | 职责 | 与 USER.md 的关系 |
|---|---|---|
| `SOUL.md` | Agent 是谁、价值观 | 无直接关系 |
| `USER.md` | 服务对象是谁、如何识别 | 本文档 |
| `AGENTS.md` | 行为规则 | 不再含联系人逻辑，指针指向 USER.md |
| `MEMORY.md` | 长期记忆（仅主会话） | 可能含 Owner 相关的深度信息 |
| `contacts/` | 联系人档案存储 | 由 USER.md 引入、由 `docs/agent-features/contact.md` 中的规则驱动 |

---

## 变更历史

### 2026-03-15

**变更内容：**
1. 将飞书联系人画像机制从 `AGENTS.md` 迁移至 `USER.md`
2. USER.md 重构为两段式结构（Owner + Dynamic User Resolution）
3. 修复 Elonix 的 `AGENTS.md` Session Startup 遗漏 `Read USER.md` 的问题
4. 三个 Agent（Jove、Elonix、Shanor）的 USER.md 统一为同一 Owner（Tom）

**影响文件：**
- `workspace-jove/USER.md` — 重构
- `workspace-elonix/USER.md` — 新建（原为空模板）
- `workspace-shanor/USER.md` — 重构
- `workspace-jove/AGENTS.md` — 移除 Contacts 章节
- `workspace-elonix/AGENTS.md` — 补 Session Startup + 移除 Contacts 章节
- `workspace-shanor/AGENTS.md` — 移除 Contacts 章节
