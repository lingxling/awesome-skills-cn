---
name: copilot-sdk
description: "构建以编程方式与 GitHub Copilot 交互的应用程序。该 SDK 通过 JSON-RPC 封装 Copilot CLI，支持会话管理、自定义工具、钩子、MCP 服务器集成，以及 Node.js、Python、Go 和 .NET 中的流式传输。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/microsoft/skills/blob/a1b318068e7066d459ab041d95402851a0d1dd4a/LICENSE"
license_attribution: "Adapted for AAS from microsoft/skills (.github/skills/copilot-sdk/SKILL.md)."
---

# GitHub Copilot SDK

构建以编程方式与 GitHub Copilot 交互的应用程序。该 SDK 通过 JSON-RPC 封装 Copilot CLI，支持会话管理、自定义工具、钩子、MCP 服务器集成，以及 Node.js、Python、Go 和 .NET 中的流式传输。

## 详细指南

执行此技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整流程和参考资料。安全要求、前置条件和验证要求均须遵守。针对特定任务，请加载相关章节；要端到端完成任务，请通读整份指南。

## 前置条件

- **GitHub Copilot CLI** 已安装并完成身份验证（运行 `copilot --version` 进行验证）
- **GitHub Copilot 订阅**（个人版、商业版或企业版）；BYOK 无需订阅
- **运行时：** Node.js 18+ / Python 3.8+ / Go 1.21+ / .NET 8.0+

## 适用时机
当应用需要以编程方式管理 GitHub Copilot SDK 会话时使用。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
