---
name: "effect-smol-changesets"
description: "评估 Effect 软件包的变更对使用者的影响，编写相应的变更记录和迁移说明。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/changesets"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 编写 Effect Changeset

## 适用场景

评估 Effect 软件包的变更对使用者的影响，编写相应的变更记录和迁移说明。

## 工作流程

检查完整差异并识别受影响的已发布软件包。检查导出名称、入口点、输入、默认值、必需服务、运行时行为、生命周期、中断、错误以及传输或持久化的数据。判断现有的有效调用方是否必须修改。必要时用有代表性的旧调用进行验证。遵循当前检出版本中的 changeset 约定。记录一项连贯的面向使用者的变更，注明软件包、版本升级类型和迁移影响；若差异仅涉及内部，则说明为何不需要 changeset。

## 示例

评估默认超时的变更，并记录现有使用者需要如何配置才能保持先前行为。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[编写指南](authoring.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/changesets)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
