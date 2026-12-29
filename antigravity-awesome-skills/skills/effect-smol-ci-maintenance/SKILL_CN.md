---
name: "effect-smol-ci-maintenance"
description: "审查或更新 Effect 的 GitHub Actions，逐项核对各作业的触发条件、代码版本、权限和制品的可信来源。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/ci-maintenance"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 维护 Effect GitHub Actions

## 适用场景

审查或更新 Effect 的 GitHub Actions，逐项核对各作业的触发条件、代码版本、权限和制品的可信来源。

## 工作流程

识别受影响的工作流、复合操作和调用方。逐个作业记录触发条件、执行者、检出的修订版、令牌权限、输入以及输出和制品的使用方。查阅当前官方文档，确认事件和权限行为。适用时使用仓库共享设置。将权限保持在最低限度，把操作固定到已核实的完整 SHA，将不可信值作为数据进行验证，并让取消策略与作业副作用相匹配。运行针对性的静态检查，并报告哪些检查需要在 GitHub 上实际执行。

## 示例

审核一个会使用构建制品的工作流，并在提出修改前确认生成该制品的运行、head 和信任边界。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[特权工作流](privileged-workflows.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/ci-maintenance)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
