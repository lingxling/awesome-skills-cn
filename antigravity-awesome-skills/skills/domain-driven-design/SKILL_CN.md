---
name: domain-driven-design
description: "规划并引导领域驱动设计工作，从战略建模延伸到战术实现和事件驱动架构模式。"
risk: safe
source: self
tags: [ddd, domain, bounded-context, architecture]
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/06ed188143e36eedde2d711f2fc0860a8e3a4ae7/LICENSE"
license_attribution: "Original guide by rcigor in PR #98 under the MIT terms in effect on acceptance. Retain LICENSE. Later AAS prose and third-party material have separate terms."
---

# 领域驱动设计

## 适用场景

- 需要以明确边界建模复杂业务领域。
- 需要判断引入完整 DDD 是否值得其复杂度。
- 需要将战略设计决策与实现模式衔接起来。
- 根据领域需求规划 CQRS、事件溯源、Saga 或投影。

## 不适用场景

- 问题只是业务复杂度较低的简单 CRUD。
- 只需要局部修复缺陷。
- 无法获取领域知识，也没有可代替的产品专家。

## 指引

1. 在决定全面采用 DDD 前进行可行性检查。
2. 先产出战略设计材料：子域、限界上下文和术语表。
3. 根据当前任务转向相应的专项技能。
4. 为每个阶段定义成功标准和证据。

### 可行性检查

以下条件至少满足两项时，才考虑完整 DDD：

- 业务规则复杂或变化迅速。
- 多个团队之间出现模型冲突。
- 集成契约不稳定。
- 可审计性和明确的不变量至关重要。

### 路由图

- 战略模型和边界：`@ddd-strategic-design`
- 跨上下文集成与转换：`@ddd-context-mapping`
- 战术代码建模：`@ddd-tactical-patterns`
- 读写分离：`@cqrs-implementation`
- 以事件历史作为事实来源：`@event-sourcing-architect` 和 `@event-store-design`
- 长时运行工作流：`@saga-orchestration`
- 读模型：`@projection-patterns`
- 决策记录：`@architecture-decision-records`

如需模板，请打开 `references/ddd-deliverables.md`。

## 输出要求

始终返回：

- 范围和假设
- 当前阶段（战略、战术或事件化）
- 明确列出的产出材料
- 未解决风险和下一步建议

## 示例

```text
使用 @domain-driven-design 评估这个计费平台是否应采用完整 DDD。
然后引导到合适的下一项技能，并列出本周必须产出的材料。
```

## 限制

- 此技能不能替代与领域专家直接开展研讨。
- 此技能不提供特定框架的代码生成。
- 不应以此为简单系统过度设计辩护。
