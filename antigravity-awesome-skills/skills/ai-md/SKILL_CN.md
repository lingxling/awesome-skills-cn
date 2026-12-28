---
name: ai-md
description: "将人工编写的 CLAUDE.md 转换为 AI 原生结构化标签格式。经过 4 个模型验证。相同规则，更少令牌，更高合规性。"
risk: safe
source: community
date_added: "2026-03-11"
license: MIT
license_source: "https://github.com/sstklen/ai-md/blob/4a53d7274d31e6ff62e9ef85ca17de3f63f97113/LICENSE"
license_attribution: "MIT applies to the upstream guide adapted for AAS from https://github.com/sstklen/ai-md/blob/4a53d7274d31e6ff62e9ef85ca17de3f63f97113/SKILL.md. The original material is in references/detailed-guide.md. See the explicit grant from sstklen in PR #268. Retain LICENSE. Later AAS prose has separate terms."
---

# AI.MD v4 — 完整的 AI 原生转换系统

## 详细指南

在执行此技能前，请阅读[详细指南](references/detailed-guide.md)。它保留了完整的程序和参考材料。将其安全性、前置条件和验证要求视为强制性的。对于专注工作，加载相关章节；对于端到端工作，完整阅读指南。

## 何时使用此技能

- 当您的 CLAUDE.md 很长但 AI 仍忽略您的规则时使用
- 当详细系统指令导致令牌使用过高时使用
- 当您想优化任何 LLM 系统提示以提高合规性时使用
- 当在 AI 工具（Claude、Codex、Gemini、Grok）之间迁移规则时使用

## 限制
- 仅在任务与上述描述范围明确匹配时使用此技能。
- 不要将输出视为环境特定验证、测试或专家审查的替代品。
- 如果缺少必要的输入、权限、安全边界或成功标准，请停止并寻求澄清。
