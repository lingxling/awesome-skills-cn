---
name: "effect-smol-performance-analysis"
description: "通过相同的测试样例和可重复的测量，比较 Effect 运行时性能或 TypeScript 类型检查开销。"
category: "development"
risk: "safe"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/performance-analysis"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 测量 Effect 运行时和类型性能

## 适用场景

通过相同的测试样例和可重复的测量，比较 Effect 运行时性能或 TypeScript 类型检查开销。

## 工作流程

分析前先运行正确性检查。根据回归情况选择运行时或类型分析分支。在基准版本和目标版本上使用相同的目标操作和输入，并固定运行时或编译器标志及版本。将运行时样本的预热阶段与稳定阶段分开。比较类型开销时，使用相同的文件包含关系，并记录诊断计数器和耗时。对无法解释的结果重复测量，并说明环境噪声、选用的阈值以及未测量的检查。

## 示例

在两个提交之间，使用同一版本的 TypeScript 比较同一个函数重载测试样例的检查耗时和类型实例化次数。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[运行时](runtime.md)、[类型](types.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/performance-analysis)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
