---
name: markstream-angular
description: "将 alpha 版 markstream-angular 渲染器集成到 Angular 20+ 应用，使用独立组件、信号、安全 HTML 默认值和可选对等依赖。"
category: frontend
risk: critical
source: https://github.com/Simon-He95/markstream-vue/tree/main/.agents/skills/markstream-angular
source_repo: Simon-He95/markstream-vue
source_type: official
date_added: "2026-07-21"
author: Simon-He95
tags: [angular, markdown, streaming, ai-chat, frontend]
tools: [claude, cursor, gemini, codex]
license: MIT
license_source: https://github.com/Simon-He95/markstream-vue/blob/main/license
---

# Markstream Angular

## 概述

将 Markstream 添加到 Angular 20+，同时遵循独立组件模式、适配信号的绑定、安全渲染默认值，并明确处理可选依赖。选择框架时使用 `markstream-install`；确认使用 Angular 后再采用本技能。

## 适用场景

适用于 Angular 独立导入、CSS、信号、自定义标签或组件、流式状态及可选对等依赖。不要用于低于 Angular 20 的项目，也不要用于无法接受 alpha 渲染器 API 的应用。

## 工作流程

检查现有包管理器、已安装的包版本和项目惯例。用户要求的限定范围集成已授权常规源码和依赖编辑；只有范围显著扩大或 beta/alpha 采用决策尚未解决时才需征求批准。

1. 确认 Angular 20+，并记录 `markstream-angular` 仍为 alpha 版。
2. 安装该包以及用户要求的对等依赖。导入 `markstream-angular/index.css`；只有使用数学公式时才添加 KaTeX CSS。
3. 将 `MarkstreamAngularComponent` 导入独立组件的 `imports`。
4. 从 `[content]` 和 `[smoothStreaming]="'auto'"` 开始。仅当其他层负责管理 AST 时才使用 `nodes` 和 `final`。
5. 实时聊天使用 `[fade]="false"`，并按需启用 `[typewriter]="true"`。完成后设置 `[final]="true"`、关闭节奏控制和光标；只有需要时才启用淡入效果。
6. 仅在处理可信标签时使用 `[customHtmlTags]` 和 `[customComponents]`。
7. 保持 `[htmlPolicy]="'safe'"` 和 Mermaid 严格模式，除非范围明确受限的可信旧版界面确有其他要求。
8. 使用最小范围的 Angular 构建、类型检查或开发命令验证。

## 示例

```ts
import { Component, signal } from '@angular/core'
import { MarkstreamAngularComponent } from 'markstream-angular'
import 'markstream-angular/index.css'

@Component({
  selector: 'app-answer',
  standalone: true,
  imports: [MarkstreamAngularComponent],
  template: `
    <markstream-angular
      [content]="markdown()"
      [final]="done()"
      [fade]="done()"
      [typewriter]="!done()"
      [smoothStreaming]="done() ? false : 'auto'"
      [htmlPolicy]="'safe'"
    />
  `,
})
export class AnswerComponent {
  markdown = signal('# Streaming answer')
  done = signal(false)
}
```

## 限制

- 需要 Angular 20+，且该包目前为 alpha 版。
- 浏览器依赖较重的对等依赖可能需要调整打包器或客户端边界。
- 本技能不负责设计宿主聊天架构或视觉系统。

## 安全注意事项

安装前审查依赖变更。切勿为不可信模型输出放宽 HTML 或 Mermaid 信任设置。

根据已安装的包而非可能变化的上游 main 分支核对 props、导出路径和对等依赖版本范围。测试部分完成和全部完成的流、格式错误或不可信 Markdown、链接和图片 URL、取消操作及减少动态效果设置。安全 HTML 和严格图表模式可降低风险，但本身不能强制执行 URL/网络隐私策略或应用组件权限。
