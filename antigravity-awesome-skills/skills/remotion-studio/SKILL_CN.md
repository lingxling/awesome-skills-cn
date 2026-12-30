---
name: remotion-studio
description: "根据本地项目中的证据，排查 Remotion Studio 的合成预览缺失或显示错误。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-studio, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# 排查 Remotion Studio 预览问题

## 适用场景

根据本地项目中的证据，排查 Remotion Studio 的合成预览缺失或显示错误。

## 前提条件

确认项目根目录、注册的入口文件、已安装的 CLI 版本和目标合成 ID。核对当前 Studio 会话使用的路径与项目路径。

## 工作原理

1. 从 registerRoot 追踪到 Composition 声明。对比默认 props 和 Studio 中的覆盖值，检查 calculateMetadata 返回的时长与尺寸。区分遗漏注册和渲染异常。
2. 在现有预览时间轴上检查首帧、过渡帧和末帧。记录帧号、props 和最早出现的相关错误。根据配置的公共目录检查资源相对路径。

## 示例

> 标题在 Studio 中可见，导出的视频里却消失了。

### 验证

比较相同帧号和输入 props 下的表现。如果只有 Studio 覆盖了标题，指出有差异的属性，并建议双方共用一份输入样例。

## 限制

预览正常无法保证无头渲染的结果一致。避免另启服务器、暴露本地端口或分享私有预览链接。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-studio)
