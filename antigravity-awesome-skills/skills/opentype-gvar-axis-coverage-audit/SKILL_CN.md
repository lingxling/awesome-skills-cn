---
name: opentype-gvar-axis-coverage-audit
description: "检查 gvar 是否与 fvar 和 maxp 一致，以及其缩放后的字形数据偏移是否位于捕获表范围内。"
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

# OpenType gvar 轴与字形覆盖审计

## 概述

检查 gvar 是否与 fvar 和 maxp 一致，以及其缩放后的字形数据偏移是否位于捕获表范围内。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- TrueType 变体导出的轴数量过时或字形条目不可用时。
- 如果可疑的是指向基础 glyf 表的偏移，请选择 `opentype-loca-glyph-offset-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `fvar_axes`、`maxp_glyphs`、`gvar_axes`、`gvar_glyphs`、以字节为单位的 `offset_width`、`data_base`、`table_length`，以及包括哨兵项在内的原始偏移量。

### 2. 评估记录

对照 fvar 和 maxp 表核实轴数和字形数。缩放原始短偏移量，检查顺序是否单调，并将实际变体数据范围与表长度比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为 TrueType 变体导出的轴数量过时或字形条目不可用。

fvar 有两个轴而 gvar 轴数量为一时，会产生 `gvar_ecosystem_counts_disagree`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会解码共享元组、增量点集或字形变体应用。捕获数据使用 gvar 文件头选定的偏移宽度。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，gvar](https://learn.microsoft.com/en-us/typography/opentype/spec/gvar)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
