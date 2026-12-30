---
name: gltf-extension-consumer-compatibility-review
description: "在交付资源前，将 glTF 扩展声明与采集到的目标客户端支持列表进行比对。"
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

# glTF 必需扩展兼容性审查

## 概述

在交付资源前，将 glTF 扩展声明与采集到的目标客户端支持列表进行比对。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 导出器添加了目标客户端可能静默忽略或拒绝的扩展时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供扩展名称数组 `used`、`required`、`attached` 和 `supported`。根据实际扩展对象推导 `attached`，根据经过审查的目标客户端能力推导 `supported`。

### 2. 评估记录

分别将 `required` 和 `attached` 列表与 `extensionsUsed` 比较，然后找出目标使用方配置中缺失的必需扩展名称。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出器添加了目标客户端可能静默忽略或拒绝的扩展。

资源声明必需 `KHR_texture_transform`，但支持列表中没有该项时，会产生 `consumer_missing_required_extension`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会验证扩展专属字段、解码压缩数据或证明运行时回退行为。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，扩展 §3.12](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
