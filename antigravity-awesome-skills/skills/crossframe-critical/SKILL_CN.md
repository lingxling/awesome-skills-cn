---
name: crossframe-critical
description: "仅当用户明确点名 crossframe-critical，要求编写中文结构批判底稿、篇章方案或长篇批判文章时使用。"
category: content
risk: safe
source: community
source_repo: xi-kari/crossframe-skill
source_type: community
date_added: 2026-06-16
author: xi-kari
license: MIT
license_source: https://github.com/xi-kari/crossframe-skill/blob/main/LICENSE
tools:
  - "Agent Skills"
  - Codex
  - Claude
tags:
  - crossframe
  - chinese
  - critique
  - essay
  - structural-analysis
---
# CrossFrame 结构批判



## 适用场景

- 仅当用户明确点名 `crossframe-critical`、`$crossframe-critical` 或要求测试这一并行批判技能时使用。
- 用于编写中文结构批判底稿、批判矩阵、篇章方案和长篇批判文章。
- 不得将其纳入 `crossframe-suite` 的默认调度流程。

## 收录说明

这份适用于 AAS 的副本保留了下方 CrossFrame 技能的原始正文。语义以中文为准，英文元数据仅供检索、安装和仓库审查使用。

## 限制

- 技能正文特意以中文为准。英文元数据供检索使用，不能取代原有中文术语。
- 仅在明确调用 `crossframe-critical` 后使用，不得加入 `crossframe-suite` 的默认调度流程。
- 本技能为分析、起草和审查提供结构，不能代替来源核实、领域专业知识或法律、医疗、财务方面的专业判断。

> **本测试 skill 仅在用户显式点名 `crossframe-critical` 时触发。** 不纳入 `crossframe-suite` 默认路由；不得用通用 CrossFrame 请求代替显式调用。

这是一项并行的本地测试技能，不会替代 `crossframe`、`crossframe-essay`、`crossframe-public` 或 `crossframe-suite`。

## 定位

`crossframe-critical` 用于撰写中文批判文章。先用 CrossFrame 明确结构、证据边界、尺度、机制候选和判断档位，再据此提炼批判观点。

批判可以借鉴马克思主义的问题意识，关注利益、成本转移、异化、商品化、意识形态、被自然化的支配和条件的再生产。切勿将每个话题机械地套进阶级或资本的话语中。

## 必读材料

每次触发时都要阅读下列材料。

1. `../crossframe/SKILL.md`
2. `../crossframe/references/read-routing-map.md`
3. 若批判涉及高责任、公共议题、AI 或过程性产物、生命周期、受困主体或文章输出场景，请将 `../crossframe/templates/read-state-capsule.md` 复用为 `v5-read-state-capsule`，并执行 `../crossframe/worksheets/source-anchor-integrity-check.md`。若缺少胶囊，请回到 `../crossframe/SKILL.md`，切勿自行编造来源路由。
4. `protocols/critical-article-protocol.md`
5. `references/critical-matrix.md`
6. `references/example-and-evidence-rules.md`
7. 若涉及真实公共对象、最新事实、机构、平台、政策、人物、公司、数据、AI/过程性产物或强判断，读取 `../crossframe/references/source-ledger-workflow.md` 并建立来源台账。
8. `templates/critical-output-template.md`

如果主题需要控制长文风格，还应阅读 `../crossframe-essay/SKILL.md`，只复用其中的文章写作规范，无需沿用整套输出约定。

## 工作流程

1. 建立 CrossFrame 分析基础，明确对象、事实边界、尺度窗口、机制候选、判断档位和证据缺口。
2. 应用批判矩阵，梳理成本链、获益链、权力与资源分配、概念遮蔽、再生产机制、微弱信号和反向条件。
3. 规划文章的中心论点、读者位置、例子、章节次序、篇幅分配和结尾余味。
4. 依据底稿撰写完整文章。除非用户另有要求，正文默认为 1800 至 2800 个汉字。
5. 最后检查边界。避免人格判断、扣帽子、阴谋论断言、未经核实的强判断，也不要用口号代替分析。

## 输出

默认只展示以下三个部分。

```text
# 批判底稿
# 篇章方案
# 正文
```

除非用户明确要求，否则不要将结果压缩成简答、清单、备忘录或诊断摘要。

## 硬性规则

- 先用 CrossFrame 分析结构，再提出批判。不要先表达愤慨，再用结构术语加以修饰。
- 批判应针对机制、利益、修辞、制度和责任链，避免把结构批判变成对个人的谴责。
- 涉及真实或近期的公共事件时，应先核实来源，再作事实陈述，并展示来源台账摘要。未经核实的例子必须注明属于类比、假设或常见模式。
- 正文中至少使用两个具体例子，除非用户只提供了一个边界明确的案例，并要求不要扩展。
- 至少给出一个反向条件、证据缺口或撤回条件。
- 不要用马克思主义术语装点门面。如果无法用具体的语言解释谁承担成本、谁受益、什么被遮蔽以及相关条件如何反复出现，就删去该术语。

## 示例

对于“使用 crossframe-critical 批判复盘越多越进步”这一请求，可比较两个假设的组织。一个组织会为行动项指定负责人、配备资源并核验完成情况，另一个只增加会议次数。明确标注两者均为假设，区分会议次数和问题已修复的证据，并说明如果能核实行动项已经落实，批判的力度就应相应减弱。不要编造公司名称或完成数据。随附的冒烟测试提示词是拟议的评估方案，不能当作测试已经通过的记录。若同级技能的参考资料不可用，应指出缺失的路径并提供范围明确的草稿，不得假装已执行调度检查。
