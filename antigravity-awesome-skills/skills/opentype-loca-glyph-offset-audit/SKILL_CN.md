---
name: opentype-loca-glyph-offset-audit
description: "根据导出的 TrueType 字形数量和 glyf 字节范围检查短格式或长格式 loca 偏移。"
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

# OpenType loca 字形偏移审计

## 概述

根据导出的 TrueType 字形数量和 glyf 字节范围检查短格式或长格式 loca 偏移。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 含空字形或复合字形的字体出现截断或不一致的位置表时。
- 如果受影响的偏移属于可变字形数据，请选择 `opentype-gvar-axis-coverage-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供来自 maxp 的 `glyph_count`、来自 head 的 `offset_format`、以字节为单位的 `glyf_length`，以及来自 loca 的原始偏移条目（包括最后一项）。

### 2. 评估记录

将短格式条目乘以 2，并将绝对偏移与 glyf 长度比较。要求存在一个末尾条目；空字形允许相邻偏移相等。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为含空字形或复合字形的字体出现截断或不一致的位置表。

短格式最后一项为 7 时需要 14 个 glyf 字节。glyf 表只有 12 字节时会产生 `loca_beyond_glyf`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会解析字形轮廓，也不要求 glyf 表采用特定填充长度。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，loca](https://learn.microsoft.com/en-us/typography/opentype/spec/loca)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
