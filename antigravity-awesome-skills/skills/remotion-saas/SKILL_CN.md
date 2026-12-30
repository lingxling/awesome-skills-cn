---
name: remotion-saas
description: "为 Remotion 应用设计按租户隔离的渲染任务，支持重试并限制成本。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-saas, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# Remotion 渲染任务

## 适用场景

为 Remotion 应用设计按租户隔离的渲染任务，支持重试并限制成本。

## 前提条件

指定带版本的合成 ID、经过验证的 props 数据模式、资源归属以及时长、尺寸和并发上限。凭据留在服务端。

## 工作原理

1. 根据租户、请求 ID 和请求内容摘要生成任务键。入队前以原子操作预留该键。若 props 已变更，拒绝复用原键。服务商回复不明确时，先核对实际状态再重试。
2. 为排队中、渲染中、已完成、失败和已取消等状态建模。只允许合法的状态转换，签发有时限的输出访问凭证前再次核实任务所属租户。

## 示例

> 用户双击“导出”，第一次请求随后超时。

### 验证

预期只预留一个任务，且只向服务商提交一次。其他租户查询该任务时不能获得输出位置。迟到的进度更新不能重新打开已完成的任务。

## 限制

消息队列可能重复投递。仅凭本地幂等记录无法证明服务商已接受请求。设计阶段请勿提交会产生费用的渲染任务。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-saas)
