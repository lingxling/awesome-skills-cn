---
name: cqrs-implementation
description: "为可扩展架构实现命令查询职责分离（CQRS）。适用于拆分读写模型、优化查询性能或构建事件溯源系统。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/cqrs-implementation/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# CQRS 实现

关于实现 CQRS（命令查询职责分离）模式的综合指南。

## 适用场景

- 分离读写关注点
- 独立扩展读取与写入
- 构建事件溯源系统
- 优化复杂查询场景
- 需要不同的读写数据模型
- 需要高性能报表

## 不适用场景

- 领域简单，CRUD 已足够
- 无法运维独立的读写模型
- 所有场景都要求即时强一致性

## 指引

- 识别读写工作负载及一致性需求。
- 明确划分命令模型与查询模型。
- 实现读模型投影及同步机制。
- 验证性能、恢复能力和故障模式。
- 如需详细模式，请打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md`：详细 CQRS 模式与模板。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要输入、权限、安全边界或成功标准，请暂停并要求澄清。
