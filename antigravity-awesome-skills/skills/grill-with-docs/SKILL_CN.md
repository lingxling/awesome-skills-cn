---
name: grill-with-docs
description: "通过持续追问打磨计划或设计方案，并在讨论过程中编写架构决策记录（ADR）和术语表。"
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

通过持续追问打磨计划或设计方案，并在讨论过程中编写架构决策记录（ADR）和术语表。

_来源为 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT）。_

按照已安装的 `grilling` 流程，每次提出一个关键问题。先查看现有 ADR 和术语表的编写规范。在获准编辑的项目文档中，只把已确认的回答记为结论。将尚未定案的提议标为 Proposed，保留存在冲突的备选方案，并审查最终的变更差异。仅在 `domain-modeling` 已安装且与任务相关时使用它，不要凭空添加对斜杠命令的依赖。

## 示例

**用户请求**

> 请使用 @grill-with-docs 追问计划或设计中的细节，同时整理 ADR 和术语表。

## 限制

- 如果流程指定了上游工具、账户、API 密钥或本地环境，需要先满足相应条件。
- 未经用户明确批准，不得执行破坏性操作、变更生产环境、产生费用或对外发送消息。
- 将生成的成果或建议定稿前，先对照用户的实际资料进行核验。
