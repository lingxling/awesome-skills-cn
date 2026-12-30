---
name: remotion-maps
description: "规划可复现的 Remotion 地图动画，使叠加的路线始终与相机画面对齐。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-maps, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# Remotion 地图镜头

## 适用场景

规划可复现的 Remotion 地图动画，使叠加的路线始终与相机画面对齐。

## 前提条件

确认坐标系、经纬度顺序、地理范围、画面宽高比和可用的授权影像。镜头固定时，优先选择已获授权的本地静态图像。

## 工作原理

1. 按影像的实际投影方式将途经点投影到图像坐标空间。对底图和叠加层应用相同的裁剪、缩放与平移。在插值之前，先将跨越 180 度经线的线段在交点处分开。
2. 计算投影后各段的累计长度，按当前帧占总进度的比例逐步显示路线。对于移动镜头，依据同一相机状态重新计算屏幕位置，等所需瓦片就绪后再截取画面。

## 示例

> 在 101 帧内逐步显示一条路线，路线由长度分别为 30 和 70 像素的两条直线段组成。

### 验证

标记应在局部第 30 帧到达拐点，在第 100 帧到达终点。调整画面大小后检查两个定位标记。

## 限制

像素速度无法衡量实际地理移动速度。实时瓦片可能发生变化或产生费用。保持署名可见，避免传输私密坐标。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-maps)
