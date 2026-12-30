---
name: domain-modeling
description: "建立并完善项目的领域模型。用户希望明确领域术语、建立统一语言、记录架构决策，或其他技能需要维护领域模型时使用。"
category: "architecture"
risk: "safe"
source: "community"
source_repo: "mattpocock/skills"
source_type: "community"
date_added: "2026-06-19"
author: "Matt Pocock"
license: "MIT"
license_source: "https://github.com/mattpocock/skills/blob/main/LICENSE"
tags:
  - architecture
  - workflow
  - coding-agents
tools:
  - claude-code
  - codex-cli
  - cursor
---

# 领域建模

## 适用场景

建立并完善项目的领域模型。用户希望明确领域术语、建立统一语言、记录架构决策，或其他技能需要维护领域模型时使用。

_来源为 [mattpocock/skills](https://github.com/mattpocock/skills)（MIT）。_

在设计过程中主动构建和完善项目的领域模型。这里强调*主动*建模，包括质疑用词、构造边界场景，在术语定义和决策明确后立即记录下来。仅仅为了查阅词汇而*阅读* `CONTEXT.md` 是任何技能都能做到的日常操作。需要改变领域模型时，才用到这项技能。

## 文件结构

大多数仓库只有一个上下文。

```
/
├── CONTEXT.md
├── docs/
│   └── adr/
│       ├── 0001-event-sourced-orders.md
│       └── 0002-postgres-for-write-model.md
└── src/
```

如果根目录存在 `CONTEXT-MAP.md`，说明仓库有多个上下文。映射文件会指出每个上下文的位置。

```
/
├── CONTEXT-MAP.md
├── docs/
│   └── adr/                          ← 系统级决策
├── src/
│   ├── ordering/
│   │   ├── CONTEXT.md
│   │   └── docs/adr/                 ← 仅适用于该上下文的决策
│   └── billing/
│       ├── CONTEXT.md
│       └── docs/adr/
```

等到有内容可写时再创建文件。如果还没有 `CONTEXT.md`，在第一个术语的定义确定时创建。如果还没有 `docs/adr/`，等到需要第一份架构决策记录（ADR）时再创建。

## 会话期间

### 对照术语表检查用词

用户使用的术语与 `CONTEXT.md` 已有定义冲突时，立即指出。例如，“术语表中‘取消’的定义是 X，你刚才的意思似乎是 Y。这里具体指哪一种？”

### 澄清模糊的说法

遇到含义模糊或一词多义的表述，建议一个准确的规范术语。例如，“你说的‘账户’指客户（Customer）还是用户（User）？这是两个不同的概念。”

### 讨论具体场景

讨论领域中的概念关系时，用具体场景检验这些关系。构造能够暴露边界情况的例子，促使用户明确各个概念之间的界限。

### 与代码交叉核对

用户描述某项功能的运作方式时，核对代码是否与之相符。发现矛盾就指出来，例如，“代码会取消整个订单，你刚才说允许部分取消。应以哪个为准？”

### 随时更新 CONTEXT.md

术语一旦确定，立即更新 `CONTEXT.md`，避免事后集中整理。使用 [CONTEXT-FORMAT.md](./CONTEXT-FORMAT.md) 中的格式。

`CONTEXT.md` 不应包含任何实现细节。请勿将 `CONTEXT.md` 当作规格说明、草稿纸或存放实现决策的地方。它只用作术语表。

### 谨慎建议编写 ADR

只有同时满足以下三个条件，才建议创建 ADR。

1. **难以逆转**。日后改变主意需要付出显著成本。
2. **缺少背景时难以理解**。后来阅读的人会疑惑“当时为什么这样做？”
3. **确实经过权衡**。当时存在可行的替代方案，出于明确的理由才选定当前方案。

任一条件不满足就跳过 ADR。编写时采用 [ADR-FORMAT.md](./ADR-FORMAT.md) 中的格式。

## 限制

- 如果流程指定了上游工具、账户、API 密钥或本地环境，需要先满足相应条件。
- 未经用户明确批准，不得执行破坏性操作、变更生产环境、产生费用或对外发送消息。
- 将生成的成果或建议定稿前，先对照用户的实际资料进行核验。
