---
name: remotion-elements
description: "规划可复用 Remotion Element 的集成方式，保留本地组件和原有时间安排。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-elements, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# Remotion Elements 集成

## 适用场景

规划可复用 Remotion Element 的集成方式，保留本地组件和原有时间安排。

## 前提条件

确认所给页面介绍的是单个 Element 还是组件库。记录项目版本、合成画面尺寸、帧率和本地组件名称。

## 工作原理

1. 对于单个组件，检查 elements use 会添加的输入和文件。对于组件库，应区分通过 elements add-library 让 Studio 发现组件库与直接复制组件这两种操作。标出意外出现的主机地址或软件包变动。
2. 把原始时长换算为本地帧数。将实例放入起止帧明确的 Sequence 中，显式传入项目字体和数据。提出改动前检查有无重复的资源路径。

## 示例

> 将时长两秒的标题放入帧率为 25 fps 的合成中，从第 75 帧开始显示。

### 验证

检查第 74、75、124 和 125 帧。标题实例只应出现在第 75 至 124 帧，实例内的计时从零开始。

## 限制

仅注册组件库不会将资源打包。远程代码应视为不可信，安装须另行获得授权。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-elements)
