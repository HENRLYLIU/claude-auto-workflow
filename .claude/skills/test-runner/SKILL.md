---
name: test-runner
description: >
  测试执行器：自动检测项目测试框架，调度 Codex 编写并执行测试，生成报告。
  当 review-orchestrator 通过后自动触发，或当用户说"跑测试"、"运行测试"、
  "写测试"、"测试报告"、"coverage" 时使用此 Skill。
---

# test-runner：自动化测试执行与报告

## Step 1：检测测试框架

```bash
# 自动检测项目使用的测试框架和运行命令
if [ -f package.json ]; then
  # Node.js 项目：检测 Jest / Vitest / Mocha
  if grep -q '"vitest"' package.json; then
    TEST_RUNNER="vitest"
    TEST_CMD="npx vitest run"
    COV_CMD="npx vitest run --coverage"
  elif grep -q '"jest"' package.json; then
    TEST_RUNNER="jest"
    TEST_CMD="npx jest"
    COV_CMD="npx jest --coverage"
  elif grep -q '"mocha"' package.json; then
    TEST_RUNNER="mocha"
    TEST_CMD="npx mocha"
    COV_CMD="npx nyc mocha"
  else
    # 尝试 package.json 中的 test script
    TEST_RUNNER="npm-script"
    TEST_CMD="npm test"
    COV_CMD="npm test -- --coverage 2>/dev/null || npm test"
  fi
  # 检测 E2E 框架
  if grep -q '"playwright"' package.json || [ -f playwright.config.ts ] || [ -f playwright.config.js ]; then
    E2E_CMD="npx playwright test"
    E2E_RUNNER="playwright"
  elif grep -q '"cypress"' package.json || [ -f cypress.config.ts ] || [ -f cypress.config.js ]; then
    E2E_CMD="npx cypress run"
    E2E_RUNNER="cypress"
  else
    E2E_CMD=""
    E2E_RUNNER="none"
  fi
elif [ -f pyproject.toml ] || [ -f conftest.py ]; then
  TEST_RUNNER="pytest"
  TEST_CMD="pytest"
  COV_CMD="pytest --cov"
  E2E_CMD=$([ -f pyproject.toml ] && grep -q 'playwright' pyproject.toml && echo "pytest tests/e2e/" || echo "")
  E2E_RUNNER=$([ -n "$E2E_CMD" ] && echo "pytest-playwright" || echo "none")
elif [ -f go.mod ]; then
  TEST_RUNNER="go-test"
  TEST_CMD="go test ./..."
  COV_CMD="go test -coverprofile=coverage.out ./... && go tool cover -func=coverage.out"
  E2E_CMD=""
  E2E_RUNNER="none"
elif [ -f Cargo.toml ]; then
  TEST_RUNNER="cargo-test"
  TEST_CMD="cargo test"
  COV_CMD="cargo tarpaulin 2>/dev/null || cargo test"
  E2E_CMD=""
  E2E_RUNNER="none"
fi

echo "🧪 测试框架：$TEST_RUNNER | E2E：$E2E_RUNNER"
```

## Step 2：加载测试上下文

```bash
SPEC_DIR=$(ls -td specs/*/ 2>/dev/null | head -1)
```

读取：
- `${SPEC_DIR}requirements.md` → 验收标准作为测试目标
- `${SPEC_DIR}design.md` → 需要测试的接口和逻辑
- `${SPEC_DIR}tasks.md` → 测试任务列表

## Step 3：编写并执行 Spec 测试

根据 requirements.md 中的验收标准和 design.md 中的接口设计，编写单元/集成测试：

1. 测试文件存放位置遵循项目现有约定：
   - Node.js → `tests/spec/` 或 `__tests__/` 或 `*.spec.ts`
   - Python → `tests/` 或 `test_*.py`
   - Go → `*_test.go`（同包目录）
   - Rust → `#[cfg(test)]` 模块或 `tests/`

2. 编写测试用例（覆盖每个验收标准）

3. 执行测试：
```bash
echo "🧪 执行 Spec 测试..."
eval "$TEST_CMD"
TEST_EXIT=$?

echo "📊 执行覆盖率检测..."
eval "$COV_CMD" 2>/dev/null
```

## Step 4：编写并执行 E2E 测试（如果适用）

仅在以下条件满足时执行：
- 项目安装了 E2E 框架（Playwright/Cypress）
- tasks.md 中有 E2E 测试任务

```bash
if [ -n "$E2E_CMD" ]; then
  echo "🌐 执行 E2E 测试..."
  eval "$E2E_CMD"
  E2E_EXIT=$?
else
  echo "ℹ️ 未检测到 E2E 框架，跳过 E2E 测试"
  E2E_EXIT=0
fi
```

## Step 5：生成测试报告

在 specs 目录中创建 `test-report.md`：

```bash
cat > "${SPEC_DIR}test-report.md" << 'REPORT'
# 测试报告 — [需求标题]
生成时间：$(date '+%Y-%m-%d %H:%M')

## 概要
- 测试框架：[检测结果]
- Spec 测试：[通过/失败] ([通过数]/[总数])
- E2E 测试：[通过/失败/跳过]
- 覆盖率：[X]%

## 详细结果
[测试输出的关键信息]

## 失败用例（如有）
[失败的测试名称和错误信息]
REPORT
```

## Step 6：更新 tasks.md

```bash
# 将测试任务标记为完成
SPEC_DIR=$(ls -td specs/*/ 2>/dev/null | head -1)
# 找到所有包含 "测试" 或 "test" 的未完成 task 并打勾
grep -n '^\- \[ \].*[测试test]' "${SPEC_DIR}tasks.md" | while IFS=: read -r line _; do
  sed -i "${line}s/- \[ \]/- [x]/" "${SPEC_DIR}tasks.md"
done
```

## Step 7：结果处理

```bash
if [ "$TEST_EXIT" -eq 0 ] && [ "$E2E_EXIT" -eq 0 ]; then
  echo "✅ 所有测试通过"
  echo "👉 下一步：归档（archiver）"
  # 触发 archiver skill
else
  echo "❌ 有测试失败"
  echo "👉 返回 dev-executor 修复后重新测试"
  # 返回 dev-executor
fi
```
