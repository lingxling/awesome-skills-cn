---
name: gltf-accessor-buffer-span-audit
description: "在解码打包或交错的 SCALAR 和 VEC 元素前，检查非稀疏 glTF accessor 的字节范围与对齐。"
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

# glTF Accessor 缓冲区跨度审计

## 概述

在解码打包或交错的 SCALAR 和 VEC 元素前，检查非稀疏 glTF accessor 的字节范围与对齐。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 交错 accessor 读取范围超出其 bufferView，或破坏分量或顶点对齐时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供整数字段 `buffer_length`、`view_offset`、`view_length`、`accessor_offset`、`count` 和 `component`。`stride` 取整数或 `null`，shape 取 `SCALAR`、`VEC2`、`VEC3` 或 `VEC4`，`vertex` 为布尔值。使用已经应用默认值的精确字节数和偏移量。

### 2. 评估记录

确定分量宽度和未填充的向量大小。分别检查分量对齐与顶点对齐。根据偏移量、步幅、数量和大小计算最后一个元素的末尾，并与 bufferView 比较。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为交错 accessor 的读取超出了其 bufferView，或破坏了分量或顶点对齐。

从偏移量 0 开始，以 16 字节的步幅存放 4 个由浮点数组成的 VEC3 向量，共需 60 字节。视图长度为 59 字节时会产生 `accessor_beyond_view`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- MAT 填充、稀疏数据、扩展定义的存储以及解码后的元素不在范围内。捕获数据仅包含一个 accessor 及其视图。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，二进制数据与 accessor 对齐 §3.6](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
