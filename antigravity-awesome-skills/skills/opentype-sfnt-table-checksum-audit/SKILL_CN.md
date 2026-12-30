---
name: opentype-sfnt-table-checksum-audit
description: "根据精确捕获字节和选定的目录记录，重新计算一个已存储 OpenType 表的校验和。"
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

# OpenType SFNT 表校验和审计

## 概述

根据精确捕获字节和选定的目录记录，重新计算一个已存储 OpenType 表的校验和。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 表在重写后仍保留，但字体原有的校验和记录可能尚未更新时。
- 如果需要先确定可靠的表范围，请选择 `opentype-sfnt-table-directory-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供标签、裁切至未填充表范围的 `table_hex`，以及无符号 32 位整数形式的 `directory_checksum`。该表的证据最多为 16 KiB。

### 2. 评估记录

计算时将字节数补齐到字长边界。计算 head 的表校验和时，将 `checksumAdjustment` 置零。按大端序字求和并对 2^32 取模。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为表在重写后仍保留，而字体原有的校验和记录可能尚未更新。

更改一个其他内容相同的 name 表的最后一个字节，会产生 `table_checksum_mismatch`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 本检查审计表目录校验和。完整字体的 `checksumAdjustment`、签名和单个表语义解析需要独立检查。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，otff](https://learn.microsoft.com/en-us/typography/opentype/spec/otff)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
