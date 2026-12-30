---
name: gltf-animation-sampler-timing-audit
description: "检查 STEP、LINEAR 和 CUBICSPLINE 的 glTF 变换关键帧时间及采样器输出的元素数量。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-05"
author: Koushik-Katkam
tags: [gltf, validation, offline]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/8feb46896fd72691fa98dad12c08e879b10e8697/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #2873. Code and third-party material have separate terms."
---

# glTF 动画采样器时序审计

## 概述

检查 STEP、LINEAR 和 CUBICSPLINE 的 glTF 变换关键帧时间及采样器输出的元素数量。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 导出的变换轨道出现卡顿，或加载器把样条切线当作普通帧使用时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供路径 `translation`、`rotation` 或 `scale`、插值方式、以秒为单位的解码时间，以及目标 accessor 的 `output_count`。

### 2. 评估记录

检查关键帧时间是否非负且严格递增。STEP 和 LINEAR 要求每个关键帧对应一个输出；三次样条插值要求每个关键帧对应三个输出，并满足最小输入数量。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的变换轨道出现卡顿，或加载器把样条切线当作普通帧使用。

三个三次样条关键帧需要九个输出。只有三个元素的输出会产生 `animation_output_count_mismatch`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 仅覆盖变换采样器的时序和元素数量。变形目标权重、切线值、四元数归一化和时钟播放需另行检查。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，动画 §3.11 和 §5.8](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
