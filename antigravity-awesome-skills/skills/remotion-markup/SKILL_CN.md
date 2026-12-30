---
name: remotion-markup
description: "检查 Remotion 中由帧驱动的 React 合成标记，确保时序、图层顺序和裁剪结果可复现。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-markup, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# Remotion 中的 React 标记

## 适用场景

检查 Remotion 中由帧驱动的 React 合成标记，确保时序、图层顺序和裁剪结果可复现。

## 前提条件

列出每个 Sequence 的起始帧、持续时间和父级。将嵌套偏移量换算成不包含结束帧的绝对区间，并记录合成帧率。

## 工作原理

1. 在序列内部使用 useCurrentFrame 获取局部帧号。淡入淡出有明确起止时间时，应限制 interpolate 两端的输出范围。如果区间只有一帧，直接采用最终状态，避免插值边界相同。
2. 在目标分辨率下检查 AbsoluteFill 同级元素的排列顺序、内容溢出和文本换行。将依赖真实时间的过渡改为完全按帧计算的效果，用固定的随机种子产生变化。

## 示例

> 从第 40 帧开始，用 10 帧将一张卡片从完全透明淡入到完全不透明。

### 验证

将局部第 0 至 9 帧映射到 0 至 1 的不透明度。先跳到第 49 帧，回到第 40 帧，再跳到第 49 帧。两次查看第 49 帧的结果应一致。

## 限制

CSS 过渡依赖播放历史。即使标记的渲染结果可复现，截取画面前仍需等待字体和媒体资源就绪。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-markup)
