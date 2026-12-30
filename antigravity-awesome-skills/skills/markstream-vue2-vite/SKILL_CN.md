---
name: markstream-vue2-vite
description: "将 markstream-vue2 集成到 Vue 2 与 Vite，使用打包 worker 导入、CSS 顺序、Composition API 兼容配置和安全流式默认值。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-vue2-vite
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [vue2, vite, markdown, workers, streaming]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Vue 2 Vite

## 概述

使用 Vite 原生 worker 打包，同时保留 Vue 2 兼容性和渲染安全。

## 适用场景

适用于 Vue 2 搭配 Vite 且需要打包 Mermaid 或 KaTeX worker 的宿主项目。worker/打包器行为无关紧要时，使用通用 Vue 2 技能。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Vue 2 搭配 Vite，并且只安装用户要求的对等依赖。
2. 在 reset、Tailwind 或 UnoCSS 样式层之后导入 `markstream-vue2/index.css`。
3. 仅在需要时通过 Vite `?worker` 或 `?worker&inline` 导入语法使用包的 worker 入口。
4. 只有 Vue 2.6 代码需要时才添加 `@vue/composition-api`。
5. 聊天使用 `content` 和平滑流式处理；历史内容完成时设置 `final` 并关闭节奏控制/光标。
6. 仅当外部层负责解析时使用 `nodes`。保持 HTML 安全和 Mermaid 严格模式。
7. 验证 Vite 构建和 worker 加载路径。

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
  />
</template>
```

## 限制

- Vite worker 语法不能移植到 Vue CLI/Webpack 4。
- 内联 worker 可能增加包体积。
- 可选对等依赖可能带来额外浏览器要求。

## 安全注意事项

审查 worker 源码、CSP、依赖变更和包体积影响。不要放宽安全渲染默认值。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。

Vue 2 已停止维护；保留用户要求的旧版集成，并记录其维护/支持决策，不要悄然升级整个应用。在可行时，优先采用经过审查的本地打包 worker，而非可变的 CDN 代码。
