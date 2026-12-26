---
title: "Rogue (roguelm)"
type: 项目卡
tags:
  - 开源项目
  - 模型编辑
  - 机制可解释性
  - 开放权重
date: 2026-12-26
updated: 2026-12-26
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/italianconcerto/roguelm
  - https://news.ycombinator.com/item?id=51051890
publish: true
repo: https://github.com/italianconcerto/roguelm
license: Apache-2.0
stars: "84（截至 2026-12-26）"
verdict: 机制可解释性与无微调权重编辑领域值得关注的新思路，正交旋转比方向消融更利于保住通用能力
---

# Rogue (roguelm)

[italianconcerto/roguelm](https://github.com/italianconcerto/roguelm)（PyPI 包 `roguelm`，Python，Apache-2.0 许可，星标 84，截至 2026-12-26）是一种针对开放权重语言模型的无微调权重编辑工具，不依赖传统的「拒绝方向向量（refusal vector）」，而是通过旋转 MLP 神经元来移除模型的过度拒绝行为。

## 核心方法与开源范围

- **90° Givens 正交旋转替代方向消融**：先定位模型触发拒绝时负责写入的 MLP 神经元，再对 `down_proj` 矩阵中对应的两列（拒绝神经元与一个静默配对神经元）施加 90° Givens 旋转。
- **奇异值不变性**：整个过程无需梯度与微调；由于 Givens 旋转属于正交变换，被编辑权重矩阵的全部奇异值保持严格不变，有助于规避方向投影消融常带来的通用能力退化或异常作答问题。
- **工程输出与开源范围**：基于 vLLM 与 Transformers 分阶段执行，输出标准 Hugging Face Checkpoint（仅重写被修改分片，其余文件硬链接复用）；项目以 Apache-2.0 完整开源，并放出 Qwen4-35B-A3B 与 Gemma-4-26B-A4B 的实测对比权重与实验报告。

## 和相邻项目的差别

- 对照传统 abliteration（如基于残差流方向投影消融的方案）：方向投影直接抹除残差流上的某条线性方向，容易连带损伤与该方向相关的正常推理表征；Rogue 把干预收敛到具体 MLP 神经元对的正交旋转，更贴近机制可解释性（mechanistic interpretability）里的局部外科手术思路。

入口：[[indexes/开源项目]]。
