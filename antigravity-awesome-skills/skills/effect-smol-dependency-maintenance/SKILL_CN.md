---
name: "effect-smol-dependency-maintenance"
description: "更新 Effect 工作区的依赖，使清单、锁文件和受影响的测试矩阵保持一致。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/dependency-maintenance"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 维护 Effect 工作区依赖

## 适用场景

更新 Effect 工作区的依赖，使清单、锁文件和受影响的测试矩阵保持一致。

## 工作流程

找出所有清单条目、peer 约束、补丁、设置操作、运行时要求和兼容性声明。只有在共享工具链策略不受影响时，才采用软件包局部变更。对于协同升级，在安装前确定 engines、镜像和工作区工具需要怎样变更。使用已配置的软件包管理器和获准的依赖环境。检查锁文件差异中意外的解析变动、peer 变更、完整性和原生生命周期策略。运行重点正确性检查，并选择匹配的 changeset 流程。

## 示例

升级一个软件包的 peer 依赖，同时维持声明的支持范围，并检查发生变更的 peer 解析结果。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[协同升级](coordinated-upgrades.md)、[清单角色](manifest-roles.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/dependency-maintenance)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
