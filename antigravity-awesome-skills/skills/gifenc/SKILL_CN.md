---
name: gifenc
description: "规划如何用 gifenc 将 RGBA 数据编码为 GIF，排查调色板闪烁、播放时间漂移或透明区域出现伪影等问题。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [gifenc, frontend]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# 使用 gifenc 编码 GIF

## 适用场景

规划如何用 gifenc 将 RGBA 数据编码为 GIF，排查调色板闪烁、播放时间漂移或透明区域出现伪影等问题。

## 前提条件

检查图像尺寸、RGBA 数据的字节长度、透明度处理策略和每帧的延时。保留原始帧之前先估算内存用量。判断场景是否需要共用调色板。

## 工作原理

1. 选取有代表性的像素，使用 quantize 将颜色数量限制在 256 种以内。用相同的颜色格式对每帧调用 applyPalette。第一次调用 writeFrame 时传入全局调色板，后续各帧的颜色索引应与之保持一致。
2. 以毫秒为单位传入延时。先将各帧的累计时间边界四舍五入到百分之一秒，再计算相邻边界的差值，以减少时间漂移。读取字节数据前，调用一次编码器的结束方法。解码后检查一个完整循环。

## 示例

> 将纯色背景上移动的标志编码为 GIF，共 10 帧，每帧 100 毫秒。

### 验证

一个完整循环应持续一秒。比较第一帧和第十帧中标志的颜色，并检查标志先前出现的位置是否有残影。

## 限制

GIF 通过调色板索引表示透明，无法表示连续的透明度。部分查看器会限制最短帧延时。切勿仅凭文件字节数判断播放质量。

## 安全与副作用

以只读方式使用提供的示例或已获授权的本地项目。返回修改建议和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/mattdesl/gifenc/tree/27db5b982dba701ca440b55ea36fad3999040973)
