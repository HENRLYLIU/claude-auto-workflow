---
name: dev-executor
description: >
  开发执行器：按 tasks.md 逐步执行开发任务，每完成一个 task 自动打勾。
  当 spec-writer 生成三件套后自动触发，或当用户说"开始开发"、"执行任务"、
  "继续开发"、"下一个 task"、"继续" 时使用此 Skill。
---

# dev-executor：逐任务开发 + 状态管理

## Step 1：定位当前需求

```bash
# 找到最新的 specs 目录（按修改时间排序）
SPEC_DIR=$(ls -td specs/*/ 2>/dev/null | head -1)
if [ -z "$SPEC_DIR" ]; then
  echo "❌ 未找到 specs 目录，请先运行 spec-writer"
  exit 1
fi
echo "📁 当前需求目录：$SPEC_DIR"
```

读取三件套：
- `${SPEC_DIR}requirements.md` → 理解需求目标
- `${SPEC_DIR}design.md` → 理解技术方案
- `${SPEC_DIR}tasks.md` → 获取任务清单

同时读取规范文件：@ARCHITECTURE.md @SECURITY.md @CODING_GUIDELINES.md

## Step 2：检测技术栈

运行 CLAUDE.md 中的技术栈检测脚本，确定使用的语言、包管理器、lint 工具。

## Step 3：逐任务执行

对 tasks.md 中每个未完成的任务（包含 `- [ ]` 的行），按文件中的顺序依次执行：

### 3.1 读取当前任务

```bash
# 获取第一个未完成的 task
CURRENT_TASK=$(grep -n '^\- \[ \]' "${SPEC_DIR}tasks.md" | head -1)
TASK_LINE=$(echo "$CURRENT_TASK" | cut -d: -f1)
TASK_DESC=$(echo "$CURRENT_TASK" | cut -d: -f2-)
echo "🔨 执行 Task (line $TASK_LINE): $TASK_DESC"
```

### 3.2 编写代码

根据 design.md 中的技术方案和 CODING_GUIDELINES.md 的编码规范：
1. 创建或修改 task 描述中涉及的文件
2. 编写符合规范的代码
3. 添加必要的英文注释

### 3.3 执行 lint 检查（如果有）

```bash
# 使用检测到的 lint 命令
if [ -n "$LINT_CMD" ]; then
  eval "$LINT_CMD" || echo "⚠️ Lint 有警告，检查并修复"
fi
```

### 3.4 标记完成

```bash
# 将 tasks.md 中当前 task 的 [ ] 改为 [x] 并追加完成时间
sed -i "${TASK_LINE}s/- \[ \]/- [x]/" "${SPEC_DIR}tasks.md"
sed -i "${TASK_LINE}s/$/ ✅ $(date '+%Y-%m-%d %H:%M')/" "${SPEC_DIR}tasks.md"
echo "✅ Task 已完成，tasks.md 已更新"
```

### 3.5 检查是否有下一个 task

```bash
REMAINING=$(grep -c '^\- \[ \]' "${SPEC_DIR}tasks.md")
echo "📋 剩余 task 数量：$REMAINING"
```

- 如果还有开发 task → 回到 3.1 继续
- 如果开发 task 全部完成 → 进入 Step 4

## Step 4：触发代码审查

所有开发 task 完成后，输出摘要并触发 review-orchestrator：

```
✅ 开发阶段完成
📝 已完成 task：X 个
📄 新增/修改文件：[列表]
👉 下一步：代码审查（review-orchestrator）
```

然后调用 review-orchestrator skill。

## 安全检查

在编写代码过程中，如果涉及以下内容，在 task 备注中标记 `⚠️ 需安全审查`：
- 认证/授权逻辑
- 数据加密/解密
- 外部 API 调用
- 文件上传/下载
- 数据库权限变更
- 用户输入直接拼接

这些标记会被 review-orchestrator 识别并触发 Telegram 通知。
