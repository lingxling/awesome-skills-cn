---
name: markstream-custom-components
description: "在 Vue、React、Svelte 和 Angular 中通过作用域映射或渲染器本地映射覆盖 Markstream 节点渲染器并添加可信自定义标签。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-custom-components
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [markdown, components, vue, react, svelte, angular]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream 自定义组件

## 概述

自定义特定 Markstream 节点或可信自定义标签，无需替换解析器，也不污染全局渲染器状态。请先阅读 [references/patterns.md](references/patterns.md)。

## 适用场景

适用于替换 `image`、`link`、`code_block`、`mermaid` 或 `inline_code` 等内置节点；渲染 `thinking` 等可信标签；或将覆盖范围限制到单个渲染器或应用。只有确实需要重塑 token 或 AST 时才使用解析器转换。

## 工作流程

更改依赖或源码前，检查现有包管理器和项目惯例，预览计划中的修改，并取得用户明确批准。

1. 将修改归类为内置节点覆盖、可信标签或解析器转换。
2. 优先使用作用域映射。Vue、Vue 2、Svelte 和 Angular 可使用 `setCustomComponents(customId, mapping)`；Svelte 和 Angular 也可传入渲染器本地映射。
3. 在 React 中，解析器节点优先使用 `streamingComponents`；经过清理的属性和子节点使用 `htmlComponents`。
4. 先从叶节点开始，再处理需要保留子节点的容器节点。
5. 可信标签主体包含 Markdown 时，使用相同允许列表的嵌套渲染器。不要再添加一层平滑流式循环。
6. 保留节点/加载属性、身份键、作用域 ID、主题状态，以及异步图表的预览高度估算。
7. 清理时移除临时作用域注册，并验证重复标签和嵌套标签。

## 示例

```tsx
import MarkdownRender, {
  type NodeComponentProps,
  setCustomComponents,
} from 'markstream-react'
import 'markstream-react/index.css'

function ThinkingNode({ node }: NodeComponentProps<any>) {
  return <details><summary>Thinking</summary>{node.content}</details>
}

setCustomComponents('assistant-panel', { thinking: ThinkingNode })

export function Answer({ markdown }: { markdown: string }) {
  return (
    <MarkdownRender
      content={markdown}
      customId="assistant-panel"
      customHtmlTags={['thinking']}
      htmlPolicy="safe"
    />
  )
}
```

## 限制

- 组件覆盖无法复现任意 remark/rehype 转换。
- 容器覆盖需要谨慎处理子节点渲染和无障碍要求。
- 不同框架的注册 API 不能互换。

## 安全注意事项

只将类 HTML 自定义标签用于可信输入。保持安全 HTML 开启，不要将未经清理的属性传入宿主组件。
