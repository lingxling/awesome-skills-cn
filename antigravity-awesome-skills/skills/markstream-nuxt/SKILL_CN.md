---
name: markstream-nuxt
description: "将 markstream-vue 集成到 Nuxt 3 或 4，正确处理 SSR 安全的客户端边界、渲染模式、显式 CSS 和仅限浏览器的可选对等依赖。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-nuxt
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [nuxt, vue, ssr, markdown, streaming]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Nuxt

## 概述

将 `markstream-vue` 集成到 Nuxt，同时确保 hydration、仅限浏览器的对等依赖、worker 和流式行为位于正确的 SSR 边界。

## 适用场景

适用于 Nuxt 3 或 4 页面、组件或插件。非 Nuxt 的 Vue 应用使用 `markstream-vue`；尚未确定框架时使用 `markstream-install`。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Nuxt 3 或 4，并且只安装用户要求的对等依赖。
2. 将仅限浏览器的对等依赖放在 `<ClientOnly>`、`.client` 插件、动态导入或受保护的初始化逻辑之后。
3. 从客户端安全的外壳或插件中显式导入 `markstream-vue/index.css`。
4. 从 `content` 开始：AI 流使用 `mode="chat"`，富文本文档使用 `docs`，轻量非聊天界面使用 `minimal`。
5. SSR 时将平滑流式模式保持为 `auto`；不要在首次服务端渲染时强制设为 `true`。
6. 一条聊天消息接收完毕后，保持原有渲染模式，设置 `final`，关闭节奏控制和光标。仅在需要时启用淡入效果。
7. 保持 HTML 安全模式和 Mermaid 严格模式。只在客户端加载可选的代码渲染、图表和 worker 运行时。
8. 检查构建、类型检查和水合（hydration）结果，并验证一次客户端增量更新。

## 示例

```vue
<script setup lang="ts">
import MarkdownRender from 'markstream-vue'
import 'markstream-vue/index.css'

defineProps<{ markdown: string; done: boolean }>()
</script>

<template>
  <MarkdownRender
    mode="chat"
    :content="markdown"
    :final="done"
    :fade="done"
    :typewriter="!done"
    :smooth-streaming="done ? false : 'auto'"
    html-policy="safe"
  />
</template>
```

## 限制

- 仅适用于浏览器的对等依赖无法在 SSR 期间运行。
- Hydration 依赖正确的宿主插件/组件边界。
- 本技能不配置部署适配器。

## 安全注意事项

不要向不可信模型输出开放可信 HTML 或宽松 Mermaid 设置。审查依赖和运行时边界变更。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。
