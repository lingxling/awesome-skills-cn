---
name: "effect-smol-jsdocs"
description: "根据声明、实现、调用位置和文档测试结果，为 Effect 公共 API 编写或审查 JSDoc。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/jsdocs"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 为 Effect 公共 API 编写文档

## 适用场景

根据声明、实现、调用位置和文档测试结果，为 Effect 公共 API 编写或审查 JSDoc。

## 工作流程

阅读声明、实现、公共类型和真实调用点。遵循项目当前的标签、分类和示例规则。编写实用说明，并在需要时补充用法、细节或具体注意事项。审核链接和相关 API。通过目标 doctest 编译可运行示例，并运行仓库的 JSDoc 检查器。不要把内部或不受支持的声明写入公共 API 文档。

## 示例

为一个公共组合子编写文档，提供一个可运行的错误处理示例，并附上经核实、指向最接近替代方案的链接。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[分类](categories.md)、[声明](declarations.md)、[示例](examples.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/jsdocs)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
