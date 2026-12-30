---
name: opentype-name-platform-record-audit
description: "针对声明的 Windows 语言和命名契约，验证导出的 UTF-16BE name 记录。"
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

# OpenType Windows 名称记录审计

## 概述

针对声明的 Windows 语言和命名契约，验证导出的 UTF-16BE name 记录。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 已发布字体名称因区域设置而异，或记录包含格式错误的 UTF-16BE 时。
- 如果字符串可正确解码，但轴标签指向不存在的名称 ID，请选择 `opentype-stat-axis-label-coverage`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供包含 `platform`、`encoding`、`language`、`id` 和 `utf16be hex` 的记录，并筛选 platform 3 以及 encoding 1 或 10。提供包含 `encoding`、`language`、`id` 和 `text` 的预期记录。

### 2. 评估记录

检查记录顺序。严格解码所提供的字符串。匹配预期的平台、编码、语言和名称 ID，不猜测区域设置回退方式。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为已发布字体名称因区域设置而异，或某条记录包含格式错误的 UTF-16BE。

将英文家族名称移到日文语言 ID 下会产生 `platform_name_snapshot_disagrees`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 仅检查选定的平台和字符串。macOS 命名、语言标签映射、家族分组和排版需另行检查。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，name](https://learn.microsoft.com/en-us/typography/opentype/spec/name)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
