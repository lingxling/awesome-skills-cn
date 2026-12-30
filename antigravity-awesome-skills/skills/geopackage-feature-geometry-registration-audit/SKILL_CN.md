---
name: geopackage-feature-geometry-registration-audit
description: "检查要素表几何列、声明的 SQL 类型、维度标志和元数据 SRS 是否一致。"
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

# GeoPackage 要素几何注册审计

## 概述

检查要素表几何列、声明的 SQL 类型、维度标志和元数据 SRS 是否一致。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 导出的矢量图层因元数据指向错误的几何声明而无法读取时使用。
- 如果该列已注册，且问题涉及单个几何头，请选择 `geopackage-geometry-envelope-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供 feature_tables，其中包含 table、srs 和 typed_columns 映射；另提供 registrations，其中包含 table、column、geometry_type、srs、z 和 m。

### 2. 评估记录

将每项注册与采集的要素表和列进行匹配。检查每个要素表只有一个几何列，并将列类型和 SRS 与独立声明进行比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的矢量图层因元数据指向错误的几何声明而无法读取。

注册 SRS 为 3857、而 contents SRS 为 4326 时，会产生 geometry_contents_srs_disagrees。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 使用核心要素投影。不会遍历要素行、验证 WKB 类型分配或检查几何有效性。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 几何列](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
