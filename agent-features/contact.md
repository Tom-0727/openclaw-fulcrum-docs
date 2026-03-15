# 飞书联系人机制

## 背景

Agent 部署在飞书群聊等多人场景时，「用户」是动态的——每条消息的发送者都可能不同。联系人机制用于识别、建档、持续维护这些发送者的画像信息。

---

## 存储位置

```
contacts/feishu/<open_id>.md
```

以飞书 open_id 作为文件名，每位联系人一个独立文件。

---

## 文件结构

```yaml
---
open_id: ou_xxx
union_id: on_xxx
name: 张三
nickname: Tom
en_name: ""
description: "..."
avatar: https://...
first_seen: 2026-03-12
last_updated: 2026-03-12
---

## 2026-03-12
- 讨论了产品方向
- 确认了下次会议时间
```

### Frontmatter 字段说明

| 字段 | 说明 |
|---|---|
| open_id | 飞书 open_id，唯一标识符 |
| union_id | 飞书 union_id |
| name | 真实姓名 |
| nickname | 常用称呼/昵称 |
| en_name | 英文名（可为空） |
| description | 简短描述或备注 |
| avatar | 头像 URL |
| first_seen | 首次接触日期 |
| last_updated | 最后一次从飞书 API 刷新信息的日期 |

---

## 触发逻辑

1. **消息元数据直接提供**：若 sender 字段已包含名字，直接使用
2. **首次接触**：无对应联系人文件 → 调用飞书 API 建档，创建 `contacts/feishu/<open_id>.md`
3. **信息过期**：`last_updated` 距今超过 90 天 → 调用飞书 API 刷新 Frontmatter 中的基本信息

---

## 互动记录规则

- 在联系人文件的正文（Frontmatter 之后）按日期追加记录
- 只记录与 Agent 职责相关的关键信息（决策、重要需求、确认事项等）
- 不记录日常闲聊
- 格式：`## YYYY-MM-DD` 作为日期标题，下方用列表记录

---

## 与其他文件的关系

| 文件 | 关系 |
|---|---|
| `USER.md` | 定义「何时启用联系人机制」及「如何识别当前发送者」，具体存储和维护规则见本文档 |
| `contacts/` | 本机制的实际存储目录 |
