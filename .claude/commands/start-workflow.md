---
description: >
  启动 AI 自动化工作流全流程：需求解析 → 规范生成 → 开发 → 审查 → 测试 → 归档。
  接受自然语言需求描述或 URL 链接作为输入。
allowed-tools: Read, Write, Edit, Bash, Grep, Glob, WebFetch
user_invocable: true
---

# 🚀 AI 自动工作流

**输入内容：** $ARGUMENTS

---

按以下步骤顺序执行，每步完成后输出简短摘要再进入下一步。
如果任何步骤失败，暂停并在终端报告问题，不要跳过。

## Step 1：需求解析

判断输入内容的类型：

```bash
INPUT="$ARGUMENTS"
if echo "$INPUT" | grep -qE '^https?://'; then
  echo "🔗 检测到 URL，使用 chrome-cdp skill 解析"
  # 调用 chrome-cdp skill 读取 URL 内容，提取需求
else
  echo "💬 自然语言输入，直接进入规范生成"
fi
```

- 包含 URL → 先调用 **chrome-cdp** skill 提取需求内容，再进入 Step 2
- 自然语言 → 直接进入 Step 2

## Step 2：规范生成

调用 **spec-writer** skill：
- 读取 .claude/ 下的规范文件
- 自动检测技术栈
- 一次性生成 `requirements.md` + `design.md` + `tasks.md`
- 保存到 `specs/{project-name}-{YYYYMMDD}/`

完成后确认三个文件都已生成再继续。

## Step 3：开发执行

调用 **dev-executor** skill：
- 按 tasks.md 顺序逐个执行开发任务
- 每个 task 完成后用 sed 更新 tasks.md 打勾
- 所有开发 task 完成后进入 Step 4

## Step 4：代码审查

调用 **review-orchestrator** skill：
- 检查 smux/tmux-bridge 是否可用
- 可用 → 通过 tmux-bridge 调度 Codex review，最多 2 轮
- 不可用 → 自行 review 代码质量和安全性
- 发现安全问题 → 使用 Telegram reply 工具通知，等待回复"同意"后继续

## Step 5：测试验证

调用 **test-runner** skill：
- 自动检测测试框架（Jest/Vitest/pytest/go test/cargo test 等）
- 编写并执行 spec 测试
- 执行 E2E 测试（如果项目配置了 Playwright/Cypress）
- 生成 test-report.md
- 测试失败 → 返回 Step 3 修复后重测

## Step 6：归档

调用 **archiver** skill：
- 确认 specs/ 目录文件完整
- 更新 README.md 迭代记录
- git diff 检测是否涉及架构变更
- 是 → 增量更新 .claude/ 规范文件
- 否 → 跳过
- 输出完成摘要

---

## ⚠️ 铁律

- 遇到安全问题必须等 Telegram 审批，收到"同意"才能继续
- 每个 task 完成必须更新 tasks.md 状态
- 所有需求描述用中文，代码注释用英文
- 任何步骤失败都暂停报告，不静默跳过
