---
name: geopackage-geometry-envelope-audit
description: "根据采集的字节检查 GeoPackageBinary 标准几何头、SRS 和包络边界。"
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

# GeoPackage 几何包络审计

## 概述

根据采集的字节检查 GeoPackageBinary 标准几何头、SRS 和包络边界。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 导出后，某个要素的范围或头信息与其声明的 SRS 不匹配时使用。
- 如果存储的几何看起来正确，但索引查询漏掉该要素，请选择 `geopackage-rtree-id-envelope-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

为一个完整的小型几何体提供 blob_hex，并提供从其采集的几何列中取得的 expected_srs。标准二进制头会决定字节序和包络形状。

### 2. 评估记录

解包前先读取标志位。检查头信息中的 SRS、包络坐标对顺序和空值状态限制。确认存在受支持的 WKB 前缀。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出后，某个要素的范围或头信息与其声明的 SRS 不匹配。

几何被标记为空，但仍带有 XY 包络时，会产生 empty_geometry_has_envelope。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 不解析任意 Well-Known Binary 几何，也不比较其计算出的空间范围。扩展二进制格式不在此配置范围内。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 标准二进制几何](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
