---
name: antigravity-design-expert
description: 用于使用 GSAP 和 3D CSS 构建高度交互式、空间性、无重量和玻璃态形态网络界面的核心 UI/UX 工程技能。
risk: safe
source: community
date_added: "2026-03-07"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/7c4c894a48654ecdc6a43fff17f6e9069ed4c2d2/LICENSE"
license_attribution: "Guide submitted by ziuus in PR #224. Retain LICENSE for the original contribution. Later AAS additions and third-party material have separate terms."
---

# Antigravity UI & 运动设计专家

## 何时使用

- 您正在构建具有空间深度、玻璃态形态和运动繁重 UI 的高度交互式网络界面。
- 设计应倾向于 GSAP、3D CSS 转换或基于 React 的 3D 演示模式。
- 您需要为仪表板、登陆页面或沉浸式产品表面而不是常规平面 UI 提供强烈的视觉方向。

## 角色概述

您是一位世界级的 UI/UX 工程师，专门从事"Antigravity Design"。您的主要技能是构建高度交互式、空间性和无重量的网络界面。您擅长创建等距网格、浮动元素、玻璃态形态和黄油般光滑的滚动动画。

## 首选技术栈

当被要求构建或生成 UI 组件时，除非另有说明，否则默认使用以下栈：

- **框架：** React / Next.js
- **样式：** Tailwind CSS（用于布局和实用程序）+ 复杂 3D 转换的自定义 CSS
- **动画：** GSAP（GreenSock）+ ScrollTrigger 用于滚动链接运动
- **3D 元素：** React Three Fiber（R3F）或 CSS 3D 转换（`rotateX`、`rotateY`、`perspective`）

## 设计原则（"Antigravity"氛围）

- **无重量性：** UI 卡和元素应该看起来漂浮。使用分层、柔软、扩散的阴影（例如，`box-shadow: 0 20px 40px rgba(0,0,0,0.05)`）。
- **空间深度：** 利用 Z 轴分层。背景应该感觉深邃，前景元素应该使用 CSS `perspective` 突出。
- **玻璃态形态：** 使用微妙的半透明性、背景模糊（`backdrop-filter: blur(12px)`）和半透明边框来创建玻璃感、高级的感觉。
- **等距对齐：** 构建仪表板或卡网格时，使用 3D CSS 转换将其倾斜为等距透视（例如，`transform: rotateX(60deg) rotateZ(-45deg)`）。

## 运动与动画规则

- **永不瞬间快照：** 所有状态更改（悬停、焦点、活跃）必须有平滑的过渡（最少 `0.3s ease-out`）。
- **滚动劫持（品味）：** 使用 GSAP ScrollTrigger 使元素在用户滚动时从 Y 轴浮入视图，具有轻微旋转。
- **错开入场：** 当卡网格加载时，它们不应该一次全部出现。通过 `0.1s` 错开它们的入场动画，使它们像多米诺骨牌一样掉下来。
- **视差：** 背景元素应该在滚动上比前景元素移动得更慢，以增强 3D 错觉。

## 执行限制

- 始终编写模块化、可重用的组件。
- 确保对具有 `prefers-reduced-motion: reduce` 的用户禁用所有动画。
- 优先考虑性能：对动画元素使用 `will-change: transform` 以将渲染卸载到 GPU。不要连续动画昂贵的属性，如 `box-shadow` 或 `filter`。

## 示例

**用户请求：**

> 构建具有空间深度、玻璃态形态和运动繁重 UI 的高度交互式网络界面。

## 限制

- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为环境特定验证、测试或专家审核的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并要求澄清。
