---
name: geopackage-srs-catalog-audit
description: "检查所选 GeoPackage 采集数据中的必需空间参考记录、authority ID 和所有 SRS 引用。"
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

# GeoPackage SRS 目录审计

## 概述

检查所选 GeoPackage 采集数据中的必需空间参考记录、authority ID 和所有 SRS 引用。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 暂存图层引用了不存在的 CRS，或转换过程中 WGS 84 记录丢失时使用。
- 如果 CRS 存在，但几何列类型或维度标志不一致，请选择 `geopackage-feature-geometry-registration-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供包含 id、organization、external_id 和 definition 的目录条目，以及来自所选声明的 used_ids。将 null 保持在此列表之外。

### 2. 评估记录

检查必需记录 -1、0 和 4326。比较指定的未定义记录和 4326 对应的权威机构列。解析 used_ids 中的每个 ID。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为暂存图层引用了不存在的 CRS，或转换过程中 WGS 84 记录丢失。

图层使用 3857，但目录中没有相应记录时，会产生 required_srs_missing。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 此技能验证目录标识证据。不会解析 WKT、验证 WGS 84 定义或推断坐标顺序。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 空间参考系统](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
