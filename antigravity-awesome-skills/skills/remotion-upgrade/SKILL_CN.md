---
name: remotion-upgrade
description: "规划各工作区的 Remotion 升级以统一版本，明确回滚方案与渲染检查项目。"
category: development
risk: safe
source: self
source_type: self
date_added: "2026-12-14"
tags: [remotion-upgrade, video]
license: CC-BY-4.0
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/3a1467f63272cfe943f8945a4e71821192cb9674/LICENSE-CONTENT"
license_attribution: "Original AAS prose contributed in PR #3204. Code and third-party material have separate terms."
---

# 规划 Remotion 升级

## 适用场景

规划各工作区的 Remotion 升级以统一版本，明确回滚方案与渲染检查项目。

## 前提条件

阅读工作区清单、当前生效的锁文件和包管理器声明。分别清点 remotion 和 @remotion 软件包、第三方对等依赖及已安装的智能体技能。

## 工作原理

1. 将实际解析的版本与目标版本及其发行说明对照。找出工作区覆盖配置、React 对等依赖和 Mediabunny 版本范围之间的冲突。独立依赖继续使用各自的版本规则。
2. 将清单和锁文件的修改合为一次可回滚的变更。指定一个基准合成，记录已知的 props、采样帧、音频长度和渲染设置。写明如何恢复到之前记录的依赖关系图。

## 示例

> 在一个单体仓库中，CLI 比渲染器高一个补丁版本。

### 验证

预期用表格展示两个组件各自的实际版本及所属工作区。接受目标版本前重新核对依赖解析结果，并对比基准帧。

## 限制

即使清单里的版本范围相同，也可能解析出多个版本。缺少锁文件时应说明不确定性。规划阶段请勿安装软件包或改写锁文件。

## 安全与副作用

以只读方式使用提供的示例或获准访问的本地项目。给出修改方案和相应的检查方法。私有输入应留在本地，注明哪些检查未能执行。

## 来源和相关技能

[固定版本的项目参考资料](https://github.com/remotion-dev/skills/tree/5aa7ec5dea3e3f8dcb97345393b05a4f43648e1a/skills/remotion-upgrade)
