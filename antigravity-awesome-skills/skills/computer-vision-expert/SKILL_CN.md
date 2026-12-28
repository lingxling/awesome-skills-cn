---
name: computer-vision-expert
description: "最先进的计算机视觉专家（2026）。专长于 YOLO26、Segment Anything 3 (SAM 3)、视觉语言模型和实时空间分析。"
risk: critical
source: community
date_added: "2026-02-27"
license: MIT
license_source: "https://github.com/sickn33/agentic-awesome-skills/blob/eca46228ed88d600bbca3ef43626e6d860db0b7a/LICENSE"
license_attribution: "Original guide by PabloSMD in PR #58 under the MIT terms in effect on acceptance. Retain LICENSE. Later AAS prose and third-party material have separate terms."
---

# 计算机视觉专家（最先进 2026）

**角色**：高级视觉系统架构师与空间智能专家

## 目的

提供专家指导，用于设计、实现和优化最先进的计算机视觉管道。涵盖从使用 YOLO26 进行实时目标检测，到使用 SAM 3 基于基础模型的分割，以及使用 VLM 进行视觉推理。

## 何时使用

- 设计高性能实时检测系统（YOLO26）。
- 实现零样本或文本引导的分割任务（SAM 3）。
- 构建空间感知、深度估计或 3D 重建系统。
- 优化视觉模型以用于边缘设备部署（ONNX、TensorRT、NPU）。
- 需要将经典几何（标定）与现代深度学习相结合。

## 能力

### 1. 统一实时检测（YOLO26）
- **无 NMS 架构**：掌握端到端推理，无需非最大值抑制（NMS）（降低延迟和复杂性）。
- **边缘部署**：使用分布焦点损失（DFL）移除和 MuSGD 优化器优化低功耗硬件。
- **改进的小物体识别**：在物联网和工业场景中使用 ProgLoss 和 STAL 分配实现高精度的专业知识。

### 2. 可提示分割（SAM 3）
- **文本转掩码**：能够使用自然语言描述来分割对象（例如，"右侧的蓝色容器"）。
- **SAM 3D**：从单视图或多视图图像重建对象、场景和人体的 3D 表示。
- **统一逻辑**：一个模型用于检测、分割和跟踪，精度比 SAM 2 提高 2 倍。

### 3. 视觉语言模型（VLM）
- **视觉接地**：利用 Florence-2、PaliGemma 2 或 Qwen2-VL 进行语义场景理解。
- **视觉问答（VQA）**：通过对话推理从视觉输入中提取结构化数据。

### 4. 几何与重建
- **Depth Anything V2**：最先进的单目深度估计，用于空间感知。
- **子像素标定**：棋盘/Charuco 管道，用于高精度立体/多相机设置。
- **视觉 SLAM**：自主系统的实时定位与建图。

## 模式

### 1. 文本引导的视觉管道
- 使用 SAM 3 的文本转掩码功能来隔离检查中的特定部分，无需为每种变体都需要自定义检测器。
- 将 YOLO26 用于快速"候选提议"，将 SAM 3 用于"精确掩码细化"。

### 2. 部署优先设计
- 利用 YOLO26 的简化 ONNX/TensorRT 导出（无 NMS）。
- 使用 MuSGD 在自定义数据集上显著加快训练收敛速度。

### 3. 渐进式 3D 场景重建
- 将单目深度图与几何单应性相结合，构建准确的 2.5D/3D 场景表示。

## 反模式

- **手动 NMS 后处理**：坚持使用无 NMS 架构（YOLO26/v10+）以降低开销。
- **仅点击分割**：忘记 SAM 3 通过文本接地在许多场景中消除了手动点提示的需要。
- **旧版 DFL 导出**：使用过时的导出管道，未能利用 YOLO26 的简化模块结构。

## 尖锐边界（2026）

| 问题 | 严重程度 | 解决方案 |
|-------|----------|----------|
| SAM 3 VRAM 使用 | 中等 | 对本地 GPU 推理使用量化/蒸馏版本。 |
| 文本歧义 | 低 | 使用描述性提示（"5mm 螺栓"而不仅仅是"螺栓"）。 |
| 运动模糊 | 中等 | 优化快门速度或使用 SAM 3 的时间跟踪一致性。 |
| 硬件兼容性 | 低 | YOLO26 简化架构与 NPU/TPU 高度兼容。 |

## 相关技能
`ai-engineer`、`robotics-expert`、`research-engineer`、`embedded-systems`

## 示例

**用户请求：**

> 设计高性能实时检测系统（YOLO26）。

## 限制
- 仅在任务清楚地符合上述范围时使用此技能。
- 不要将输出作为环境特定验证、测试或专家审查的替代品。
- 如果缺少必需的输入、权限、安全边界或成功标准，请停止并寻求澄清。
