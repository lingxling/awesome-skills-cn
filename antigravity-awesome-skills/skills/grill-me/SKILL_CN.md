---
name: grill-me
description: "通过持续追问打磨计划或设计方案。"
disable-model-invocation: true
category: "productivity"
risk: "safe"
source: "community"
source_repo: "mattpocock/skills"
source_type: "community"
date_added: "2026-06-19"
author: "Matt Pocock"
license: "MIT"
license_source: "https://github.com/mattpocock/skills/blob/main/LICENSE"
tags:
  - productivity
  - workflow
  - coding-agents
tools:
  - claude-code
  - codex-cli
  - cursor
---

## 适用场景

通过持续追问打磨计划或设计方案。

_来源为 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT）。_

使用本地可用的 `grilling` 技能，就计划向用户提问。如果宿主环境不支持斜杠命令，直接按该技能的流程逐个提问。先明确预期结果，再检验假设和依赖关系。用户设定的决策条件均已明确，或用户结束访谈时，停止提问。仅仅输出 `/grilling` 这段文字，不能声称已执行该命令。

## 示例

**用户请求**

> 请使用 @grill-me 不断追问，帮我完善计划或设计方案。

## 限制

- 如果流程指定了上游工具、账户、API 密钥或本地环境，需要先满足相应条件。
- 未经用户明确批准，不得执行破坏性操作、变更生产环境、产生费用或对外发送消息。
- 将生成的成果或建议定稿前，先对照用户的实际资料进行核验。
