---
name: opentype-stat-axis-label-coverage
description: "检查 STAT 设计轴覆盖情况，并查找捕获的 AxisValue 记录引用的名称 ID。"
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

# OpenType STAT 轴标签覆盖审计

## 概述

检查 STAT 设计轴覆盖情况，并查找捕获的 AxisValue 记录引用的名称 ID。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 可变字体导出后，字体样式选择器显示不完整的轴标签时。
- 如果被引用的名称存在，但 Windows 字符串解码错误，请选择 `opentype-name-platform-record-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

提供 `fvar_axes`、按 STAT 索引顺序排列的 `stat_axes`、选定 name 表中存在的 `name_ids`，以及包含 `axis_indices` 和 `name_id` 的 `values`。

### 2. 评估记录

检查 STAT 是否描述了每个 fvar 标签。根据 STAT 索引和可用名称 ID，解析每个受支持 AxisValue 引用。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为可变字体导出后，字体样式选择器显示不完整的轴标签。

有效的 STAT 轴索引指向不存在的名称 ID 时，会产生 `stat_axis_value_name_missing`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 读取捕获的引用标识。本检查不会重建完整轴值、格式 2 范围、回退名称合成或平台标签渲染。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，stat](https://learn.microsoft.com/en-us/typography/opentype/spec/stat)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
