---
name: ddd-context-mapping
description: "使用 DDD 上下文映射模式梳理限界上下文之间的关系，并定义集成契约。"
risk: safe
source: self
tags: [ddd, context-map, anti-corruption-layer, integration]
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/06ed188143e36eedde2d711f2fc0860a8e3a4ae7/LICENSE"
license_attribution: "Original guide by rcigor in PR #98 under the MIT terms in effect on acceptance. Retain LICENSE. Later AAS prose and third-party material have separate terms."
---

# DDD 上下文映射

## 适用场景

- 定义限界上下文之间的集成模式。
- 防止领域概念泄漏到服务边界之外。
- 在迁移期间规划防腐层。
- 明确契约的上游与下游归属。

## 不适用场景

- 系统只有一个上下文且没有集成。
- 只需要设计内部类。
- 正在选择云基础设施工具。

## 指引

1. 列出所有上下文组合及依赖方向。
2. 为每组关系选择模式。
3. 定义转换规则和归属边界。
4. 补充故障模式、回退行为和版本策略。

如需详细映射结构，请打开 `references/context-map-patterns.md`。

## 输出要求

- 覆盖所有上下文组合的关系图
- 契约归属矩阵
- 转换与防腐层决策
- 已知耦合风险及缓解计划

## 示例

```text
使用 @ddd-context-mapping 定义 Checkout 如何与 Billing、Inventory 和 Fraud
上下文集成，并说明防腐层（ACL）和契约归属。
```

## 限制

- 此技能不能替代 API 级别的模式设计。
- 单靠此技能无法保证组织层面的协同一致。
- 团队归属发生变化时应重新审视映射。
