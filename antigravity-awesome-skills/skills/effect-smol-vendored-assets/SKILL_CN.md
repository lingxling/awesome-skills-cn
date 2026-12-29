---
name: "effect-smol-vendored-assets"
description: "更新 Effect 仓库中随附的第三方资源，固定来源版本、保留许可声明，验证生成结果可复现并核实对使用方的影响。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/vendored-assets"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 更新 Effect 随附的第三方资源

## 适用场景

更新 Effect 仓库中随附的第三方资源，固定来源版本、保留许可声明，验证生成结果可复现并核实对使用方的影响。

## 工作流程

找出资源的所有者、生成器、不可变来源和所有随包分发的使用方。检查许可证、嵌入的声明和 source map 归属信息。修改生成器或精确导入来源，然后重复生成以确认稳定性。审核完整差异中的代码、URL、运行时抓取、编码、大小和依赖影响。运行重点使用方检查，比较相关 打包产物的字节数；若影响到使用方，则遵循仓库 changeset 规则。

## 示例

刷新一个固定版本的浏览器资源，并证明重新生成的字节稳定，且声明仍出现在分发的软件包中。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 附带资源

按任务需要查阅随附的参考资料，包括[浏览器资源](browser-assets.md)。请在目标 Effect 工作区中运行命令。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/vendored-assets)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
