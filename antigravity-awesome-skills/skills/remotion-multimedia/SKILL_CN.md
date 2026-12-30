---
name: remotion-multimedia
description: "为 Remotion 规划使用 Mediabunny 探测媒体元数据的流程，排查轨道缺失或帧数估算不准的问题。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-multimedia, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# 用 Mediabunny 检查媒体

## 适用场景

为 Remotion 规划使用 Mediabunny 探测媒体元数据的流程，排查轨道缺失或帧数估算不准的问题。

## 前提条件

先查看本地媒体描述和已安装的 Mediabunny 版本。分别考虑容器格式、编码轨道和浏览器的解码能力。

## 工作原理

1. 处理浏览器中的 File 时，规划使用 BlobSource 和 ALL_FORMATS 创建 Input。分别调用 getPrimaryVideoTrack 和 getPrimaryAudioTrack，在读取尺寸或编解码器字段之前检查返回值是否为 null。
2. 用 computeDuration 估算时长（秒）。换算为合成帧数时向上取整，以覆盖整段媒体。等待所有读取完成后释放输入，并区分数据不可读与轨道不存在的情况。

## 示例

> 为一段时长 2.01 秒的无声视频计算它在 30 fps 序列中所需的帧数。

### 验证

预期需要 61 个合成帧，无需音频处理分支。如果视频轨道缺失，先报告问题，再考虑安排画面序列。

## 限制

容器时长无法直接代表解码后的帧数。可变帧率媒体需要按时间戳采样。不要上传源媒体文件。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-multimedia)
