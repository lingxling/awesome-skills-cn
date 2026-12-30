---
name: firebase
description: "Firebase 能在几分钟内提供包含身份验证、数据库、存储、函数和托管的完整后端。配置看似简单，实际却有不少复杂之处。安全规则是最后一道防线，却经常配置错误。"
risk: critical
source: vibeship-spawner-skills (Apache 2.0)
date_added: 2026-02-27
license: Apache-2.0
license_source: "https://github.com/vibeforge1111/vibeship-spawner-skills/blob/70b2e1062fc6a38fce854226c27097a87732cb5f/README.md"
license_attribution: "Adapted from vibeforge1111/vibeship-spawner-skills for AAS. See LICENSE for the upstream terms."
---

# Firebase

Firebase 能在几分钟内提供包含身份验证、数据库、存储、函数和托管的完整后端。配置看似简单，实际却有不少复杂之处。安全规则是最后一道防线，却经常配置错误。Firestore 的查询能力也有限制，等到设计好数据模型后才发现这些限制，往往为时已晚。

本技能涵盖 Firebase Authentication、Firestore、Realtime Database、Cloud Functions、Cloud Storage 和 Firebase Hosting。Firebase 针对读取密集的反规范化数据做了优化。请根据一致性和查询需求，在关系型存储与反规范化存储之间做出选择。Firestore 只适用于部分工作负载。

2025 年的经验是要留心 Firestore 的费用。单次读取看似便宜，但频繁读取会迅速推高成本。设计不当的监听器可能比专用数据库还贵。设计数据模型时应以查询模式为依据，避免只考虑数据之间的关系。

## 详细指南

使用本技能前，请阅读[详细指南](references/detailed-guide.md)。其中保留了完整的操作流程和参考资料，必须遵守安全要求、先决条件和验证要求。处理专项任务时可按需阅读相关章节，执行完整流程时请通读指南。

## 适用场景
- 用户直接提及或需求涉及 Firebase
- 用户直接提及或需求涉及 Firestore
- 用户直接提及或需求涉及 Firebase 身份验证（firebase auth）
- 用户直接提及或需求涉及 Cloud Functions
- 用户直接提及或需求涉及 Firebase Storage
- 用户直接提及或需求涉及 Realtime Database
- 用户直接提及或需求涉及 Firebase Hosting
- 用户直接提及或需求涉及 Firebase 模拟器（firebase emulator）
- 用户直接提及或需求涉及 安全规则（security rules）
- 用户直接提及或需求涉及 Firebase Admin

## 示例

**用户请求**

> 请使用 @firebase 在几分钟内搭建包含身份验证、数据库、存储、函数和托管的完整后端。

## 限制
- 仅在任务明确符合上述范围时使用此技能。
- 输出不能替代针对具体环境的验证、测试或专家审查。
- 如果缺少必要的输入、权限、安全边界或成功标准，请暂停并要求澄清。
