---
title: NVIDIA PhysicsNeMo
type: 项目卡
tags:
  - 开源项目
  - Physics-AI
  - 仿真
date: 2026-12-19
updated: 2026-12-19
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/NVIDIA/physicsnemo
  - https://developer.nvidia.com/physicsnemo
publish: true
repo: https://github.com/NVIDIA/physicsnemo
license: Apache-2.0
stars: 3860
verdict: NVIDIA 基于 PyTorch 的开源物理 AI 框架，面向物理场求解、偏微分方程建模与工程仿真代理模型加速
---

# NVIDIA PhysicsNeMo

[NVIDIA PhysicsNeMo](https://github.com/NVIDIA/physicsnemo) 是 NVIDIA 基于 PyTorch 开源的 Physics-AI（物理人工智能）框架（Apache-2.0 许可，星标 3,860，截至 2026-12-19），用于研究、实现、训练和部署结合物理定律约束与数据驱动深度学习的物理模型。

## 开源范围与定位

- **全栈开源框架**：框架代码、训练管线与示例在 GitHub 以 Apache-2.0 开源，提供 PyPI 包（`nvidia-physicsnemo`）和官方文档。
- **核心场景**：聚焦物理场求解、偏微分方程（PDE）建模与大规模 GPU 分布式训练，主要服务于科学计算加速与工程仿真代理模型（如流体力学、结构力学等 CAE 场景）。

## 和相邻项目的差别

- 与通用深度学习框架相比，PhysicsNeMo 内置物理约束与仿真建模原语，针对物理场和工程仿真代理模型做专门优化。
- 与 [[dsh-openfoam-workbench]] 等「让 agent 调用传统求解器」的路线不同，PhysicsNeMo 落在「用深度学习训练物理代理模型替代或加速传统数值求解」这一层，二者在智能仿真工作流中互补。

入口：[[indexes/开源项目]]。
