---
name: gltf-skin-inverse-bind-alignment-audit
description: "检查蒙皮数据中逆绑定矩阵访问器的类型、矩阵数量是否覆盖所有关节，以及仿射矩阵的第四行。"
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

# glTF Skin 逆绑定对齐审计

## 概述

检查蒙皮数据中逆绑定矩阵访问器的类型、矩阵数量是否覆盖所有关节，以及仿射矩阵的第四行。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 导出的 accessor 不完整或矩阵行被误读，导致骨架迁移破坏蒙皮时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供唯一关节索引，以及矩阵数据（`null` 或包含 `component`、`shape`、`count` 和 `affine_rows` 的对象）。调用测试工具前，按 glTF 的列主序提取每一行。

### 2. 评估记录

缺少 accessor 时按隐式单位矩阵处理。检查类型是否为 FLOAT MAT4、每个关节是否至少有一个矩阵，以及每个捕获矩阵的仿射第四行。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的 accessor 不完整或矩阵行被误读，导致骨架迁移破坏蒙皮。

包含三个关节、但只有两个逆绑定矩阵的 skin 会产生 `inverse_bind_matrix_count`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会重建骨架层级、确认关节与矩阵的语义顺序、测试矩阵可逆性或断言视觉蒙皮质量。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，Skins §3.7.3.1](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
