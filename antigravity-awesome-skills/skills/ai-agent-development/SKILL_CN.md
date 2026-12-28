---
name: ai-agent-development
description: "用于构建自主代理、多代理系统和代理编排的 AI 代理开发工作流，包括 CrewAI、LangGraph 和自定义代理。"
category: granular-workflow-bundle
risk: safe
source: personal
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/6dd1307be6462397eff16f34aeff282eac93cbc3/LICENSE"
license_attribution: "Original guide by munir-abbasi, included in PR #121. Retain the MIT notice in LICENSE. Later AAS additions and referenced material have separate terms."
---

# AI 代理开发工作流

## 概述

用于构建 AI 代理的专门工作流，包括单一自主代理、多代理系统、代理编排、工具集成和人工在环模式。

## 何时使用此工作流

在以下情况下使用此工作流：
- 构建自主 AI 代理
- 创建多代理系统
- 实现代理编排
- 向代理添加工具集成
- 设置代理记忆

## 工作流阶段

### 第 1 阶段：代理设计

#### 要调用的技能
- `ai-agents-architect` - 代理架构
- `autonomous-agents` - 自主代理模式

#### 操作
1. 定义代理目的
2. 设计代理功能
3. 规划工具集成
4. 设计记忆系统
5. 定义成功指标

#### 复制粘贴提示
```
使用 @ai-agents-architect 设计 AI 代理架构
```

### 第 2 阶段：单代理实现

#### 要调用的技能
- `autonomous-agent-patterns` - 代理模式
- `autonomous-agents` - 自主代理

#### 操作
1. 选择代理框架
2. 实现代理逻辑
3. 添加工具集成
4. 配置记忆
5. 测试代理行为

#### 复制粘贴提示
```
使用 @autonomous-agent-patterns 实现单代理
```

### 第 3 阶段：多代理系统

#### 要调用的技能
- `crewai` - CrewAI 框架
- `multi-agent-patterns` - 多代理模式

#### 操作
1. 定义代理角色
2. 设置代理通信
3. 配置编排
4. 实现任务委派
5. 测试协调

#### 复制粘贴提示
```
使用 @crewai 用角色构建多代理系统
```

### 第 4 阶段：代理编排

#### 要调用的技能
- `langgraph` - LangGraph 编排
- `workflow-orchestration-patterns` - 编排

#### 操作
1. 设计工作流图
2. 实现状态管理
3. 添加条件分支
4. 配置持久化
5. 测试工作流

#### 复制粘贴提示
```
使用 @langgraph 创建有状态的代理工作流
```

### 第 5 阶段：工具集成

#### 要调用的技能
- `agent-tool-builder` - 工具构建
- `tool-design` - 工具设计

#### 操作
1. 识别工具需求
2. 设计工具界面
3. 实现工具
4. 添加错误处理
5. 测试工具使用

#### 复制粘贴提示
```
使用 @agent-tool-builder 创建代理工具
```

### 第 6 阶段：记忆系统

#### 要调用的技能
- `agent-memory-systems` - 记忆架构
- `conversation-memory` - 对话记忆

#### 操作
1. 设计记忆结构
2. 实现短期记忆
3. 设置长期记忆
4. 添加实体记忆
5. 测试记忆检索

#### 复制粘贴提示
```
使用 @agent-memory-systems 实现代理记忆
```

### 第 7 阶段：评估

#### 要调用的技能
- `agent-evaluation` - 代理评估
- `evaluation` - AI 评估

#### 操作
1. 定义评估标准
2. 创建测试场景
3. 测量代理性能
4. 测试边界情况
5. 迭代改进

#### 复制粘贴提示
```
使用 @agent-evaluation 评估代理性能
```

## 代理架构

```
用户输入 -> 规划器 -> 代理 -> 工具 -> 记忆 -> 响应
          |        |       |      |
       分解     LLM 核心  操作  短期/长期
```

## 质量门控

- [ ] 代理逻辑工作正常
- [ ] 工具集成完成
- [ ] 记忆功能正常
- [ ] 编排已测试
- [ ] 评估通过

## 相关工作流束

- `ai-ml` - AI/ML 开发
- `rag-implementation` - RAG 系统
- `workflow-automation` - 工作流模式

## 限制
- 仅当任务明确匹配上述范围时才使用此技能。
- 不要将输出视为环境特定验证、测试或专家审查的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并要求澄清。
