---
name: geopackage-tile-matrix-set-extent-audit
description: "根据矩阵尺寸、瓦片尺寸和投影像素大小重新计算 GeoPackage 瓦片矩阵范围。"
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

# GeoPackage 瓦片矩阵集范围审计

## 概述

根据矩阵尺寸、瓦片尺寸和投影像素大小重新计算 GeoPackage 瓦片矩阵范围。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 某个缩放级别覆盖的地图区域与其声明的矩阵集不同时使用。
- 如果需要检测重复瓦片或超出范围的行列值，请选择 `geopackage-tile-coordinate-range-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供 min_x、min_y、max_x、max_y，以及包含 zoom、width、height、tile_width、tile_height、pixel_x 和 pixel_y 的 levels。包络和像素单位必须使用相同的精确整数比例表示。

### 2. 评估记录

针对每个缩放级别分别计算 X 和 Y 方向的乘积，并与同一声明的瓦片矩阵集范围进行比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为某个缩放级别覆盖的地图区域与其声明的矩阵集不一致。

三行矩阵，每块瓦片为 128 像素且 pixel_y 为 1 时，所需范围为 384。若只有两行，则会产生 tile_matrix_extent_disagrees。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 仅支持精确的整数比例采集数据。不会判断近似浮点容差、CRS 转换或瓦片覆盖情况。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 瓦片矩阵集](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
