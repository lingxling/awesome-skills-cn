---
name: gltf-material-uv-binding-audit
description: "检查图元是否为每个待审查纹理绑定提供了有效的 TEXCOORD 属性。"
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

# glTF 材质 UV 绑定审计

## 概述

检查图元是否为每个待审查纹理绑定提供了有效的 TEXCOORD 属性。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 材质导出选择的 UV 通道与图元提供的通道不同时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供解码后的 `TEXCOORD_n` 索引 `uv_sets`，以及包含 `slot`、`tex_coord` 或 `null`、`transform_coord` 或 `null` 的 `bindings`，并提供布尔值 `consumer_supports_transform`。

### 2. 评估记录

解析默认的 `TEXCOORD_0`，仅在支持该功能的使用方配置中应用 `KHR_texture_transform` 的 `texCoord` 覆盖值。将有效通道与图元属性比较。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为材质导出选择的 UV 通道与图元提供的通道不同。

客户端使用该扩展并选择 UV1。如果回退行为使用 UV0，而图元仅有 UV1，则报告 `effective_uv_attribute_missing`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 检查单个图元中的通道是否存在。UV 数值、坐标计算、采样、扩展要求和色彩管理需另行检查。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，纹理坐标与 KHR_texture_transform](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [KHR_texture_transform 注册条目](https://github.com/KhronosGroup/glTF/blob/main/extensions/2.0/Khronos/KHR_texture_transform/README.md)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
