---
name: debugging-strategies
description: "运用经过验证的策略、强大工具和系统方法，将调试从令人沮丧的猜测转变为有条理的问题求解。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/debugging-strategies/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 调试策略

运用经过验证的策略、强大工具和系统方法，将调试从令人沮丧的猜测转变为有条理的问题求解。

## 适用时机

- 追查难以定位的错误
- 调查性能问题
- 调试生产事故
- 分析崩溃转储或堆栈跟踪
- 调试分布式系统

## 不适用时机

- 没有可复现的问题或可观察到的症状
- 任务纯粹是功能开发
- 无法访问日志、跟踪信息或运行时信号

## 指令

- 复现问题，并记录日志、跟踪信息和环境详情。
- 提出假设并设计受控实验。
- 使用二分查找和有针对性的插桩缩小范围。
- 记录发现并验证修复。
- 需要详细操作手册时，打开 `resources/implementation-playbook.md`。

## 资源

- `resources/implementation-playbook.md`，包含详细的调试模式和检查清单。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 不要将输出视为针对特定环境进行验证、测试或专家审查的替代品。
- 如果缺少必需输入、权限、安全边界或成功标准，请停止并请求澄清。
