---
name: opentype-avar-segment-map-validation
description: "核对 OpenType avar 1.0 的轴数量和归一化锚点，检查映射是否单调不减。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-05"
author: Koushik-Katkam
tags: [opentype, validation, offline]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/ba1f53c01b92748068f2e2a2d2fd2efaef817392/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #2972. Code and third-party material have separate terms."
---

# OpenType avar 分段映射验证

## 概述

核对 OpenType avar 1.0 的轴数量和归一化锚点，检查映射是否单调不减。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 可变字体轴在导出后改变方向，或未能应用非线性归一化时。
- 如果设计空间边界或命名坐标可能有误，请选择 `opentype-fvar-axis-instance-validation`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

按相同顺序提供 `fvar_axes` 和 `maps`。每个映射项均由一对以 F2DOT14 格式编码的原始归一化数值组成。对于没有重映射记录的轴，使用空数组。

### 2. 评估记录

检查每个轴是否恰有一个映射表。非空映射需要包含三个恒等锚点，源值必须严格递增，目标值必须单调不减。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为可变字体轴在导出后改变方向，或未能应用非线性归一化。

重映射轴缺少 `0` 到 `0` 的映射时，会产生 `avar_missing_identity_anchor`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 覆盖 avar 1.0 表投影。本检查不会评估实际插值、渲染器行为或其他版本中的变体变换。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，avar](https://learn.microsoft.com/en-us/typography/opentype/spec/avar)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
