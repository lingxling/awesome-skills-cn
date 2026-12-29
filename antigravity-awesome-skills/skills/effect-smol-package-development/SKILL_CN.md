---
name: "effect-smol-package-development"
description: "在 Effect 工作区中创建或移动软件包，检查注册信息、导出、自动生成的统一导出文件和打包内容。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/package-development"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 注册 Effect 工作区软件包

## 适用场景

在 Effect 工作区中创建或移动软件包，检查注册信息、导出、自动生成的统一导出文件和打包内容。

## 工作流程

比较具有相同运行时和发布角色的最相近软件包。更新相关的工作区发现配置、TypeScript、构建、测试、导出映射和发布流程。使依赖声明与运行时和 peer 角色一致。通过代码生成重新生成归本项目管理的 统一导出文件。验证本地解析、公共类型检查；对于可发布软件包，还要验证 试打包的内容和入口点。遵循仓库 changeset 规则。

## 示例

移动一个可发布的工作区软件包，并确认开发导入和打包后的导出仍能正常解析。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[依赖](dependencies.md)、[发布](publishing.md)、[注册](registration.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/package-development)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
