---
name: helm-chart-scaffolding
description: "介绍如何创建、组织和管理 Helm Chart，用于打包和部署 Kubernetes 应用。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/helm-chart-scaffolding/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 搭建 Helm Chart 骨架

介绍如何创建、组织和管理 Helm Chart，用于打包和部署 Kubernetes 应用。

## 适用场景

需要完成以下工作时使用本技能。
- 从零创建 Helm Chart
- 打包 Kubernetes 应用以供分发
- 使用 Helm 管理多环境部署
- 通过模板复用 Kubernetes 清单
- 搭建 Helm Chart 仓库
- 遵循 Helm 最佳实践和约定

## 不适用场景

- 任务与 Helm Chart 骨架搭建无关
- 需要使用超出本技能范围的专业知识或工具

## 适用范围与部署限制

固定 Helm、Kubernetes、镜像和依赖项的版本。下文列出的 Bitnami 历史版本仅作示例，未作为受支持或经过安全审查的版本推荐。随附的 values、Chart 文件和代码片段不足以构成完整的 Chart。须补齐辅助模板、资源清单、数据模式和所需的 Secret，并确保渲染结果一致。下载前检查依赖项和 Chart.lock。仅在本地运行 lint 和 template 无法证明资源能通过 API 准入检查或运行正常。服务端验证需要已获授权的集群和上下文，并须明确命名空间及目标版本。试运行和调试输出可能泄露 Secret。应用、安装、升级、执行测试钩子或发布到仓库之前，必须获得针对相应目标的明确授权，制定备份和回滚方案，评估费用和影响。切勿将凭据文件打包进 Chart。

## 操作步骤

- 明确目标、约束条件和必要的输入。
- 应用相关的最佳实践并验证结果。
- 给出可执行的步骤和验证方法。
- 需要详细示例时，打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md` 提供详细的模式说明和示例。

## 验证渲染结果

标记为 `gotemplate` 的代码块使用 Helm 的 Go 模板语法。把各片段放入对应的 Chart 上下文中，并提供相应的 values 和命名辅助模板。使用有代表性的测试值，对已审查的 Chart 在本地运行 lint 和模板渲染。将渲染后的资源解析为 YAML，检查名称、选择器和引用。此项检查应避免使用真实机密或访问集群。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
