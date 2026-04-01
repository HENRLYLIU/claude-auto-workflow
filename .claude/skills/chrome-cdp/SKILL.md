---
name: chrome-cdp
description: >
  URL 页面读取解析器：当输入包含 http:// 或 https:// 链接时自动触发。
  支持 Jira、Notion、GitHub Issues、Confluence 等平台。
  当消息中包含 URL、或提到"需求链接"、"ticket"、"看看这个页面"时使用此 Skill。
  会尝试多种方式读取页面内容，确保始终能获取到需求信息。
---

# chrome-cdp：URL 页面读取与需求提取

## 读取策略（按优先级尝试）

### 策略 1：WebFetch 工具（默认，无需额外配置）

Claude Code 内置 WebFetch 工具，直接使用：

```
使用 WebFetch 工具访问目标 URL，获取页面内容。
WebFetch 能处理大多数公开页面和已授权的内部页面。
```

### 策略 2：Chrome CDP MCP（如果已配置）

如果项目配置了 Chrome CDP 相关的 MCP 服务（如 `@anthropics/browser-mcp`、
`puppeteer-mcp-server`、或其他 CDP 工具），则优先使用 MCP 工具：

```
1. 通过 MCP 工具导航到目标 URL
2. 等待页面加载完成
3. 提取页面文本内容
```

### 策略 3：curl 兜底

如果以上方式都不可用：

```bash
curl -sL --max-time 30 "$URL" | sed 's/<[^>]*>//g' | sed '/^$/d' | head -500
```

## 内容提取

拿到页面内容后，根据 URL 域名识别来源并提取关键信息：

**Jira** (`*.atlassian.net`, `jira.*`)：
提取 Summary、Description、Acceptance Criteria、Priority、关联 Issue

**GitHub Issues** (`github.com/*/issues/*`)：
提取标题、正文、Labels、关联 PR

**Notion** (`*.notion.so`)：
提取页面标题、正文内容

**通用网页**：
提取页面标题和主要文本内容

## 输出格式

将提取的内容标准化后，直接传递给 spec-writer skill：

```markdown
## 需求来源
- URL: [原始链接]
- 类型: [Jira/GitHub/Notion/通用]

## 提取内容

### 标题
[需求标题]

### 描述
[需求详细描述]

### 验收标准
[如果有]

### 附加信息
[优先级、关联项等]
```

提取完成后，立即调用 spec-writer skill 处理这个结构化需求。

## 错误处理

- 页面需要登录 → 提示用户："该页面需要认证，请直接粘贴需求内容，或配置对应的 MCP 工具。"
- 超时/无法访问 → 提示用户提供需求的文字描述
- 内容为空/无法解析 → 同上
