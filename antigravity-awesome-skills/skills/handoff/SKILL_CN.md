---
name: handoff
description: "将当前对话整理成简明的交接文档，方便另一位智能体接手。"
argument-hint: "What will the next session be used for?"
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

将当前对话整理成简明的交接文档，方便另一位智能体接手。

_来源为 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT）。_

撰写交接文档，概述当前对话，让新智能体可以继续工作。新建私有临时目录存放文档，在系统支持的情况下只允许所有者访问。返回文档的绝对路径，并说明操作系统可能清理临时文件。如果用户明确指定了长期保存位置，请将文档存到那里。

写明已核实的状态、未完成的任务、确切的分支名和提交标识、产物路径、实际执行的检查、授权边界、已知阻碍及下一步具体操作。区分观察结果和推测。交接本身不代表获准向其他智能体发送消息。

在文档中加入“建议使用的技能”一节，列出接手的智能体应调用的技能。

产品需求文档（PRD）、计划、架构决策记录（ADR）、议题、提交记录和差异中已有的内容，用路径或 URL 引用即可，避免重复抄写。

隐去 API 密钥、密码和个人身份信息等敏感内容。

如果用户传入了参数，将其视为下一次会话的工作重点，据此调整交接文档。

## 示例

**用户请求**

> 请使用 @handoff 整理当前对话，生成一份方便其他智能体接手的交接文档。

## 限制

- 如果流程指定了上游工具、账户、API 密钥或本地环境，需要先满足相应条件。
- 未经用户明确批准，不得执行破坏性操作、变更生产环境、产生费用或对外发送消息。
- 将生成的成果或建议定稿前，先对照用户的实际资料进行核验。
