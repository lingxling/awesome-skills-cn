---
name: grilling
description: "围绕计划或设计方案持续追问。用户希望在动手之前检验计划能否经得起推敲，或使用了含有“grill”的触发短语时，适合使用此技能。"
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

围绕计划或设计方案持续追问。用户希望在动手之前检验计划能否经得起推敲，或使用了含有“grill”的触发短语时，适合使用此技能。

_来源为 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT）。_

针对用户提供的计划，逐一追问有关的不确定因素，直到既定的决策条件均已明确，或用户结束访谈。沿着设计决策树的各个分支深入，逐一厘清决策之间的依赖关系。为每个问题给出你推荐的答案。

每次只问一个问题，等用户反馈后再继续。一次提出多个问题容易让人无所适从。

如果查看代码库就能找到答案，请直接查阅代码库。

## 示例

**用户请求**

> 请使用 @grilling 围绕我的计划或设计方案深入追问。

## 限制

- 如果流程指定了上游工具、账户、API 密钥或本地环境，需要先满足相应条件。
- 未经用户明确批准，不得执行破坏性操作、变更生产环境、产生费用或对外发送消息。
- 将生成的成果或建议定稿前，先对照用户的实际资料进行核验。
