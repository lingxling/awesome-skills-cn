---
name: "effect-smol-bundle-analysis"
description: "比较不同版本中同一组 Effect 打包测试样例的产物，核实包体积和模块组成的变化。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/bundle-analysis"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 分析 Effect 打包体积

## 适用场景

比较不同版本中同一组 Effect 打包测试样例的产物，核实包体积和模块组成的变化。

## 工作流程

先阅读当前版本的 bundle-tool README。根据问题选择比较现有测试样例、使用用户指定的临时样例，或生成模块组成报告。直接测量前先构建当前软件包。各轮比较应固定解析器配置、代码版本和测试样例。解读标签前先检查原始模块数据。记录变更前后的字节数，并解释显著差异。保留与本次任务无关的比较状态，只清理请求范围内的临时样例。

## 示例

在基准版本和目标版本中测量同一条导入语句带来的体积开销，核实压缩后的体积差异是否由新增依赖造成。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/bundle-analysis)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
