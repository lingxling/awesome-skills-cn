---
name: codebase-onboarding
description: 使用 Ontoly 图谱摘要带开发者熟悉代码仓库。适用于用户要求讲解新代码库、识别入口点、梳理包结构或建议首先检查哪些文件的场景。
license: AGPL-3.0-only
compatibility: 可移植 Agent Skills 格式；需要 Ontoly CLI，以及支持 MCP 或 CLI 的编程代理。
metadata:
  ontoly.skill.version: 1.3.3
  ontoly.min.version: 1.3.3
  ontoly.capabilities: ExplainArchitecture, FindEntrypoints, GraphStatistics, FindFeatureOwner,
    EvidencePack
  ontoly.category: onboarding
  ontoly.enhancement: LLM Enhancement
  ontoly.deprecated: 'false'
source_repo: 0xsarwagya/ontoly
source_type: community
source: community
date_added: '2026-09-21'
risk: unknown
---
## 适用场景

<!-- AAS 于 2026-12-12 修改了选择指引和示例。 -->
- 新贡献者需要了解已由 Ontoly 建立索引的仓库中的入口点、关键模块和调用路径时使用。

# 代码库入门

用户要求基于 Ontoly 证据熟悉代码库时使用此技能。

## 必需流程

遵循[共享 Ontoly 流程](reference/workflow.md)、[图谱证据规则](reference/graph.md)、[MCP 用法](reference/mcp.md)、[最佳实践](reference/best-practices.md)和[回退规则](reference/fallbacks.md)。前置元数据中的版本要求优先于配套笔记中较旧的 1.0.0 标记；使用前核实已安装的能力。

## Ontoly 能力

优先使用以下能力：`ExplainArchitecture`、`FindEntrypoints`、`GraphStatistics`、`FindFeatureOwner`、`EvidencePack`。

## 输出约定

返回以下内容：

- 答案或计划
- 已调用的能力
- 图谱证据：节点 ID、边类型、源代码范围，以及可用时的图谱哈希
- 置信度：高、中或低
- 如果检查了仓库文件，说明回退原因

## 边界

不要在技能中实现编译器、查询、MCP、SDK 或业务逻辑。只有 Ontoly 无法回答或需要确认依据时，才搜索仓库文件。

## 资源

- [示例](examples.md)
- [提示模板](templates/repository-onboarding.md)
- [能力说明](reference/capabilities.md)

## 了解更多

- 文档：https://ontoly.xyz/docs
- 此技能的网页：https://ontoly.xyz/skills#codebase-onboarding
- 所有 Ontoly Agent Skills：https://ontoly.xyz/skills
- 通过 skills.sh 安装：https://www.skills.sh/?q=0xsarwagya/ontoly

## 示例

> 我刚加入团队。为了了解新订单是如何存储的，应该从哪里开始？

使用可用的 Ontoly 图谱找出入口点、服务和持久化层。在源代码中确认调用路径，并指出覆盖该路径的测试。

## 限制

- 从上游导入的技能；执行前应核实凭据、权限和安全边界。
- 不能替代环境专属验证、测试或维护者审查。
