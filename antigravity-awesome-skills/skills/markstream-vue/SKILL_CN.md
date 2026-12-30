---
name: markstream-vue
description: "将 markstream-vue 集成到纯 Vue 3 应用，配置渲染模式、代码和 DOM 选项、流式状态、虚拟化、可选对等依赖及作用域组件。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-vue
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [vue, markdown, streaming, virtualization, ai-chat]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Vue 3

## 概述

在完成通用安装并选定包后，进一步配置 Vue 3 渲染器：界面模式、流式生命周期、代码渲染、长消息虚拟化和作用域覆盖。

## 适用场景

适用于纯 Vue 3 应用。需要处理 Nuxt SSR 专用边界时使用 `markstream-nuxt`。

## 工作流程

检查现有包管理器、已安装包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认是 Vue 3 而非 Nuxt。只安装用户要求的对等依赖，并在重置样式之后导入 `markstream-vue/index.css`。
2. 从 `content` 开始。AI 流使用 `mode="chat"`，富文本文档使用 `docs`，轻量非聊天界面使用 `minimal`。
3. 明确选择围栏代码渲染：不加对等依赖时使用 `pre`；配合 `stream-markdown` 使用 `shiki`；兼容性命名的 `monaco` 由 `stream-diffs` 支持。
4. 实时聊天时，将平滑流式处理设为 `auto`，关闭淡入效果，按需启用光标。完成后保持相同模式，设置 `final` 并关闭节奏控制/光标。
5. 仅在 worker 解析或需要结构化 AST 所有权时使用 `nodes`。
6. 对长对话记录，让现有外层消息虚拟化器继续负责管理。使用 Markstream 逻辑高度，而非已挂载 DOM 高度。
7. 使用作用域组件注册，并保留安全 HTML 和 Mermaid 严格模式。
8. 使用最小范围的构建/类型检查，再验证一次增量流和一个长消息案例。

## 示例

```vue
<script setup lang="ts">
import MarkdownRender from 'markstream-vue'
import 'markstream-vue/index.css'

defineProps<{ content: string; isDone: boolean }>()
</script>

<template>
  <MarkdownRender
    mode="chat"
    :content="content"
    :final="isDone"
    :fade="isDone"
    :typewriter="!isDone"
    :smooth-streaming="isDone ? false : 'auto'"
    html-policy="safe"
  />
</template>
```

## 限制

- 可选对等依赖会增加包体积和浏览器运行时开销。
- 最小 DOM 模式会关闭依赖包装元素的功能。
- 虚拟化集成需要稳定的内容和测量键。

## 安全注意事项

审查依赖变更。绝不要为不可信模型输出启用可信 HTML 或宽松 Mermaid 渲染。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。
