# HEARTBEAT-md-design.md

## 用途

定义 Agent 在心跳触发时应该检查的任务。

## 内容示例

```markdown
# HEARTBEAT.md

## 定期任务
- 检查邮件（每天 2 次）
- 检查日历（每天 2 次）
- 检查天气（如果用户可能外出）

## 保持空文件
# Keep this file empty (or with only comments) to skip heartbeat API calls.
```

## 何时修改

- 需要添加定期自动检查的任务时
- 不需要心跳检查时，保持文件为空或仅有注释

## 最佳实践

- 任务列表要简短，避免 token 消耗
- 使用状态文件（`memory/heartbeat-state.json`）跟踪检查频率
- 区分需要立即通知的任务和可以批量处理的任务
