---
name: saga-orchestration
description: "管理分布式事务和长时运行的业务流程的模式。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/saga-orchestration/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# Saga 编排

管理分布式事务和长时运行业务流程的模式。

## 详细指南

执行此技能前，请阅读[详细指南](references/detailed-guide.md)。该指南保留完整流程和参考资料，其中的安全、前提条件和验证要求均为必需。针对专项任务，请加载相关章节；端到端任务则需完整阅读指南。

## 不适用场景

- 任务与 Saga 编排无关
- 需要处理本技能范围之外的领域或工具

## 适用场景

- 协调多服务事务
- 实现补偿事务
- 管理长时运行的业务工作流
- 处理分布式系统故障
- 构建订单履约流程
- 实现审批工作流

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要输入、权限、安全边界或成功标准，请暂停并要求澄清。

## 示例

库存预留成功后，支付超时属于结果未知。再次扣款或释放库存前，应使用原幂等键向服务商查询；持久化记录处理结果，并确保补偿操作可重试。
