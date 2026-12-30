---
name: markstream-vue2-cli
description: "将 markstream-vue2 集成到 Vue CLI 或 Webpack 4，处理兼容导出映射的 CSS、CDN worker 回退方案和保守的代码块默认设置。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-vue2-cli
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [vue2, vue-cli, webpack4, markdown, workers]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Vue 2 CLI

## 概述

处理 Vue CLI 和 Webpack 4 的限制，这些限制与现代 Vue 2/Vite 配置有实质差异。

## 适用场景

适用于 Vue 2 使用 Vue CLI 或 Webpack 4，且无法使用包导出映射或 Vite worker 导入的情况。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Vue 2 和 Vue CLI/Webpack 4。
2. 安装 `markstream-vue2` 以及用户要求的对等依赖。
3. 导入 `markstream-vue2/dist/index.css`，因为旧版工具可能无法理解 CSS 导出映射。
4. 避免 `?worker` 导入。只有需要 KaTeX 或 Mermaid 时才使用 Markstream CDN worker helper。
5. 优先使用 `stream-markdown` 代码块，避免脆弱的 Monaco worker 配置。
6. 聊天使用 `content` 和平滑流式处理；历史内容完成时设置 `final` 并关闭节奏控制/光标。
7. 保持 HTML 安全和 Mermaid 严格模式；验证实际旧版构建。

## 示例

```vue
<script>
import MarkdownRender from 'markstream-vue2'
// Legacy Webpack may not resolve the package CSS export map.
import 'markstream-vue2/dist/index.css'

export default {
  components: { MarkdownRender },
  data: () => ({ content: '# Answer', done: false }),
}
</script>

<template>
  <MarkdownRender
    :content="content"
    :final="done"
    :fade="false"
  />
</template>
```

## 限制

- CDN worker 需要网络访问，并受兼容的内容安全策略约束。
- 本技能有意不覆盖 Monaco 风格的 worker 配置。
- Vue 2.6 可能还需要 `@vue/composition-api`。

## 安全注意事项

添加 CDN worker 前审查 CSP、网络策略和依赖信任。保留安全渲染默认值。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。

Vue 2 已停止维护；保留用户要求的旧版集成，并记录其维护/支持决策，不要悄然升级整个应用。在可行时，优先采用经过审查的本地打包 worker，而非可变的 CDN 代码。
