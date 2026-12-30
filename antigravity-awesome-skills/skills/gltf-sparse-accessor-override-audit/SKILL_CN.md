---
name: gltf-sparse-accessor-override-audit
description: "重放已解码的 SCALAR 稀疏覆盖，并将结果与加载器应用覆盖后实际读到的元素进行比较。"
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

# glTF 稀疏 Accessor 覆盖审计

## 概述

重放已解码的 SCALAR 稀疏覆盖，并将结果与加载器应用覆盖后实际读到的元素进行比较。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 优化后的导出显示陈旧值，或零初始化的基值元素被误读时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `count`、`sparse_count`、`indices`、`values`、基值（base）或 `null`，以及实际观测到的元素（observed）。所有数组均包含有界的已解码数值，并遵循 accessor 中的存储顺序。

### 2. 评估记录

检查索引是否严格递增，并检查稀疏数据与基值的元素数量。将覆盖项应用于所提供的基值（或全零基值），然后对已解码元素做精确比较。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为优化后的导出显示陈旧值，或零初始化的基值元素被误读。

对四个零值中索引 1 和 3 应用覆盖项会得到 `[0,4,0,8]`。如果索引 3 仍为零，则产生 `sparse_overlay_mismatch`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- SCALAR 投影不包括偏移量、分量归一化、压缩数据和稀疏 accessor 二进制格式。数值已经解码。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，稀疏 accessor §3.6](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
