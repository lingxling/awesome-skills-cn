---
name: geopackage-contents-table-link-audit
description: "将已注册的要素表、瓦片表和属性表与独立盘点的本地暂存 SQL 关系进行比较。"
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

# GeoPackage 内容表链接审计

## 概述

将已注册的要素表、瓦片表和属性表与独立盘点的本地暂存 SQL 关系进行比较。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 重命名后的表仍出现在 gpkg_contents 中，且客户端显示损坏的图层时使用。
- 如果要素表存在，但其空间列注册错误，请选择 `geopackage-feature-geometry-registration-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

将关系作为已批准的表名和视图名提供，并将 contents 作为表名和 data_type 条目提供。两者都应从同一个不可变数据库快照中采集。

### 2. 评估记录

检查注册项是否重复，并针对三种核心数据类型评估已注册的目标名称。将无法识别的扩展数据类型保留为未验证状态。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为重命名后的表仍出现在 gpkg_contents 中，且客户端显示损坏的图层。

一条指向不存在 roads 关系的 features 记录会产生 registered_relation_missing。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不会打开用户数据库、验证列架构或解释已注册的扩展表语义。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 内容](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
