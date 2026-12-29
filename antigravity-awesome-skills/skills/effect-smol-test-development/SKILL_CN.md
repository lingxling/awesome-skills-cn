---
name: "effect-smol-test-development"
description: "使用 Vitest 和 Tstyche 为 Effect 的运行时行为和公共类型推断补充针对性测试。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/test-development"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 测试 Effect 行为和类型契约

## 适用场景

使用 Vitest 和 Tstyche 为 Effect 的运行时行为和公共类型推断补充针对性测试。

## 工作流程

判断缺陷或变更影响运行时行为、公共类型，还是两者都有。针对 Effect 和资源清理，遵循本地 Vitest 约定。使用 Tstyche 检验可赋值性、推断出的错误、环境要求和显示类型。确认回归测试因预期原因失败后，再接受修复。运行重点测试和适用的根目录检查。报告执行了哪些分支，以及任何平台限制。

## 示例

为一个重载编写测试，同时检查运行时结果，并明确断言可接受和拒绝的调用形式对应的类型。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[显示类型](displayed-types.md)、[运行时](runtime.md)、[类型](types.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/test-development)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
