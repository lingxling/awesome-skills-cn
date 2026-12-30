---
name: gltf-morph-target-order-compatibility
description: "比较图元目标数量与网格或节点权重，并检测产品定义的变形目标标签是否被重新排序。"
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

# glTF 变形目标顺序兼容性

## 概述

比较图元目标数量与网格或节点权重，并检测产品定义的变形目标标签是否被重新排序。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 即使图元仍能加载，导出器也改变了变形权重含义时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `primitive_counts`、`mesh_weights` 或 `null`、`node_weights` 条目或 `null`，以及来自导出器契约的 `expected_labels` 和 `observed_labels`。如果名称不可用，则使用空标签数组。

### 2. 评估记录

验证目标数量是否一致以及权重元素数量是否匹配。产品使用稳定名称时，按精确顺序比较独立来源的标签。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出器改变了变形权重的含义，即使图元仍能加载。

将 smile 和 blink 互换的样例会产生 `exported_target_order_disagrees`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 标签属于项目契约。本检查不会执行视觉混合、顶点增量检查或完整的变形 accessor 验证。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，变形目标 §3.7.2.2](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
