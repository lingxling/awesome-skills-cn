---
name: gltf-glb-chunk-layout-audit
description: "在将资源交给加载器前，验证捕获的 GLB 2 文件头和区块边界。"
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

# glTF GLB 区块布局审计

## 概述

在将资源交给加载器前，验证捕获的 GLB 2 文件头和区块边界。解读结果时，请以文中指定的输入数据和检查范围为准。

## 适用场景

- GLB 导出报告容器错误，或两个工具对 BIN 区块起始位置判断不同时。
- 如需了解上游的创建或部署流程，请参阅文末链接中的相关指南。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

`glb_hex` 是完整小端序 GLB 文件（最多 16 KiB）的精确十六进制编码。捕获由可信导出器生成的文件，不要获取任何外部引用。

### 2. 评估记录

将魔数、容器版本和声明的总长度与实际字节进行比较。解码有界的区块头。要求恰有一个位于首位的 JSON 区块，且最多有一个位于第二位的 BIN 区块。

### 3. 验证结果

列出最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为 GLB 导出报告容器错误，或两个工具对 BIN 区块起始位置判断不同。

BIN 区块出现在 JSON 之前时，会产生 `glb_json_order_or_count` 和 `glb_bin_order_or_count`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 仅覆盖封装格式和区块顺序。JSON 文档语法、区块负载填充字节值、外部资源是否存在以及渲染情况都需要单独取证。
- 即使未发现问题，结论也只适用于所提供的样本和选定的检查配置。

## 安全与副作用

仅读取一个明确指定、内容稳定的本地数据文件。使用经过审查的样本，按需隐去私有路径和标识符。代码不会发起网络请求、写入数据或启动子进程。

## 来源和相关技能

- [Khronos glTF 2.0 规范，GLB 布局 §4.4](https://registry.khronos.org/glTF/specs/2.0/glTF-2.0.html)
- [threejs-loaders](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-loaders/SKILL.md)
- [threejs-animation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/threejs-animation/SKILL.md)
