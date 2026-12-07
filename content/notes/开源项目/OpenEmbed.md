---
title: OpenEmbed
type: 项目卡
tags:
  - 开源项目
  - embedding
  - 检索
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.02432
  - https://github.com/UCSC-VLAA/OpenEmbed
publish: true
repo: https://github.com/UCSC-VLAA/OpenEmbed
license: Apache-2.0
stars: 54
verdict: 后训练数据、代码、权重全部公开的多模态 embedding 模型族，适合作自训练或领域适配视觉文档检索的起点；性能为作者自报
---

# OpenEmbed

[OpenEmbed](https://github.com/UCSC-VLAA/OpenEmbed) 是 UCSC-VLAA 在 2026-12-01 随论文（arXiv 2612.02432）发布的多模态 embedding 模型族，规模 0.8B 到 9B，基于 Qwen3.5 底座，处理文本、图像和视觉文档检索。仓库许可证 Apache-2.0，星标 54（截至 2026-12-06，太平洋时间）。

## 做法与结果（作者自报）

- 用 122 个数据集、约 5100 万条 query-target 对，两阶段训练：对比学习加解耦蒸馏。
- 9B 在 MMEB-V2 的 36 个图像任务上得 81.1（其中 grounding 97.6），24 个视觉文档任务得 82.4。
- 2B 比此前最强的全开放 2B 模型 VLM2Vec-V2 在图像上高 14 分、视觉文档高 11 分。
- 9B 在 DOCCI 和 ViDoRe V3 上超过 Google、Amazon、Voyage 几家 API 的公开成绩。
- 消融结论：更广的任务覆盖、轻量的视觉适配、显式页面负例和解耦蒸馏是提升来源。

## 判断

论文指出，业界领先的多模态 embedding 要么只有专有 API，要么只开权重、不公开后训练数据和配方；OpenEmbed 的价值在于可以完整复现。数字还没有第三方同台复测。

## 和相邻项目的差别

- 对照 [[Nemotron-3.5-Retriever]]：后者是厂商发布的开放权重模型加重排，数据不全开；OpenEmbed 强调数据全开。
- 小尺寸、偏媒体库的选项见 [[Clipstral]]。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
