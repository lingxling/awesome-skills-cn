---
name: geopackage-rtree-id-envelope-audit
description: "对照独立采集的要素 ID 和 XY 边界检查已保存的 RTree 记录，允许边界向外舍入。"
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

# GeoPackage RTree ID 与包络审计

## 概述

对照独立采集的要素 ID 和 XY 边界检查已保存的 RTree 记录，允许边界向外舍入。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 离线包重建空间索引后，地图平移时找不到已知要素，请使用此技能。
- 如果源几何边界本身存疑，请选择 `geopackage-geometry-envelope-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供 features 和 index_rows 条目，其中包含 id 和 bounds `[min_x,min_y,max_x,max_y]`。feature bounds 为 null 表示几何为空或为 null。

### 2. 评估记录

将非空要素的 ID 与采集到的索引行进行比较。检查索引边界是否包围相应的参考包络，并允许向外舍入。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为离线包重建空间索引后，地图平移时找不到已知要素。

索引边界为 -0.9，截断了独立测得的 -1 最小值时，会产生 spatial_index_envelope_inward。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 需要所选完整表的成对采集数据。不会运行 RTree 触发器、测试性能或复现 SQLite 的浮点舍入策略。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 RTree 扩展](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
