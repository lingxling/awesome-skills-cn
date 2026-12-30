---
name: opentype-composite-glyph-reference-audit
description: "验证导出的复合字形引用无环，并将测得的嵌套深度与 maxp 比较。"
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

# OpenType 复合字形引用审计

## 概述

验证导出的复合字形引用无环，并将测得的嵌套深度与 maxp 比较。请在指定的输入数据和检查范围内解读结果。

## 适用场景

- 子集化后，复合字形渲染缺少轮廓，或工具遇到嵌套组件限制时。
- 如果问题在于定位 glyf 表中的字形字节，请选择 `opentype-loca-glyph-offset-audit`。

## 前提条件

使用 Python 3.12 和标准库，并准备一个经过授权的小型本地捕获样本。执行前准备[验证代码块](references/verification.md)，并检查支持的输入。

## 工作原理

### 1. 收集证据

以按字形索引排列的组件索引数组形式提供 `components`，并提供来自 maxp 的 `declared_depth`。空数组表示捕获子集中非复合字形。

### 2. 评估记录

解析每条引用，并从叶字形开始迭代计算深度。如果捕获数据覆盖完整字体，则将最大深度与声明值比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为子集化后，复合字形渲染缺少轮廓，或工具遇到嵌套组件限制。

某复合字形引用了一个会间接引用自身的字形时，会产生 `composite_reference_cycle`。这只是示意结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 组件变换、轮廓和渲染不在范围内。深度比较需要来自同一产物的完整本地图结构。
- 结果正常仅适用于所提供的捕获数据和所选配置。

## 安全与副作用

仅读取一个明确指定且稳定的本地证据文件。使用经过审查的捕获数据，并在适当时删去私有路径和标识符。代码不发起网络请求，不执行写入或子进程。

## 来源和相关技能

- [OpenType 1.9.1，glyf](https://learn.microsoft.com/en-us/typography/opentype/spec/glyf)
- [design-how-make-font](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/design-how-make-font/SKILL.md)
- [better-typography](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/better-typography/SKILL.md)
