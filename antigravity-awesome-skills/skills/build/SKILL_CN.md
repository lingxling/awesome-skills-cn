---
name: build
argument-hint: "[subcommand] [name]"
metadata:
  author: Shpigford
  version: "1.0"
description: "开发大型功能时使用。调研项目，制定分阶段的实施计划，跟踪进度，并在宣布完成前验证各阶段成果。"
risk: critical
source: community
date_added: "2026-03-06"
license: MIT
license_source: "https://github.com/MaTriXy/skills-shpigford/blob/142f6b206bf5d9000cebee9127718d7e7926cf14/LICENSE"
license_attribution: "Adapted for AAS from Josh Pigford, Shpigford/skills (build/SKILL.md). The linked fork preserves the original notice. Retain LICENSE."
---

大型功能开发流程涵盖调研、规划、跟踪与实施。

## 详细指南

执行本技能前，先阅读[详细指南](references/detailed-guide.md)。其中保留了完整流程与参考资料，必须遵守安全要求、前置条件和验证要求。处理单项任务时可按需阅读相关章节，执行完整流程时应通读指南。

## 适用场景

- 需要系统地调研、规划、实施并跟踪一项大型功能。
- 需要按 `research`、`implementation`、`progress` 或 `phase` 等命名阶段推进功能开发。
- 希望通过一条命令协调当前状态、下一步行动和分阶段交付。

## 示例

在已获授权的项目中运行 `/build status export-csv`。如果实施计划已经存在，但 CSV 编码测试仍然失败，应报告功能仍在实施中，说明失败的测试和下一步修复措施。仅凭三份规划文件无法判断功能已经完成。如果宿主不支持斜杠命令，也可以直接说“查看 export-csv 的状态”。

## 限制
- 仅当任务清楚地符合上述范围时才使用此技能。
- 不要将输出视为环境特定验证、测试或专家评审的替代。
- 写入前检查功能 ID，确认目标路径位于允许的目录内。宿主专有的命令和提问工具均为可选接口。
- 只读的状态查询或调研不代表获得部署授权。请保留已有计划和无关的工作成果。
