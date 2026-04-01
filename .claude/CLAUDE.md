# 项目规范入口

本项目使用 Claude Code 驱动的自动化工作流，通过 Telegram Channel 触发，实现需求到交付的全流程自动化。

## 核心规范

- @ARCHITECTURE.md — 架构规范
- @SECURITY.md — 安全规范
- @CODING_GUIDELINES.md — 编码规范

## 技术栈自动检测

启动任何 Skill 前，先执行以下检测确定项目环境（结果缓存到当次会话）：

```bash
# 运行此脚本检测技术栈，输出存入变量供后续 Skill 使用
if [ -f package.json ]; then
  STACK="node"
  PKG_MGR=$([ -f bun.lockb ] && echo "bun" || ([ -f pnpm-lock.yaml ] && echo "pnpm" || ([ -f yarn.lock ] && echo "yarn" || echo "npm")))
  TEST_CMD=$(node -e "try{const p=require('./package.json');console.log(p.scripts?.test||'echo no test')}catch{console.log('echo no test')}")
  LINT_CMD=$(node -e "try{const p=require('./package.json');console.log(p.scripts?.lint||'')}catch{console.log('')}")
elif [ -f pyproject.toml ]; then
  STACK="python"
  PKG_MGR=$(command -v uv >/dev/null && echo "uv" || (command -v poetry >/dev/null && echo "poetry" || echo "pip"))
  TEST_CMD="pytest"
  LINT_CMD=$(command -v ruff >/dev/null && echo "ruff check ." || echo "")
elif [ -f go.mod ]; then
  STACK="go"
  PKG_MGR="go"
  TEST_CMD="go test ./..."
  LINT_CMD=$(command -v golangci-lint >/dev/null && echo "golangci-lint run" || echo "go vet ./...")
elif [ -f Cargo.toml ]; then
  STACK="rust"
  PKG_MGR="cargo"
  TEST_CMD="cargo test"
  LINT_CMD="cargo clippy"
else
  STACK="unknown"
  TEST_CMD="echo 'no test runner detected'"
  LINT_CMD=""
fi
echo "STACK=$STACK PKG_MGR=$PKG_MGR TEST_CMD=$TEST_CMD LINT_CMD=$LINT_CMD"
```

## 全局约束

- 需求描述使用中文，代码注释使用英文
- commit message 格式：`type(scope): description`
- 需求文档存入 `specs/{project-name-YYYYMMDD}/`
- tasks.md 完成后用 `sed -i` 打勾
- 安全问题通过 Telegram reply 工具通知审批
