---
name: fastapi-templates
description: "使用异步编程模式、依赖注入和全面的错误处理机制创建可用于生产环境的 FastAPI 项目。适用于新建 FastAPI 应用或搭建后端 API 项目。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/fastapi-templates/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# FastAPI 项目模板

提供可作为起点的 FastAPI 项目结构，涵盖异步模式、依赖注入、中间件和构建高性能 API 的最佳实践。

## 适用场景

- 从零开始创建 FastAPI 项目
- 使用 Python 实现异步 REST API
- 构建高性能 Web 服务和微服务
- 使用 PostgreSQL 或 MongoDB 创建异步应用
- 搭建结构清晰且具备测试的 API 项目

## 不适用场景

- 任务与 FastAPI 项目模板无关
- 需要使用超出本技能范围的专业知识或工具

## 操作步骤

- 明确目标、约束条件和必要的输入。
- 应用相关的最佳实践并验证结果。
- 给出可执行的步骤和验证方法。
- 需要详细示例时，打开 `resources/implementation-playbook.md`。

## 示例

```text
参照操作手册创建一个以 PostgreSQL 为后端的用户 API。首先定义请求、输出和内部数据模式以及对象级授权规则，再测试注册、拒绝非活动令牌和禁止跨用户读取等行为。先报告缺失的项目文件，再判断服务能否运行。
```

## 资源

- `resources/implementation-playbook.md` 提供详细的模式说明和示例。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
