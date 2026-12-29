---
name: "effect-smol-effect-development"
description: "实现或审查 Effect 集成，查阅仓库中相关的 API 指南，并用对应版本的工具检查运行时行为或类型。"
category: "development"
risk: "critical"
source: "https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/effect-development"
source_repo: "sybil-solutions/local-studio"
source_type: "community"
license: "MIT"
license_source: "https://github.com/sybil-solutions/local-studio/blob/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/LICENSE"
author: "Effectful Technologies Inc"
date_added: "2026-11-19"
---

# 使用 Effect API 开发

## 适用场景

实现或审查 Effect 集成，查阅仓库中相关的 API 指南，并用对应版本的工具检查运行时行为或类型。

## 工作流程

识别涉及的 Effect 模块、必需服务和模式。仅针对相关概念搜索已安装版本的 LLMS.md 和源文档。追踪附近代码和测试，以验证本地约定。沿用现有组合风格，并在适用时验证类型化失败、中断和资源清理等行为。如果 API 或版本不存在，记录这一缺口，并以现有本地契约作为回退方案的依据。

## 示例

为一个 Effect 服务添加依赖，并针对工作区版本测试资源获取、类型化失败和释放。

## 限制

需要使用对应的 Effect 工作区和项目指定版本的工具。请遵循本地项目规范，使用获准的测试样例。结论仅适用于已检查的软件包和环境。

## 来源

改编自[固定版本的技能目录](https://github.com/sybil-solutions/local-studio/tree/f65c8af78582f741b62546c93d7c66439f0cd5b1/.repos/effect-smol/.agents/skills/effect-development)。参见 [MIT 许可证](LICENSE)。

Local Studio 在仓库中收录了这份 [Effect v4](https://github.com/Effect-TS/effect-smol) 快照。
