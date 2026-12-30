---
name: markstream-svelte
description: "将 beta 版 markstream-svelte 渲染器集成到 Svelte 5 或 SvelteKit，使用 runes、显式 CSS、平滑流式处理、worker 和 SSR 安全边界。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-svelte
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [svelte, sveltekit, markdown, streaming, ssr]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Svelte

## 概述

使用 Svelte 5 runes 集成 Markstream，并正确处理 SvelteKit 的浏览器边界。

## 适用场景

适用于 Svelte 5 或 SvelteKit 包配置、流式状态、worker 或作用域自定义组件。Svelte 4 不受支持。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Svelte 5，并确认可接受 beta 版包。
2. 只安装用户要求的对等依赖；重置样式之后导入包 CSS，只有使用数学公式时才导入 KaTeX CSS。
3. 从 `<MarkdownRender {content} />` 开始，并将平滑流式处理设为 `auto`。
4. 实时聊天时关闭淡入并按需启用光标；完成后设置 `final`、关闭节奏控制和光标，只有需要时才启用淡入效果。
5. 仅在 worker 负责解析或需要共享 AST 状态时使用 `nodes`。
6. 使用 `$props()` 和回调。只有用户提出需求时才配置 KaTeX 或 Mermaid worker。
7. 优先使用渲染器本地 `customComponents`；只有确实需要共享时才使用作用域注册。
8. 将浏览器专用 worker 放在 SvelteKit 客户端边界之后；使用 `svelte-check`、构建或端到端测试验证。

## 示例

```svelte
<script lang="ts">
  import MarkdownRender from 'markstream-svelte'
  import 'markstream-svelte/index.css'

  let { content, isDone }: { content: string; isDone: boolean } = $props()
</script>

<MarkdownRender
  {content}
  final={isDone}
  fade={isDone}
  typewriter={!isDone}
  smoothStreaming={isDone ? false : 'auto'}
  htmlPolicy="safe"
/>
```

## 限制

- Svelte 4 不受支持，且该包为 beta 版。
- Worker 和大型对等依赖需要客户端打包器支持。
- 本技能不迁移无关的 Svelte 架构。

## 安全注意事项

保持安全 HTML 和 Mermaid 严格模式默认值。审查依赖，绝不要在 SSR 期间运行仅限浏览器的对等依赖。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。
