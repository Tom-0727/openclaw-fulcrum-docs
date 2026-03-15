# OKR 目标管理机制

## 概述

每个 Agent workspace 内置 OKR 机制，用于追踪阶段性目标与关键结果。Agent 会在每次 Heartbeat 时自动检查进度，并在目标处于风险或阻塞状态时主动通知 Owner。

三个 workspace（jove、elonix、shanor）均使用相同的 OKR 机制。

---

## 文件结构

```
okr/
└── current.md    # 当前周期的 OKR（唯一活跃文件）
```

### current.md 结构

```yaml
---
cycle: Q2-2026
start: 2026-04-01
end: 2026-06-30
status: active
objective: 完成 XX 产品的 MVP 并完成首轮用户验证
---

# Key Results

## KR1：完成核心功能开发
- status: active
- target: 5个核心功能上线
- current: 2/5
- notes: 登录、数据看板已完成

## KR2：获得首批种子用户
- status: at_risk
- target: 100 名注册用户
- current: 12
- notes: 拉新渠道尚未打通

## KR3：用户访谈
- status: blocked
- target: 完成 10 次用户深度访谈
- current: 0
- notes: 等待产品原型稳定后才能邀请用户
```

### Frontmatter 字段说明

| 字段 | 说明 |
|---|---|
| cycle | 周期标识，如 `Q2-2026`、`2026-W12` |
| start | 周期开始日期 |
| end | 周期结束日期 |
| status | 当前 OKR 整体状态（见下方状态定义） |
| objective | 本周期的目标（Objective），一句话描述 |

### 状态定义

| 状态 | 含义 |
|---|---|
| `empty` | 尚未设置 OKR |
| `active` | 进行中，进度正常 |
| `at_risk` | 存在风险，需要关注或调整 |
| `blocked` | 被外部因素阻塞，需要 Owner 介入 |
| `completed` | 本周期结束，已归档 |

---

## 设置与更新

### 设置 OKR

对 Agent 说：

```
Set OKR: {objective}
```

Agent 会引导设定 KR 并填写 `okr/current.md`。

### 更新进度

Agent 在 Heartbeat 时会自动更新可感知的进度，也可以直接告诉 Agent 进展，Agent 会更新对应 KR 的 `current` 字段。

---

## Heartbeat 集成

OKR 检查内置于每个 workspace 的 `HEARTBEAT.md` 中，每次心跳触发时自动执行：

1. 读取 `okr/current.md`
2. 检查整体状态：
   - `status: empty` → 提示 Owner 是否要设置 OKR
   - `status: active` → 逐个检查 KR 进度
3. 识别问题并响应：
   - `at_risk` → 优先处理相关任务，或通知 Owner
   - `blocked` → 立即升级，向 Owner 说明阻塞详情
4. 周期结束检查：
   - 若今天 >= `end` 日期 → 生成周期总结报告，将 current.md 归档
5. 更新 `current.md` 中的进度变更

### Heartbeat 优先级顺序

当多项任务竞争时，Agent 按以下顺序处理：

1. Blocked KRs（立即升级）
2. At-risk KRs（优先处理）
3. 常规 Heartbeat 检查
4. 主动工作（记忆维护等）

---

## 归档机制

当 OKR 周期结束后，Agent 会：
- 生成本周期的总结报告
- 将 `current.md` 的内容转移至归档（建议路径：`okr/archive/YYYY-QX.md`）
- 重置 `current.md` 为空模板，等待下一周期设置

---

## 与其他文件的关系

| 文件 | 关系 |
|---|---|
| `HEARTBEAT.md` | 定义 OKR 检查的触发逻辑和优先级排序 |
| `AGENTS.md` | 声明引入 OKR 机制，指向本文档 |
| `okr/current.md` | 实际存储当前周期的 Objective 和 Key Results |
