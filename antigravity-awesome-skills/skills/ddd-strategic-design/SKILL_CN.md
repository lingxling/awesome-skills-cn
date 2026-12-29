---
name: ddd-strategic-design
description: "为复杂业务领域设计 DDD 战略产物，包括子域、限界上下文和统一语言。"
risk: safe
source: self
tags: [ddd, strategic-design, bounded-context, ubiquitous-language]
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/06ed188143e36eedde2d711f2fc0860a8e3a4ae7/LICENSE"
license_attribution: "Original guide by rcigor in PR #98 under the MIT terms in effect on acceptance. Retain LICENSE. Later AAS prose and third-party material have separate terms."
---

# DDD 战略设计

## 适用场景

- 定义核心、支撑和通用子域。
- 按领域边界拆分单体应用或服务版图。
- 让团队和职责归属与限界上下文对齐。
- 与领域专家建立共享的统一语言。

## 不适用场景

- 领域模型稳定且边界已经清晰。
- 只需要战术层面的代码模式。
- 任务纯粹围绕基础设施或 UI。

## 指引

1. 提取领域能力并划分子域。
2. 围绕一致性和归属定义限界上下文。
3. 建立统一语言词汇表及禁用术语。
4. 在实现前通过 ADR 记录上下文边界。

如需详细模板，请打开 `references/strategic-design-template.md`。

## 必需产物

- 子域分类表
- 限界上下文目录
- 含规范术语的词汇表
- 附带理由的边界决策

## 示例

```text
使用 @ddd-strategic-design 将我们的商业领域划分为限界上下文，
对各子域分类，并提出团队职责归属建议。
```

## 限制

- 此技能不会生成可执行代码。
- 没有利益相关者输入时，无法推断业务事实。
- 实现前还应进行战术设计。
