# 编码规范

> 本文件由 archiver skill 在检测到编码规范变更时自动增量更新。

## 命名规范

| 类型 | 规范 | 示例 |
|------|------|------|
| 文件名 | kebab-case | `user-service.ts` |
| 类名 | PascalCase | `UserService` |
| 函数/方法 | camelCase | `getUserById` |
| 常量 | UPPER_SNAKE_CASE | `MAX_RETRY_COUNT` |
| 数据库字段 | snake_case | `created_at` |
| CSS 类名 | kebab-case | `nav-header` |

## 代码风格

- 缩进：2 空格（禁止 Tab）
- 行宽上限：100 字符
- 字符串使用单引号（SQL 除外）
- 语句末尾加分号
- 使用 `const` 优先，需要重赋值时使用 `let`，禁止 `var`

## 函数规范

- 单一职责，每个函数只做一件事
- 函数体不超过 50 行，超出则拆分
- 参数不超过 4 个，超出则使用对象参数
- 纯函数优先，减少副作用

## 错误处理

- 使用自定义错误类，包含错误码和消息
- async 函数统一使用 try-catch
- 不吞掉错误（空 catch 块）
- 向上层抛出业务错误，底层抛出技术错误

## 注释规范

- 代码注释使用英文
- 复杂业务逻辑必须添加注释说明 why
- 公共 API 使用 JSDoc/TSDoc 格式
- TODO/FIXME 注释必须附带 issue 编号

## Git 规范

- Commit Message 使用 Conventional Commits
- 格式：`type(scope): description`
- type: feat / fix / docs / style / refactor / test / chore
- 每个 commit 只做一件事

## 测试规范

- 单元测试覆盖率目标 ≥ 80%
- 测试文件与源文件同名，后缀 `.spec.ts` 或 `.test.ts`
- 测试描述使用 "should + 动词" 格式
- Mock 外部依赖，不 Mock 被测模块内部
