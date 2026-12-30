---
name: markstream-install
description: "为 Vue、React、Svelte、Angular、Nuxt、Next.js 和 Vue 2 应用安装并配置 Markstream 流式 Markdown 渲染器。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-install
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-19"
author: Simon-He95
tags: [markdown, streaming, vue, react, svelte, angular, ai-chat]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream 安装

## 概述

将正确的 [Markstream](https://github.com/Simon-He95/markstream-vue) 流式 Markdown 渲染器集成到现有前端应用。本技能会选择框架对应的包，只安装用户要求的可选对等依赖，保留安全 HTML 和 Mermaid 默认值，并处理 CSS、流式状态和 SSR 边界。

选择包或可选对等依赖前，先阅读 [references/scenarios.md](references/scenarios.md)。

## 适用场景

用户提出以下需求时使用本技能：

- 为 AI 聊天或文档界面添加流式 Markdown 渲染；
- 在 Vue、Nuxt、React、Next.js、Svelte、Angular 或 Vue 2 中安装 Markstream；
- 修复缺失的 Markstream 样式、错误的框架包或 SSR 故障；
- 用 Markstream 替换其他 Markdown 渲染器；
- 在静态内容、内置平滑流式处理或外部解析的 AST 输入之间做选择。

## 工作方式

### 1. 检查宿主应用

更改依赖前检查：

- `package.json` 中的框架及其版本；
- 现有包管理器锁文件；
- 应用是否使用 SSR；
- reset、Tailwind、UnoCSS 或设计系统样式；
- 所需可选功能，例如代码高亮、Monaco、Mermaid、D2 或 KaTeX。

不要仅因源代码仓库名称中含有 Vue 就选择 `markstream-vue`。应根据场景表选择对应框架的包。

### 2. 安装最小依赖集合

安装依赖或修改源码前，先预览确切的依赖和代码变更，并取得用户明确批准。不要擅自更换包管理器或替换现有渲染器。

只安装一个框架包，并沿用仓库正在使用的包管理器。只有请求的 UI 使用某项功能时才添加相应可选对等依赖。

示例：

```bash
npm install markstream-vue
npm install markstream-react
npm install markstream-svelte
npm install markstream-angular
npm install markstream-vue2
```

Vue 2.6 还需安装并注册 `@vue/composition-api`。Vue 2.7 已内置 Composition API，不得再安装该插件。

### 3. 按正确顺序接入样式

先导入应用 reset 样式，再导入 Markstream 样式。显式导入包 CSS，不要依赖组件导入时注入样式。

对于 Tailwind 或 UnoCSS，将对应包样式表放入组件层：

```css
@import 'markstream-vue/index.css' layer(components);
```

启用数学公式渲染时，还要导入：

```css
@import 'katex/dist/katex.min.css';
```

Vue CLI 4 和其他基于 Webpack 4 的 Vue 2 项目无法理解包导出映射。此类项目使用发布文件路径：

```ts
import 'markstream-vue2/dist/index.css'
```

### 4. 添加最小可用渲染器

静态文档和大多数流式聊天界面优先使用 `content`。Markstream 内置的平滑流式处理可调节不规则 token 到达节奏，无需宿主应用维护 AST。

只有 worker、共享 AST 存储、自定义转换或其他应用层已经负责解析时，才使用 `nodes` 和 `final`。

### 5. 处理框架边界

- 在 Nuxt 中，将仅限浏览器的可选对等依赖放在客户端边界之后。
- 在 Next.js 中，实时 SSE 或 WebSocket 流应在 `'use client'` 组件中使用根入口 `markstream-react`。
- SSR 优先且需要 hydration 的 HTML 使用 `markstream-react/next`；仅服务端渲染使用 `markstream-react/server`。
- `markstream-svelte` 仅适用于 Svelte 5。
- 确认宿主满足当前 `markstream-angular` 的版本要求。
- Vue 3 中，AI 聊天使用 `mode="chat"`，富文本文档使用 `mode="docs"`，轻量非聊天界面使用 `mode="minimal"`。

### 6. 保留安全默认值

HTML 策略默认为 `safe`，Mermaid 使用严格模式。除非用户明确指出某个可信旧版界面确有需要，否则不要放宽任一设置。任何例外都应限制在该界面范围内。

### 7. 验证

运行相关的最小构建、类型检查或测试命令。确认：

1. 所选包与框架相符；
2. 只添加了用户要求的可选对等依赖；
3. 样式在 reset 之后加载；
4. SSR 页面不会在服务端执行仅限浏览器的对等依赖；
5. 静态内容和至少一次增量更新都能正确渲染。

汇报所选包、添加的对等依赖、CSS 位置、流式输入选择和验证命令。

## 示例

### Vue 3 流式聊天

```vue
<MarkdownRender
  mode="chat"
  :content="markdown"
  :final="false"
  smooth-streaming="auto"
  :fade="false"
  typewriter
/>
```

### Vue 3 已完成的聊天历史

```vue
<MarkdownRender
  mode="chat"
  :content="markdown"
  :final="true"
  :smooth-streaming="false"
  :fade="true"
  :typewriter="false"
/>
```

设置 `final=true` 会告知解析器文档已经完成；仅关闭节奏控制不会结束尾部结构的解析。

## 最佳实践

- 安装最小对等依赖集合，不要装入所有可选集成。
- 聊天消息从流式状态转为历史记录时，保持渲染器模式不变。
- 让现有外层消息虚拟化器管理已挂载行；协调 Markstream 高度指标，不要再添加互相竞争的虚拟化器。
- 多个渲染界面共存时，使用 `customId` 或 `custom-id` 限定组件覆盖范围。
- 分别测试 SSR 和客户端增量更新。

## 限制

- 本技能不决定应用专属的视觉样式或聊天架构。
- 可选的浏览器依赖较重的对等依赖可能需要框架专用客户端边界和打包器配置。
- Vue 2.6 和旧版 Webpack 项目需要上述兼容步骤。
- 安装前必须根据宿主锁文件和 Markstream 文档核实当前包及框架要求。

## 安全注意事项

- 安装包会修改依赖清单和锁文件。运行安装命令前审查计划添加的包。
- 不要为不可信模型输出启用可信 HTML 或非严格 Mermaid 渲染。
- 不要让可选浏览器运行时进入仅服务端执行路径。
- 只在目标项目目录内使用其现有包管理器执行安装。

## 常见问题

- **问题：** 样式缺失或被覆盖。
  **解决方法：** 先加载 reset，再显式加载对应的 Markstream 样式表。
- **问题：** 响应已完成，但外观仍像未完成。
  **解决方法：** 流结束时设置 `final=true`，不要只设置 `smoothStreaming=false`。
- **问题：** Next.js 在服务端执行浏览器专用代码。
  **解决方法：** 根据渲染边界选择 root、`/next` 或 `/server` 入口。
- **问题：** 安装 `stream-markdown` 后，轻量高亮没有启用。
  **解决方法：** 在 Vue、Vue 2 或 React 中，将 `MarkdownCodeBlockNode` 配置为 `code_block` 覆盖组件。

## 其他资源

- [安装](https://markstream.simonhe.me/guide/installation)
- [AI 聊天与流式处理](https://markstream.simonhe.me/guide/ai-chat-streaming)
- [性能](https://markstream.simonhe.me/guide/performance)
- [故障排查](https://markstream.simonhe.me/guide/troubleshooting)
- [组件覆盖](https://markstream.simonhe.me/guide/component-overrides)
