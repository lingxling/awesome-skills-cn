---
name: context7-auto-research
description: "在 Context7 中解析库，并获取项目所用版本的文档。"
risk: critical
source: community
date_added: "2026-02-27"
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/87b76a6084fa1f194041f2bf931451a248c8a662/LICENSE-CONTENT"
license_attribution: "Original AAS prose in the revised guide, PR #2843. Earlier material, software and supporting files are outside this declaration."
---

# Context7 自动调研

## 适用时机

在 Context7 中解析库，并获取项目所用版本的文档。

## 工作流程

1. 阅读项目清单和锁定文件，确定准确的依赖及版本。使用受影响的 API 名称拟定一个范围明确的问题。
2. 在已配置的 Context7 连接器中解析库名称，并确认候选结果与包及其维护者相符。针对正在使用的 API、版本和运行时查询所选库。
3. 将返回的示例与已安装的类型或公开 API 进行比较。引用来源，并通过相关的本地检查验证建议的变更。如果没有特定版本的文档，请说明这一缺口并查阅官方版本化文档。

## 示例

对于旧版依赖中缺失的 API，解析库并查询锁定文件中的版本。根据已安装的类型确认查询结果。

## 限制

特定提供方的操作需要相应的已配置工具和授权。报告任何不可用的数据源或操作。

上游项目：https://github.com/BenedictKing/context7-auto-research
