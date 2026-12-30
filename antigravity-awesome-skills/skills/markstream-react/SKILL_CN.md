---
name: markstream-react
description: "将 beta 版 markstream-react 渲染器集成到 React 18+ 或 Next.js，正确处理客户端/服务端入口、CSS、流式状态和组件覆盖。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-react
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [react, nextjs, markdown, streaming, ssr]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream React

## 概述

将 beta 版 React 渲染器接入 React 18+ 或 Next.js，避免跨越客户端/服务端边界，也不要在没有必要时直接控制 AST。

## 适用场景

适用于 React/Next 配置、root/`next`/`server` 入口、流式处理、组件覆盖或迁移支持。替换渲染器时搭配 `markstream-migration`。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 React 18+，并确认可接受 beta 版包。
2. 只安装用户要求的对等依赖，并导入 `markstream-react/index.css`。
3. 客户端渲染使用 root 入口；Next 专用组件使用 `/next`；不含客户端 hooks 的服务端渲染使用 `/server`。
4. 从 `content` 和 `smoothStreaming="auto"` 开始；仅当其他层负责解析时才使用 `nodes` 和 `final`。
5. 实时聊天时关闭淡入并按需启用光标。完成后设置 `final`、关闭节奏控制和光标；只有需要时才启用淡入效果。
6. 将仅限浏览器的对等依赖放入 `'use client'`、动态 `ssr: false` 或其他最小客户端边界。
7. 解析器处理的标签优先使用 `streamingComponents`，经过清理的属性优先使用 `htmlComponents`。内置节点使用作用域注册覆盖。
8. 保持 `htmlPolicy="safe"` 和 Mermaid 严格模式；验证客户端、服务端及增量更新路径。

## 示例

```tsx
'use client' // Required when this example is used in a Next.js App Router client boundary

import MarkdownRender from 'markstream-react'
import 'markstream-react/index.css'

export function StreamingAnswer({
  content,
  isDone,
}: {
  content: string
  isDone: boolean
}) {
  return (
    <MarkdownRender
      content={content}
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

- 该包为 beta 版，且需要 React 18+。
- SSR 下的浏览器专用对等依赖需要客户端边界。
- 复杂的解析器兼容工作需要单独审查迁移方案。

## 安全注意事项

审查依赖，绝不要让不可信模型输出使用可信 HTML 或宽松图表渲染。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。
