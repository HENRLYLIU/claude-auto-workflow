---
name: archiver
description: >
  归档与规范更新器：将完成的需求归档到 specs/，通过 git diff 判断是否需要更新 .claude/ 规范文件。
  当 test-runner 全部通过后自动触发，或当用户说"归档"、"完成"、"存档"、
  "更新规范"、"同步架构" 时使用此 Skill。
---

# archiver：归档 + diff 架构检测 + 规范增量更新

## Step 1：确认归档内容

```bash
SPEC_DIR=$(ls -td specs/*/ 2>/dev/null | head -1)
echo "📁 归档目录：$SPEC_DIR"

# 检查三件套是否完整
for f in requirements.md design.md tasks.md; do
  if [ ! -f "${SPEC_DIR}${f}" ]; then
    echo "⚠️ 缺少 ${f}，从工作目录查找..."
  fi
done

# 检查是否所有开发 task 已完成
REMAINING=$(grep -c '^\- \[ \]' "${SPEC_DIR}tasks.md" 2>/dev/null || echo "0")
if [ "$REMAINING" -gt 0 ]; then
  echo "⚠️ 还有 $REMAINING 个 task 未完成"
fi
```

## Step 2：更新 README.md

在项目根目录的 README.md 末尾追加迭代记录（如果没有迭代记录表格则创建）：

```bash
PROJ_NAME=$(basename "$SPEC_DIR" | sed 's/-[0-9]*$//')
TODAY=$(date '+%Y-%m-%d')
TITLE=$(head -1 "${SPEC_DIR}requirements.md" | sed 's/^# //')

# 检查 README 是否有迭代记录表格
if ! grep -q '## 迭代记录' README.md 2>/dev/null; then
  cat >> README.md << 'EOF'

## 迭代记录

| 日期 | 需求 | 状态 | 文档 |
|------|------|------|------|
EOF
fi

# 追加本次记录
echo "| ${TODAY} | ${TITLE} | ✅ 完成 | [${SPEC_DIR}](${SPEC_DIR}) |" >> README.md
echo "📝 README.md 迭代记录已更新"
```

## Step 3：Diff 架构检测

这是核心决策步骤。通过分析本次代码变更，判断是否涉及架构层面的修改。

```bash
# 获取本次所有变更的文件列表和 diff 内容
DIFF_FILES=$(git diff --name-only HEAD~1 2>/dev/null || git diff --name-only --cached 2>/dev/null || find . -newer "${SPEC_DIR}requirements.md" -type f -not -path './.git/*' -not -path './node_modules/*' -not -path './.claude/*' -not -path './specs/*')
DIFF_CONTENT=$(git diff HEAD~1 2>/dev/null || git diff --cached 2>/dev/null || echo "no git history")

ARCH_CHANGE=false

# 检测条件 1：新增服务/入口文件
echo "$DIFF_FILES" | grep -qE '(server|service|worker|main|index|app)\.(ts|js|py|go|rs)$' && \
  git diff HEAD~1 --diff-filter=A --name-only 2>/dev/null | grep -qE '(server|service|worker|main)' && \
  ARCH_CHANGE=true

# 检测条件 2：数据库 migration 或 schema 变更
echo "$DIFF_FILES" | grep -qiE '(migration|schema|model|entity)' && ARCH_CHANGE=true

# 检测条件 3：新增外部依赖
if [ -f package.json ]; then
  git diff HEAD~1 -- package.json 2>/dev/null | grep -qE '^\+.*"dependencies"' && ARCH_CHANGE=true
elif [ -f pyproject.toml ]; then
  git diff HEAD~1 -- pyproject.toml 2>/dev/null | grep -qE '^\+.*dependencies' && ARCH_CHANGE=true
elif [ -f go.mod ]; then
  git diff HEAD~1 -- go.mod 2>/dev/null | grep -qE '^\+.*require' && ARCH_CHANGE=true
fi

# 检测条件 4：认证/授权/加密相关变更
echo "$DIFF_CONTENT" | grep -qiE '(jwt|oauth|bcrypt|argon|encrypt|decrypt|api.?key|secret|token|auth)' && ARCH_CHANGE=true

# 检测条件 5：配置文件变更（Docker、CI、部署）
echo "$DIFF_FILES" | grep -qiE '(Dockerfile|docker-compose|\.github/workflows|deploy|nginx|k8s|terraform)' && ARCH_CHANGE=true

# 检测条件 6：目录结构新增顶层目录
NEW_DIRS=$(git diff HEAD~1 --diff-filter=A --name-only 2>/dev/null | grep -oE '^[^/]+/' | sort -u)
[ -n "$NEW_DIRS" ] && ARCH_CHANGE=true

echo "🔍 架构变更检测：$ARCH_CHANGE"
```

## Step 4：增量更新规范文件（仅在 ARCH_CHANGE=true 时）

```bash
if [ "$ARCH_CHANGE" = true ]; then
  echo "📐 检测到架构变更，开始增量更新 .claude/ 规范文件..."
fi
```

**更新规则：**

1. 读取当前的 `.claude/ARCHITECTURE.md`、`.claude/SECURITY.md`、`.claude/CODING_GUIDELINES.md`
2. 比对 design.md 中的技术方案与现有规范的差异
3. 在对应章节末尾追加新内容（不覆盖已有内容）
4. 跳过标记了 `<!-- manual -->` 的段落
5. 每次更新追加变更记录注释：

```markdown
<!-- auto-update: [日期] archiver — [变更原因简述] -->
```

**各文件的更新逻辑：**

- **ARCHITECTURE.md**：新增服务 → 更新"服务架构"；新增依赖 → 更新"依赖管理"；schema 变更 → 更新"数据库规范"
- **SECURITY.md**：认证变更 → 更新"认证与授权"；新增 API → 更新"安全审查触发条件"
- **CODING_GUIDELINES.md**：新技术栈 → 添加对应编码规范

```bash
if [ "$ARCH_CHANGE" = false ]; then
  echo "ℹ️ 仅业务逻辑变动，跳过规范更新"
fi
```

## Step 5：完成输出

```
✅ 归档完成

📁 文档位置：${SPEC_DIR}
├── requirements.md
├── design.md
├── tasks.md
└── test-report.md

📝 README.md 迭代记录已更新
🔍 架构变更：[是 → 已更新 .claude/ 规范 / 否 → 跳过]

🎉 本次需求全流程完成，等待下一条消息。
```
