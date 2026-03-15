# TOOLS-md-design.md

## 用途

记录工作区特定的工具配置，如 SSH 主机、摄像头名称、TTS 偏好等。

## 内容示例

```markdown
# TOOLS.md - Local Notes

## SSH
- home-server → 192.168.1.100, user: admin

## TTS
- Preferred voice: "Nova"
- Default speaker: Kitchen HomePod

## Cameras
- living-room → Main area, 180° wide angle
- front-door → Entrance, motion-triggered
```

## 何时修改

- 添加新的工具或服务时
- 环境配置发生变化时
- 需要记录新的凭证或端点时

## 最佳实践

- 只记录 workspace 特定的配置
- 通用配置放在 skills 中
- 敏感信息注意保护（虽然这个文件在 workspace 内）
