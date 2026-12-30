---
name: gltf-primitive-topology-index-audit
description: "检查带索引的 TRIANGLES 图元是否包含无效索引值、不完整图元组和保留的图元重启哨兵值。"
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

# glTF 图元拓扑索引审计

## 概述

检查带索引的 TRIANGLES 图元是否包含无效索引值、不完整图元组和保留的图元重启哨兵值。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 导出的三角化网格出现孔洞，或绘制流程拒绝已上传的索引流时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `mode` 4、`position_count`、无符号分量代码，以及来自单个图元的解码索引。保留索引原始顺序。

### 2. 评估记录

将索引数量与三角形分组要求进行比较。针对声明的属性数量检查每个原始索引，并排除与其分量宽度对应的哨兵值。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的三角化网格出现孔洞，或绘制流程拒绝已上传的索引流。

对于包含四个顶点的网格，顶点索引 4 会产生 `vertex_index_out_of_range`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 其他绘制模式、非索引图元、条带绕序、退化情况和几何外观不在范围内。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，网格和索引 §3.7.2](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
