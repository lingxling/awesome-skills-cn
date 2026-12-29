---
name: create-pr
description: pr-writer 的别名。用户明确要求“create-pr”或提及旧技能名称时使用。将请求转交给规范的 PR 编写工作流。
risk: critical
source: community
date_added: "2026-01-30"
license: Apache-2.0
license_source: "https://github.com/getsentry/skills/blob/d79895a764e63f88815589c9cccc32773f45ee3e/LICENSE"
license_attribution: "Adapted for AAS from getsentry/skills (plugins/sentry-skills/skills/create-pr/SKILL.md)."
---

# 别名：create-pr

保留此技能名称以维持兼容性。

## 适用时机
- 用户明确要求 `create-pr` 或提及旧技能名称时。
- 需要将创建拉取请求的工作转交给规范的 `pr-writer` 工作流时。
- 任务专门涉及编写或更新拉取请求，而非一般 Git 操作时。

使用可用的 `pr-writer` 技能作为创建和编辑拉取请求的规范工作流。如果客户端要求使用限定技能名称，请使用提供此技能的插件限定名称，不要假设存在外部命名空间。

确认已实际安装 `pr-writer`；否则报告缺少此依赖。仓库自身的维护者和合并规则仍然适用。

如果通过 `create-pr` 调用，请运行 `pr-writer` 中记录的相同工作流和约定。

## 示例

**用户请求：**

> 为当前分支创建拉取请求，遵循仓库模板，并包含验证结果。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
