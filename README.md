# Claude Auto Workflow

> 🤖 AI 24h 数字员工 — 基于 Claude Code Skills 的全自动开发工作流

Telegram 发消息 → Claude Code 自动完成需求分析 → 设计 → 开发 → 审查 → 测试 → 归档。

## ✨ 核心特性

- **不限技术栈**：自动检测 Node.js / Python / Go / Rust / Java / Ruby / PHP
- **一条消息启动**：通过 Telegram 或 `/start-workflow` 触发全流程
- **spec-writer 合成 Skill**：一次性生成 requirements + design + tasks 三件套
- **真实 Codex Review**：通过 smux tmux-bridge 调度 Codex 审查，最多 2 轮
- **安全卡点**：安全问题自动 TG 通知，必须人工审批才能继续
- **分层归档**：git diff 检测架构变更，按需增量更新 .claude/ 规范
- **优雅降级**：smux 未安装则跳过 Codex review，E2E 框架未配置则跳过

## 🚀 快速开始

### 前置条件

| 工具                                                                   | 必需    | 用途                    |
| ---------------------------------------------------------------------- | ------- | ----------------------- |
| [Claude Code](https://docs.anthropic.com/en/docs/claude-code/overview) | ✅ 是   | 运行 Skills 和 Commands |
| [Telegram 插件](https://github.com/anthropics/claude-plugins-official) | ✅ 是   | 消息驱动 + 安全审批通知 |
| [smux](https://github.com/ShawnPana/smux/)                             | ⚡ 推荐 | 调度 Codex 做代码审查   |
| Codex CLI                                                              | ⚡ 推荐 | 代码审查 + 测试执行     |
| Git                                                                    | ⚡ 推荐 | diff 检测架构变更       |

### 安装（3 步）

```bash
# 1. 克隆到你的项目
git clone https://github.com/HENRLYLIU/claude-auto-workflow.git /tmp/caw
cp -r /tmp/caw/.claude /path/to/your-project/
mkdir -p /path/to/your-project/specs

# 2. 根据你的项目编辑规范模板
cd /path/to/your-project
vim .claude/ARCHITECTURE.md   # 填入你的技术栈和架构
vim .claude/SECURITY.md       # 填入你的安全要求
vim .claude/CODING_GUIDELINES.md  # 填入你的编码规范

# 3. 启动 Claude Code（带 Telegram Channel）
claude --channels plugin:telegram@claude-plugins-official
```

### 使用

```bash
# 方式 1：在 Claude Code 终端中使用 slash command
/start-workflow 实现用户注册功能，支持邮箱和手机号，需要发送验证码

# 方式 2：传入 Jira/GitHub URL
/start-workflow https://your-company.atlassian.net/browse/PROJ-123

# 方式 3：直接从 Telegram 发消息给 bot
# （需要先完成 Telegram 插件的 pairing 配置）
```

## 📐 工作流

```
TG 消息 → 需求解析 → spec-writer → dev-executor → review → test → archive
              │                           │              │
         URL → WebFetch/CDP          sed 打勾 tasks.md   │
         NL → 直接处理                                    │
                                                    安全问题？
                                                    ├─ 是 → TG reply 通知 → 等审批
                                                    └─ 否 → 继续
```

## 📁 目录结构

```
your-project/
├── .claude/
│   ├── CLAUDE.md                        # 主入口（自动加载 + 技术栈检测脚本）
│   ├── ARCHITECTURE.md                  # 架构规范（需根据项目填写）
│   ├── SECURITY.md                      # 安全规范（需根据项目填写）
│   ├── CODING_GUIDELINES.md             # 编码规范（需根据项目填写）
│   ├── settings.json                    # 权限白名单 + 黑名单
│   ├── commands/
│   │   └── start-workflow.md            # /start-workflow 入口命令
│   └── skills/
│       ├── spec-writer/SKILL.md         # 一次生成 req + design + tasks
│       ├── chrome-cdp/SKILL.md          # URL 解析（WebFetch 优先，CDP 可选）
│       ├── dev-executor/SKILL.md        # 逐 task 开发 + sed 打勾
│       ├── review-orchestrator/SKILL.md # tmux-bridge 调度 Codex review
│       ├── test-runner/SKILL.md         # 自动检测框架 + 执行测试
│       ├── archiver/SKILL.md            # git diff 归档 + 规范增量更新
│       └── _company-skills/SKILL.md     # 占位：你的团队自定义 Skills
├── specs/                               # 需求迭代存档（自动创建子目录）
│   └── user-auth-20260401/
│       ├── requirements.md
│       ├── design.md
│       ├── tasks.md
│       └── test-report.md
└── tests/                               # 测试目录
```

## 🔧 各 Skill 执行逻辑

| Skill               | 可执行命令                          | 降级策略                   |
| ------------------- | ----------------------------------- | -------------------------- |
| spec-writer         | `mkdir -p specs/`, 文件写入         | 无依赖，始终可用           |
| chrome-cdp          | WebFetch → MCP CDP → `curl` 兜底    | 三级降级，始终能获取内容   |
| dev-executor        | `sed -i` 更新 tasks.md，`$LINT_CMD` | lint 工具缺失则跳过        |
| review-orchestrator | `tmux-bridge read/message/keys`     | smux 未装则跳过 review     |
| test-runner         | `$TEST_CMD`, `$COV_CMD`, `$E2E_CMD` | 自动检测框架，无框架则跳过 |
| archiver            | `git diff`, `sed`, 文件追加         | 无 git 则用文件时间戳比较  |

## 🔌 扩展自定义 Skill

```bash
mkdir .claude/skills/your-skill-name
```

```markdown
---
name: your-skill-name
description: >
  描述做什么 + 什么时候触发。越具体越好，避免误触发。
---

# Your Skill

## Step 1：...

## Step 2：...
```

## ❓ FAQ

**Q：没有安装 smux/Codex 能用吗？**
可以。review-orchestrator 会检测 `tmux-bridge` 命令是否存在，不存在则跳过 Codex review，由 Claude Code 自行检查代码质量后直接进入测试阶段。

**Q：不用 Telegram 能用吗？**
可以。直接在 Claude Code 终端中使用 `/start-workflow` 命令即可。安全审批环节会在终端提示而非 TG 通知。

**Q：支持哪些语言和框架？**
自动检测 Node.js（npm/pnpm/yarn/bun）、Python（pip/uv/poetry）、Go、Rust、Java、Ruby、PHP。测试框架自动检测 Jest/Vitest/Mocha/pytest/go test/cargo test/Playwright/Cypress。

**Q：三个规范模板需要填写吗？**
建议根据你的项目填写。留空也能运行——Skills 会使用通用最佳实践。但填写后 Claude 生成的代码会更贴合你的项目约定。

## 📄 License

MIT
