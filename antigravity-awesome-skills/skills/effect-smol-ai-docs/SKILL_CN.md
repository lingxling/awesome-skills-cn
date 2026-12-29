---
name: "effect-smol-ai-docs"
description: "更新 Effect AI 文档的源文件，核对生成的 LLMS.md、示例和内容覆盖范围。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/ai-docs"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 维护 Effect AI 文档

## 适用场景

更新 Effect AI 文档的源文件，核对生成的 LLMS.md、示例和内容覆盖范围。

## 工作流程

阅读 `ai-docs/` 下的源指南。将对应源章节与生成的 LLMS.md、公共 API 和邻近示例进行比较。只编辑源文件，运行仓库的 AI 文档生成器，并检查渲染后的差异是否缺少章节或顺序错误。编译受影响的 TypeScript 示例并运行相关检查。报告无关的生成变更，并在提交前处理这些变更。

## 示例

为已变更的 schema API 添加指南，并核验总览指南文件与源示例一致。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/ai-docs)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
