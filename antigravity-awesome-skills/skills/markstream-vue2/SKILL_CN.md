---
name: markstream-vue2
description: "将 markstream-vue2 集成到 Vue 2.6 或 2.7，正确处理 Composition API 决策、CSS、流式状态、可选对等依赖和作用域覆盖。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-vue2
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [vue2, markdown, streaming, compatibility, frontend]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Vue 2

## 概述

处理通用安装器无法安全决定的 Vue 2.6/2.7 兼容性问题。

## 适用场景

适用于 Vue 2 集成，且没有更突出的打包器特殊情况。Vue CLI/Webpack 4 使用 `markstream-vue2-cli`；Vite worker 导入使用 `markstream-vue2-vite`。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Vue 2.6 或 2.7，并安装 `markstream-vue2`。
2. 仅当 Vue 2.6 代码使用 Composition API 模式时才添加 `@vue/composition-api`；Vue 2.7 已内置支持。
3. 在重置样式之后导入 `markstream-vue2/index.css`。
4. 从 `<MarkdownRender :content="markdown" />` 开始，并将平滑流式处理设为 `auto`。
5. 实时聊天时关闭淡入并按需启用光标；完成后设置 `final`、关闭节奏控制和光标，只有需要时才启用淡入效果。
6. 只有其他层负责解析时才使用 `nodes`。覆盖组件使用作用域映射。
7. 保持 HTML 安全和 Mermaid 严格模式；用最小范围的构建或开发命令验证。

## 示例

```vue
<script>
import MarkdownRender from 'markstream-vue2'
import 'markstream-vue2/index.css'

export default {
  components: { MarkdownRender },
  props: { content: String, done: Boolean },
}
</script>

<template>
  <MarkdownRender
    :content="content"
    :final="done"
    :fade="done"
    :typewriter="!done"
  />
</template>
```

## 限制

- Vue 2.6 和 2.7 对 Composition API 的要求不同。
- 旧版打包器需要使用专门的变体。
- 部分较新的可选对等依赖可能不支持所有 Vue 2 工具链。

## 安全注意事项

审查依赖和兼容性变更。不要为不可信内容放宽渲染安全设置。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。

Vue 2 已停止维护；保留用户要求的旧版集成，并记录其维护/支持决策，不要悄然升级整个应用。在可行时，优先采用经过审查的本地打包 worker，而非可变的 CDN 代码。
