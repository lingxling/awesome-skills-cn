---
name: ai-agent-tool-routing
description: '自主 AI 代理工具路由器寄存器：架构注册、运行时参数强制转换、幂等密钥和错误恢复策略。'
category: engineering
risk: safe
source: self
source_type: self
date_added: "2026-10-01"
author: Ranjeet2063
tags: [ai, agents, tool-use, mcp, llm, automation, python]
tools: []
source_repo: Ranjeet2063/agentic-awesome-skills
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/fa2d4a9e26768e38e093a4b3caff0fb68ca385bd/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #1752. Code and third-party material have separate terms."
---

# 自主 AI 代理工具路由

**这是什么：** 为自主 AI 编码代理使用的外部工具协调发现、运行时执行界限和容错重试策略。

## 概述

为分布式工程和分散应用系统提供 **自主 AI 代理工具路由** 操作的标准化、可审计的框架和数据模型。

## 何时使用此技能

- 当形式化自主 AI 代理工具路由的架构约定、安全不变式或操作限制时使用。
- 当协议开发人员、智能合约审计人员和 AI 工程代理之间需要跨职能审查时使用。
- 当生成可重现的 CSV、SQL DDL、JSON Schema 和 Notion 属性寄存器来跟踪合规性时使用。

## 工作原理

1. 定义目标操作寄存器所需的参数、阈值和身份绑定。
2. 从验证的枚举选择集中选择适当的边界强制值。
3. 导出标准化工件（CSV 表、SQL DDL、JSON Schema）以集成到验证 CI 管道中。

## 字段参考

| # | 字段名 | 类型 | SQL 类型 | JSON Schema 类型 | Notion 属性类型 | 示例值 |
|---|--------|------|----------|------------------|-----------------|--------|
| 1 | 工具定义 ID | `id` | `SERIAL PRIMARY KEY` | `integer` | 文本 | `TOOL-001` |
| 2 | 工具规范名称 | `text` | `VARCHAR(64)` | `string` | 文本 | `stellar_ledger_query` |
| 3 | 目标协议/服务器 | `text` | `VARCHAR(64)` | `string` | 文本 | `Stellar Horizon RPC` |
| 4 | 调用模式 | `select` | `VARCHAR(32)` | `string` | 选择 | `同步` |
| 5 | 强制幂等性 | `select` | `VARCHAR(16)` | `string` | 选择 | `是` |
| 6 | 参数强制转换策略 | `select` | `VARCHAR(64)` | `string` | 选择 | `严格 Pydantic V2` |
| 7 | 速率限制每分钟请求数 | `number` | `INTEGER` | `number` | 数字 | `120` |
| 8 | 重试退避策略 | `select` | `VARCHAR(32)` | `string` | 选择 | `带抖动的指数` |
| 9 | 超时阈值毫秒 | `number` | `INTEGER` | `number` | 数字 | `5000` |
| 10 | 路由器注册状态 | `select` | `VARCHAR(32)` | `string` | 选择 | `活跃已验证` |
| 11 | 最后验证日期 | `date` | `DATE` | `string, format: date` | 日期 | `2026-10-01` |

## 选择选项

**调用模式**

```
同步 | 异步后台 | 定时 Cron
```

**强制幂等性**

```
是 | 否
```

**参数强制转换策略**

```
严格 Pydantic V2 | JSON Schema Draft 7 | 宽容回退
```

**重试退避策略**

```
带抖动的指数 | 线性步长 | 立即还原
```

**路由器注册状态**

```
草稿 | 活跃已验证 | 已弃用 | 已阻止
```

## 关系

- `审计参考` -> 链接到正式审查文档或测试存储库。
- `目标架构` -> 链接到部署的合约或自主代理运行时组件。

## 示例

**提示**

```
我如何为生产环境配置和跟踪自主 AI 代理工具路由？
```

**建议的下一步**

> 生成统一字段架构、SQL DDL 迁移和 JSON 验证架构以注册到您的系统目录中。
>
> 工作流：定义标准 -> 运行自动化验证 -> 记录基线 -> 监控不变式。

## 最佳实践

- 对数值边界和货币金额强制严格类型；避免对关键状态使用非结构化自由文本字段。
- 在每个状态改变提交或参数更改时重新运行验证测试套件。
- 保持示例数据合成且与生产密码密钥或私有端点隔离。

## 限制

- 提供架构规范、数据模型和验证架构；不执行没有授权外部工具的直接交易签署。
- 查询链上状态时需要网络连接和有效的 RPC 凭证。

## 安全与安全性说明

- 所有参数声明 `risk: safe`。不执行任何未授权的状态修改或特权凭证访问。
- 在测试套件和本地验证脚本中使用合成虚拟密钥和模拟地址。

## 常见陷阱

- **问题：** 合约运行时和数据库寄存器之间小数精度不匹配。
  **解决方案：** 始终使用此参考中的显式字段映射验证小数。
- **问题：** 在状态更新前缺少授权检查。
  **解决方案：** 在部署前针对安全审计寄存器进行交叉验证。

## 相关技能

- @ai-prompt-regression-testing - 涵盖提示回归基线和偏差。
- @web3-rate-limiting-circuit-breaker - 提供操作护栏和阈值断路器。
- @cross-chain-relayer-audit - 涵盖消息哈希、nonces 和法定人数证明。

## 可重用提示

```
我想为生产协议建立经过验证的自主 AI 代理工具路由寄存器。
指导我完成所需的字段参数，并输出相应的 SQL DDL 和 JSON Schema。
```
