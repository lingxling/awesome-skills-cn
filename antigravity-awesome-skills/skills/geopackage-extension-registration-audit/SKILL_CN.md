---
name: geopackage-extension-registration-audit
description: "将选定的预期扩展注册项与暂存的 GeoPackage 目录进行比较，并检测作用域含混的情况。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-05"
author: Koushik-Katkam
tags: [geopackage, validation, offline]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/ba1f53c01b92748068f2e2a2d2fd2efaef817392/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #2972. Code and third-party material have separate terms."
---

# GeoPackage 扩展注册审计

## 概述

将选定的预期扩展注册项与暂存的 GeoPackage 目录进行比较，并检测作用域含混的情况。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 导出器创建了扩展表或列，却没有发布其预期注册项时使用。
- 如果注册项存在，但某个关系指向不存在的 ID，请选择 `geopackage-related-tables-mapping-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供由 extension、table、column 和 scope 构成的 required 与 declared 数组。对于适用的包级或表级目标，请使用 null。

### 2. 评估记录

检查作用域和附加对象的形状。将每个项目要求的注册项与其选定作用域匹配，并描述重复声明。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出器创建了扩展表或列，却没有发布其预期注册项。

一项预期为只写的 RTree 注册项被采集为读写时，会产生 selected_extension_registration_disagrees。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 仅审计所提供的预期注册项和选定的结构规则。不会执行或获取任何扩展。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 扩展机制](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
