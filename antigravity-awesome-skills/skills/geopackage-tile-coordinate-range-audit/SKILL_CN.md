---
name: geopackage-tile-coordinate-range-audit
description: "检查暂存离线栅格金字塔中的瓦片行列范围和坐标唯一性。"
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

# GeoPackage 瓦片坐标范围审计

## 概述

检查暂存离线栅格金字塔中的瓦片行列范围和坐标唯一性。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 栅格瓦片导出器混用了缩放级别尺寸或使用从 1 开始的瓦片地址时使用。
- 如果坐标在范围内，但不同缩放级别覆盖的区域不一致，请选择 `geopackage-tile-matrix-set-extent-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供包含 zoom、width 和 height 的矩阵，以及来自同一张表、包含 zoom、column 和 row 的瓦片记录。

### 2. 评估记录

根据声明的尺寸解析每个实际占用的缩放级别，并强制执行从零开始的左闭右开边界。检查是否存在重复瓦片坐标。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为栅格瓦片导出器混用了缩放级别尺寸或使用从 1 开始的瓦片地址。

矩阵高度为三时，row 3 会产生 tile_coordinate_out_of_bounds。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 接受有效的稀疏覆盖。不会读取图像二进制，也不会检查每个潜在瓦片是否都存在。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 瓦片坐标](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
