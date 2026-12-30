---
name: gltf-node-hierarchy-scene-audit
description: "检测捕获的 glTF 节点层级中的节点环、多重父节点，以及带有父节点的场景根节点。"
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

# glTF 节点层级与场景审计

## 概述

检测捕获的 glTF 节点层级中的节点环、多重父节点，以及带有父节点的场景根节点。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- 打包或合并步骤生成了不同加载器遍历结果不一致的场景时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供两个嵌套数组。`children` 以节点索引为下标，每项是相应节点的子节点索引数组。`scene_roots` 的每一项是一个场景的根节点索引数组。保留未被场景使用的节点。

### 2. 评估记录

验证引用并计算入边。使用迭代队列检测循环依赖。报告那些在节点层级中并非根节点的场景根节点。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为打包或合并步骤生成了不同加载器遍历结果不一致的场景。

某场景的根节点同时被引用为另一个节点的子节点时，会产生 `scene_root_has_parent`。存在环时会产生 `node_graph_cycle`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 本检查不包括变换、关节公共根约束和场景资源是否存在。不同场景之间可以重复引用。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，场景和节点 §3.5](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
