---
name: implement
description: "根据产品需求文档（PRD）或一组议题完成开发任务。"
risk: critical
source: https://github.com/mattpocock/skills/tree/main/skills/engineering/implement
source_repo: mattpocock/skills
source_type: community
date_added: 2026-07-01
license: MIT
license_source: https://github.com/mattpocock/skills/blob/main/LICENSE
---

## 适用场景

需要根据产品需求文档（PRD）或一组议题完成开发任务时使用。

实现用户在 PRD 或议题中描述的工作。

在事先约定的测试边界上使用项目实际的测试流程。`/tdd` 是上游命令，当前宿主环境未必提供。保留随附的计划和现有待办事项。

开发过程中经常运行类型检查和单个测试文件，最后运行一次完整测试套件。

审查所有改动的最终差异和实际验证结果。仅在 `/review` 可用时调用该命令，否则直接进行审查。

遵循仓库规范，在主题分支上仅提交获准的改动。检查暂存文件，保留无关工作。不要向受保护的默认分支提交，也不要仅凭实现请求就发布成果。

## 示例

**用户请求**

> 根据 PRD 或一组议题完成一项开发任务。

## 限制

- 仅在任务明确符合上游技能的用途和本地项目背景时使用。
- 应用变更前，核实命令、生成的代码、依赖项、凭据和外部服务的行为。
- 示例不能替代针对具体环境的测试、安全审查，也不能代替用户对破坏性操作或产生费用的操作的授权。
