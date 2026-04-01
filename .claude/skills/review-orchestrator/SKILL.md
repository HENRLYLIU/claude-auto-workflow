---
name: review-orchestrator
description: >
  代码审查调度器：通过 smux tmux-bridge 调度 Codex 进行代码 review，最多 2 轮。
  发现安全问题时通过 Telegram Channel reply 工具通知人工审批。
  当 dev-executor 完成开发后自动触发，或当用户说"review"、"代码审查"、
  "检查代码"、"让 codex 看看" 时使用此 Skill。
---

# review-orchestrator：smux + Codex 代码审查

## 前置检查

```bash
# 检查 smux / tmux-bridge 是否可用
if ! command -v tmux-bridge &>/dev/null; then
  echo "⚠️ tmux-bridge 未安装。请先安装 smux：https://github.com/ShawnPana/smux"
  echo "跳过 Codex review，直接进入测试阶段。"
  # 如果 smux 不可用，跳过 review 直接触发 test-runner
  exit 0
fi
```

## Step 1：收集变更文件

```bash
# 获取本次修改的代码文件（排除 .md/.json/.gitkeep 等非代码文件）
CHANGED_FILES=$(git diff --name-only HEAD 2>/dev/null || find . -newer specs -name '*.ts' -o -name '*.js' -o -name '*.py' -o -name '*.go' -o -name '*.rs' -o -name '*.java' -o -name '*.rb' -o -name '*.php' | head -20)
echo "📄 待审查文件：$CHANGED_FILES"
```

## Step 2：调度 Codex Review（通过 tmux-bridge）

smux 的 tmux-bridge 遵循严格的 read → act → read 模式：

```bash
# 1. 标记自己的 pane 身份
tmux-bridge name "$(tmux-bridge id)" claude

# 2. 确认 codex pane 存在
tmux-bridge list

# 3. 发送 review 请求给 codex（read-act-read 模式）
tmux-bridge read codex 20
tmux-bridge message codex "Please review the following files for: 1) code quality and best practices, 2) security vulnerabilities, 3) performance issues, 4) potential bugs. Files: ${CHANGED_FILES}"
tmux-bridge read codex 20
tmux-bridge keys codex Enter

# 4. 不要主动读取 codex 的回复——codex 会将结果写入你的 pane
# 等待 codex 回复（它会出现在你的 pane 中）
```

等待 Codex 回复后，解析 review 结果。

## Step 3：解析 Review 结果

将 Codex 的 review 反馈分为三类：

| 类别 | 关键词识别 | 处理方式 |
|------|-----------|----------|
| 🟢 通过 | "LGTM", "looks good", "no issues" | 直接进入测试 |
| 🟡 建议 | "suggest", "consider", "minor", "nit" | 自动修复，进入下一轮 |
| 🔴 安全 | "vulnerability", "security", "injection", "leak", "auth", "credential" | TG 通知等待审批 |

同时检查 tasks.md 中是否有 dev-executor 标记的 `⚠️ 需安全审查` 项。

## Step 4：安全问题 → Telegram 通知

当发现安全问题时，使用 Telegram Channel 的 reply 工具发送通知：

```
使用 Telegram reply 工具发送以下消息：

⚠️ 安全审查告警

📋 需求：[需求标题]
🔍 问题：[Codex 发现的安全问题描述]
📄 涉及文件：[文件列表]

请回复：
✅ "同意" — 继续测试流程
❌ "拒绝" — 暂停等待修改
```

然后等待 Telegram Channel 收到用户的回复消息：
- 收到包含"同意"/"approve"/"ok"/"yes" → 继续测试流程
- 收到包含"拒绝"/"reject"/"no" → 暂停，在终端输出等待指示
- 30 分钟无回复 → 再次使用 reply 工具发送提醒

## Step 5：修复与重审（最多 2 轮）

```
round = 1
while round <= 2:
    执行 Codex review（Step 2）
    解析结果（Step 3）
    
    if 安全问题:
        TG 通知等待审批（Step 4）
        if 拒绝: 暂停
    
    if 有建议修改:
        根据 Codex 建议修改代码
        round += 1
    else:
        break  # 全部通过

if round > 2 且仍有问题:
    输出未解决问题清单
    使用 TG reply 工具通知："⚠️ 2轮 review 后仍有未解决问题，请人工介入"
```

## Step 6：完成输出

```
✅ 代码审查完成
🔄 Review 轮数：X
🔧 修复问题数：Y
🔒 安全审查：[通过/已审批/未涉及]
👉 下一步：测试验证（test-runner）
```

然后调用 test-runner skill。
