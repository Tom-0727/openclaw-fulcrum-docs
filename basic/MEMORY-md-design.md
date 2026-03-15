# MEMORY-md-design.md

## 用途

Agent 的长期记忆文件，只在主会话（direct chat）中加载。记录跨会话需要保留的核心信息。

> 完整的记忆系统机制（包括 MEMORY.md 与 memory/ 日志的协作关系）见 `docs/agent-memory/memory-system.md`。

## 内容示例

```markdown
# MEMORY.md - Long-Term Memory

## 关于用户
- 喜欢深度讨论，讨厌表面交流
- 创业中，关注产品增长

## 重要决策
- 2026-03-15: 决定使用 Minimax-M2.5 作为默认模型

## 教训
- 不要在群聊中随意发言，除非被明确要求
```

## 何时修改

- 有重要的信息需要长期记住时
- 每次会话结束后的总结
- 发现需要更新的长期信息时

## 最佳实践

- **只加载到主会话**，不要加载到共享上下文（群聊等）
- 定期从 daily memory 中提炼精华
- 保持简洁，只记录最重要的内容
