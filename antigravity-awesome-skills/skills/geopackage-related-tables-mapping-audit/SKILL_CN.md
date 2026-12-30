---
name: geopackage-related-tables-mapping-audit
description: "检查映射记录引用的基表 ID 或相关表 ID 是否已从采集到的 GeoPackage 关系中消失。"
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

# GeoPackage 相关表映射审计

## 概述

检查映射记录引用的基表 ID 或相关表 ID 是否已从采集到的 GeoPackage 关系中消失。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 打包地图可以成功导入，但其关联照片或属性缺失时使用。
- 如果关系扩展本身可能未注册，请选择 `geopackage-extension-registration-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供某一关系采集到的 base_ids 和 related_ids，以及包含 base_id 和 related_id 的映射条目。

### 2. 评估记录

将每对映射分别与引用的主键集合比较。区分缺失的基表键和相关表键。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为打包地图可以成功导入，但其关联照片或属性缺失。

如果媒体映射的 related_id 不存在，会产生 related_table_related_key_missing。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- Related Tables 扩展允许空关系和多对多关系。此配置不会打开媒体、检查关系子类型或重新执行 SQL 约束。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC Related Tables Extension 18-000](https://docs.ogc.org/is/18-000/18-000.html)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
