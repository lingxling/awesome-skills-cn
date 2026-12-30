---
name: markstream-migration
description: "审查并迁移现有 Markdown 渲染器至 Markstream，同时保留自定义渲染器、安全策略、流式行为并明确说明兼容差异。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-migration
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [markdown, migration, streaming, security, frontend]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream 迁移

## 概述

替换现有 Markdown 渲染器时，不要悄然丢弃转换、自定义组件、URL 策略、原始 HTML 行为或流式语义。请先阅读 [references/adoption-checklist.md](references/adoption-checklist.md)。

## 适用场景

适用于替换 `react-markdown`、`markdown-it`、`marked` 或其他渲染器；迁移节点渲染器；或在 Markstream 的 `content`、平滑流式处理和 `nodes` 之间做选择。

## 工作流程

更改依赖或源码前，检查现有包管理器和项目惯例，预览计划中的修改，并取得用户明确批准。

1. 盘点渲染器导入、调用位置、插件、HTML 策略、URL 转换、允许列表、自定义渲染器、CSS 和测试。
2. 将迁移归类为直接迁移、自定义渲染器迁移、插件较多或安全要求较高。
3. 安装对应框架包并显式导入 CSS。先保留可见行为，再添加可选功能。
4. 将内置节点映射为作用域覆盖；React 优先使用渲染器本地组件映射。
5. 可信内容才使用可信自定义标签；只有不可替代的 token/AST 需求才使用解析转换。
6. 普通 token 流保持使用 `content` 和平滑流式处理。仅在 worker 解析、共享 AST 所有权或结构转换时使用 `nodes`。
7. 保留安全 HTML 和 Mermaid 严格模式；任何可信旧版例外都应限定作用范围并记录。
8. 运行相关构建和行为测试。汇报映射关系、有意的差异以及尚待审查的问题。

## 示例

```tsx
// Before:
// import ReactMarkdown from 'react-markdown'
// return <ReactMarkdown>{markdown}</ReactMarkdown>

import MarkdownRender from 'markstream-react'
import 'markstream-react/index.css'

export function AssistantAnswer({
  markdown,
  isDone,
}: {
  markdown: string
  isDone: boolean
}) {
  return (
    <MarkdownRender
      content={markdown}
      final={isDone}
      fade={isDone}
      typewriter={!isDone}
      smoothStreaming={isDone ? false : 'auto'}
      htmlPolicy="safe"
    />
  )
}
```

## 限制

- Markstream 无法自动复现所有 remark、rehype 或 markdown-it 插件。
- 视觉一致并不能证明安全性或 URL 策略一致。
- 大型迁移可能需要分阶段转换。

## 安全注意事项

不要为了截图外观一致而削弱清理机制。明确审查依赖、原始 HTML、URL 转换和信任边界。
