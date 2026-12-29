---
name: distributed-tracing
description: "使用 Jaeger 和 Tempo 实现分布式追踪，观察跨微服务的请求流。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/rmyndharis/antigravity-skills/blob/a5dc5cf1a5f148e40374cef5d47e7c3b5575fdcf/LICENSE"
license_attribution: "Adapted for AAS from rmyndharis/antigravity-skills (skills/distributed-tracing/SKILL.md). The bundled MIT notice includes the updated upstream credits."
---

# 分布式追踪

## 适用场景

追踪请求经过多个服务的路径、诊断延迟与错误传播，或为新的集成增加可观测边界。

## 输入与前提

记录已安装的 SDK 和后端版本、获准使用的收集器端点、服务调用关系图，以及一个暂存环境请求。在选择导出器 API 或部署配置前，先检查已安装版本对应的主要文档。此资源包不会安装追踪后端。

## 流程

1. 阅读 `resources/implementation-playbook.md` 并选定一条用户旅程。
2. 在加载已插桩框架前配置匹配的 OpenTelemetry SDK 和 OTLP 导出器。使用 `references/instrumentation.md` 检查上下文传播、关闭流程和隐私事项。
3. 按 `references/jaeger-setup.md` 配置 Jaeger，或使用现有 Tempo/收集器部署支持的配置。任何部署前都要检查监听器、身份验证、传输保护、存储和保留策略。
4. 通过 HTTP 和异步消息传播上下文。使用稳定的操作名称和允许列表中的属性。不要记录凭据、原始请求正文或敏感查询值。
5. 发送成功及失败的暂存环境请求，并在后端验证关联 Span。记录服务身份、父子关系、时长单位和导出器错误。
6. 测量队列丢失和性能开销。根据观测结果选择采样策略；固定百分比无法保证覆盖率或性能。

## 示例

Checkout 调用 inventory 和 payment。验证根请求与两个下游操作共享一个 Trace、模拟的支付超时已被记录，并且没有卡数据。再在导出器无法连接时重复检查：请求处理必须保持应用定义的行为。

## 验证

- 每个已测试边界都有实际 Trace 证据，包括队列消费者。
- 仅包含允许的字段，属性基数有界。
- 已观察关闭时刷新和导出器故障行为。
- 独立检查访问权限、存储和保留策略，不能仅凭 UI 可用性判断。

## 限制

头部采样可能在尾部采样看到错误之前就丢弃相关数据。内存演示不能证明持久存储可靠。上下文传播和跨服务时钟需要实际集成测试；本指南不是可运行的多服务应用。

## 来源

- [OpenTelemetry 导出器文档](https://opentelemetry.io/docs/languages/python/exporters/)：请使用与已安装 SDK 版本匹配的文档。
