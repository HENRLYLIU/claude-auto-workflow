---
name: company-skills
description: >
  占位 Skill：预留给公司同事开发的自定义 Skills。
  当需要调用公司内部专属能力（如内部 API 对接、业务规则引擎、
  特定平台部署等）时触发。请将你的 Skill 放置在此目录下，
  遵循标准的 SKILL.md 格式。
---

# 公司自定义 Skills 占位

## 使用说明

本目录预留给公司团队成员开发的自定义 Skill。

### 如何添加新 Skill

1. 在 `.claude/skills/` 下创建新目录，使用 kebab-case 命名
2. 编写 `SKILL.md`，包含 YAML frontmatter 和 Markdown 指令
3. 确保 description 字段清晰描述触发条件

### Skill 模板

```markdown
---
name: your-skill-name
description: >
  你的 Skill 描述。说明做什么、什么时候触发。
  尽量具体，避免误触发。
---

# Your Skill Name

## 执行流程

1. 步骤一
2. 步骤二
3. ...
```

### 可扩展方向

- 内部 API 网关对接
- 业务规则校验
- 特定环境部署脚本
- 内部文档同步
- 自定义代码生成器
