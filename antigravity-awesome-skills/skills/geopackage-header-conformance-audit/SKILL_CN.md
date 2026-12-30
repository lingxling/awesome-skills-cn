---
name: geopackage-header-conformance-audit
description: "根据精确的 SQLite 签名以及记录的 application 和 user 版本，识别暂存的 GeoPackage 1.4.0 传输文件。"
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

# GeoPackage 头部符合性审计

## 概述

根据精确的 SQLite 签名以及记录的 application 和 user 版本，识别暂存的 GeoPackage 1.4.0 传输文件。请在指定的输入数据和检查范围内解读结果。

## 适用时机

- 导出的 .gpkg 文件被识别为其他 SQLite 应用或版本时使用。
- 如果文件已识别，但其中列出的表缺失，请选择 `geopackage-contents-table-link-audit`。

## 前置条件

使用 Python 3.12 和标准库，并准备一份已授权的小型本地采集数据。准备[验证代码块](references/verification.md)，并在执行前检查支持的输入。

## 工作原理

### 1. 收集证据

提供 header_hex，其中包含从本地产物读取的前 100 个字节，采集时不要打开 SQLite 架构。

### 2. 评估记录

检查 SQLite 标记和页大小编码，提取偏移 68 处的无符号大端序 application_id 及偏移 60 处的 user_version，并与选定配置比较。

### 3. 验证结果

报告最先发现的相关问题的代码和位置。若缺少观测数据，请说明由此带来的不确定性。保留测试样例的输入和预期输出，方便他人独立复现。

## 示例

> 检查此发布产物，因为导出的 .gpkg 文件被识别为其他 SQLite 应用或版本。

普通 SQLite 头部的 application_id 为零时，会产生 geopackage_application_id。这是示例结果。运行 `python -I verify.py --self-test` 并比较结构化输出。

## 限制

- 头部证据无法证明数据库完整性、表是否存在，或与其他 GeoPackage 版本的兼容性。
- 通过检查的结果仅适用于所提供的采集数据和选定配置。

## 安全与副作用

读取一个明确选定且稳定的本地证据文件。使用经过审查的采集数据，并视情况删去私有路径和标识符。代码不会发起网络请求、执行写入或启动子进程。

## 来源与相关技能

- [OGC GeoPackage 1.4.0 容器和 SQLite 文件头](https://www.geopackage.org/spec140/)
- [geospatial-python](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geospatial-python/SKILL.md)
- [geoparquet-metadata-validation](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/geoparquet-metadata-validation/SKILL.md)
- [sqlite-development](https://github.com/sickn33/agentic-awesome-skills/blob/6c7b341823618ce04329bd675b5059e80235691e/skills/sqlite-development/SKILL.md)
