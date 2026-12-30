---
name: opentype-fvar-axis-instance-validation
description: "在交付可编辑字体前，检查可变字体的轴范围和命名实例坐标。"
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

# OpenType fvar 轴与实例验证

## 概述

在交付可编辑字体前，检查可变字体的轴范围和命名实例坐标。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 导出器更改可用设计轴后，命名实例跳到了意料之外的设置时。
- 轴范围有效但归一化位置映射错误时，请选择 `opentype-avar-segment-map-validation`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

按 fvar 顺序提供轴，每个轴包含标签、最小值、默认值和最大值。按顺序提供实例坐标数组。将坐标编码为有符号原始 16.16 整数，其中一个用户单位等于 65536。

### 2. 评估记录

检查声明的范围和轴是否唯一，然后将每个实例坐标与对应顺序的轴范围比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出器更改可用设计轴后，命名实例跳到了意料之外的设置。

某轴上限为 900，而字重坐标为 950 时，会产生 `named_coordinate_outside_axis`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会实例化轮廓、解析实例名称或检查变体数据、本地化样式名称及其与 CSS 字重的兼容性。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，fvar](https://learn.microsoft.com/en-us/typography/opentype/spec/fvar)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
