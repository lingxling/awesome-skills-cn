---
name: graphql
description: "GraphQL 可让客户端精确获取所需数据，提供统一端点、类型化模式和自省功能。灵活性也会带来风险，缺乏适当控制时，客户端构造的查询可能导致服务器宕机。"
risk: safe
source: vibeship-spawner-skills (Apache 2.0)
date_added: 2026-02-27
license: Apache-2.0
license_source: "https://github.com/vibeforge1111/vibeship-spawner-skills/blob/70b2e1062fc6a38fce854226c27097a87732cb5f/README.md"
license_attribution: "Adapted from vibeforge1111/vibeship-spawner-skills for AAS. See LICENSE for the upstream terms."
---

# GraphQL

GraphQL 可让客户端精确获取所需数据，提供统一端点、类型化模式和自省功能。灵活性也会带来风险，缺乏适当控制时，客户端构造的查询可能导致服务器宕机。

本技能涵盖模式设计、解析器、使用 DataLoader 避免 N+1 查询问题、微服务的联邦架构，以及通过 Apollo 或 urql 集成客户端。关键在于把 GraphQL 当作契约。模式本身就是 API 文档，务必仔细设计。

2025 年的经验是要根据场景选择 GraphQL。对于简单的增删改查，REST 更直接。对于追求高性能的公共 API，配合缓存的 REST 更有优势。数据关系复杂、各客户端需求差异较大时，适合使用 GraphQL。

## 详细指南

使用本技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整的操作流程和参考资料，必须遵守安全要求、先决条件和验证要求。处理专项任务时可按需阅读相关章节，执行完整流程时请通读指南。

## 适用场景
- 用户直接提及或需求涉及 GraphQL
- 用户直接提及或需求涉及 GraphQL 模式（schema）
- 用户直接提及或需求涉及 GraphQL 解析器（resolver）
- 用户直接提及或需求涉及 Apollo Server
- 用户直接提及或需求涉及 Apollo Client
- 用户直接提及或需求涉及 GraphQL Federation
- 用户直接提及或需求涉及 DataLoader
- 用户直接提及或需求涉及 GraphQL Codegen
- 用户直接提及或需求涉及 GraphQL 查询（query）
- 用户直接提及或需求涉及 GraphQL 变更操作（mutation）

## 示例

**用户请求**

> 请使用 @graphql 让客户端精确获取所需的数据。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
