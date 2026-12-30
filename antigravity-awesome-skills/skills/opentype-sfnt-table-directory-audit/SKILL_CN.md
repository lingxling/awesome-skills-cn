---
name: opentype-sfnt-table-directory-audit
description: "根据一个导出的单字体 SFNT 目录，验证表范围顺序、对齐和合理边界。"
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

# OpenType SFNT 表目录审计

## 概述

根据一个导出的单字体 SFNT 目录，验证表范围顺序、对齐和合理边界。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 导出的 TTF 或 OTF 看起来存在重叠或超出文件范围的表偏移时。
- 如果表范围已知且需要验证其内容，请选择 `opentype-sfnt-table-checksum-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

按目录原始顺序提供 `file_length` 和 `tables`。每个条目包含四字节 ASCII 标签、偏移量和长度。仅提供一个扁平字体的记录。

### 2. 评估记录

计算目录结束位置。比较每个表的范围及四字节对齐情况，跟踪标签顺序，并根据单字体样例策略检查重叠。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的 TTF 或 OTF 看起来存在重叠或超出文件范围的表偏移。

两个非空范围在偏移 52 处重叠时，会产生 `table_ranges_overlap`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会解析原始目录文件头、检查表值或解释 TTC 共享、WOFF、WOFF2 或填充字节。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，otff](https://learn.microsoft.com/en-us/typography/opentype/spec/otff)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
