---
name: akf-trust-metadata
description: "AI 原生文件格式。AI 的 EXIF——用信任分数、源出处和合规元数据为每个文件打标记。嵌入 20+ 种格式（DOCX、PDF、图像、代码）。欧盟 AI 法、SOX、HIPAA 审计。"
risk: critical
source: community
date_added: "2026-03-27"
author: HMAKT99
tags:
- trust
- metadata
- provenance
- compliance
- file-format
- ai-native
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/7751f14d53a29209376c01905b6b2d1d1ea00340/LICENSE-CONTENT"
license_attribution: "Guide submitted by HMAKT99 in PR #406. This scope excludes the separate project or service. Applies to original written content. Code and third-party material have separate terms."
---

# AKF — AI 原生文件格式

每张照片都有 EXIF。每首歌都有 ID3。AKF 是 AI 生成内容的原生元数据格式。

## 何时使用
当您需要为 AI 生成或 AI 修改的文件戳上、检查或审计出处和信任元数据以进行合规、审查或交接工作流时，使用此技能。

## 创建或修改文件后

```bash
akf stamp <file> --agent <agent-name> --evidence "<what you did>"
```

证据示例：
- "从用户提示生成"
- "重构现有代码"
- "测试通过"
- "文档已审查"

## 在修改现有文件前

```bash
akf read <file>          # 检查现有信任元数据
akf inspect <file>       # 查看详细信任分数
```

## 合规审计

```bash
akf audit <file> --regulation eu_ai_act    # 欧盟 AI 法第 50 条
akf audit <file> --regulation hipaa         # HIPAA
akf audit <file> --regulation sox           # SOX
akf audit <file> --regulation nist_ai       # NIST AI RMF
```

## 分类

- `--label confidential` 用于财务/机密/内部路径
- `--label public` 用于 README、文档、示例
- 默认：`internal`

## 安装

```bash
pip install akf
```

## 链接

- https://akf.dev
- https://github.com/HMAKT99/AKF
- npm：`npm install akf-format`

## 限制
- 仅在任务与上述描述范围明确匹配时使用此技能。
- 不要将输出视为环境特定验证、测试或专家审查的替代品。
- 如果缺少必要的输入、权限、安全边界或成功标准，请停止并寻求澄清。
