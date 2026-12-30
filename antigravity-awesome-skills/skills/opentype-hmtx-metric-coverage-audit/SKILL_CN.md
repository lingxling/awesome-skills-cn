---
name: opentype-hmtx-metric-coverage-audit
description: "根据选定字形的预期值，验证实际水平度量编码和复用的前进宽度。"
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

# OpenType hmtx 度量覆盖审计

## 概述

根据选定字形的预期值，验证实际水平度量编码和复用的前进宽度。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 紧凑型 hmtx 导出在字形数量保持不变的情况下改变了字形间距时。
- 如果问题涉及组件嵌套或循环，请选择 `opentype-composite-glyph-reference-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `glyph_count`、来自 hhea 的 `hmetrics`、未填充的 `table_hex`，以及包含 `glyph`、`advance` 和 `bearing` 的预期条目。

### 2. 评估记录

计算长记录和尾随侧边距的长度。解析每个预期字形的前进宽度；对于尾随记录，重复使用最后一个显式前进宽度。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为紧凑型 hmtx 导出在字形数量保持不变的情况下改变了字形间距。

第三个字形只有尾随侧边距，因此使用第二个显式前进宽度。如果预期值采用第一个宽度，则产生 `hmtx_metric_value_disagrees`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 本检查从捕获的表中读取静态 hmtx 度量，不应用 HVAR、文本整形或平台微调。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，hmtx](https://learn.microsoft.com/en-us/typography/opentype/spec/hmtx)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
