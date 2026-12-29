---
name: "effect-smol-migration-guidance"
description: "核实公共 API 的替代方案，据此更新 Effect v3 到 v4 的迁移注解和自动生成的指南。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/migration-guidance"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 维护 Effect v3 到 v4 迁移指南

## 适用场景

核实公共 API 的替代方案，据此更新 Effect v3 到 v4 的迁移注解和自动生成的指南。

## 工作流程

盘点受影响的 v3 模块和名称。通过实现、测试和有代表性的使用者调用，核实拟议的 v4 替代方案。注明行为差异、服务要求和不支持的映射。按照检出版本的迁移策略更新源注解。根据要求的已提交修订版生成内容，检查是否有无关改动或过时引用；若因代码尚未提交而推迟生成，则予以记录。

## 示例

记录一个迁移到其他位置的 v3 API，并在更新生成的迁移指南前编译建议的 v4 调用。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[注解](annotations.md)、[生成](generation.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/migration-guidance)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
