---
title: Nemotron 3.5 Embed 与 Rerank
type: 项目卡
tags:
  - 开源项目
  - embedding
  - 重排
  - 检索
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.02850
  - https://huggingface.co/collections/nvidia/nemotron-35-retriever-6ad7600edafb5238011cd717
publish: true
license: 开放权重，许可允许商用（具体条款以各模型卡为准）
verdict: 开放权重的多语言文本加文档图像检索与重排套件；「升级到图像时文本向量不变、不用重建文本索引」对有存量索引的团队最实用；榜单成绩为厂商自报
---

# Nemotron 3.5 Embed 与 Rerank

NVIDIA 在 2026-12-01 随论文（arXiv 2612.02850）发布的一套开放权重检索模型，包括 Nemotron 3 Embed 和 Nemotron 3.5 Embed、Rerank，分 1B 和 8B 两档，覆盖多语言文本检索、文档页图检索和重排。Hugging Face 上有 [Nemotron 3.5 Retriever 集合](https://huggingface.co/collections/nvidia/nemotron-35-retriever-6ad7600edafb5238011cd717)，含 BF16 与 NVFP4 版本；论文称权重许可允许商用，并附领域适配配方。

## 设计要点

- Nemotron 3.5 Embed 把模型扩展到文档图像的同时保持文本向量不变，已有的文本索引可以复用。
- 小模型靠面向检索的剪枝和知识蒸馏得到。
- Rerank 是逐点相关性打分，支持文本、图像和图文混合输入。

## 结果（厂商自报）

论文称截至 2026-11-30，在 RTEB、ViDoRe v3（单向量模型中）和 ViDoRe v3.1 重排评测上达到 SOTA；实验还显示加入重排后检索准确率提高，同时 agent 推理用的 token 减少。

## 判断

开放权重的多模态 embedding 赛道正在变挤，同一周还有 [[OpenEmbed]]。判断选型时，存量索引能否保留比榜单上多零点几分更实际。重排阶段也可参考 [[Instinct-Reranker]] 与 [[Decision-Models-as-Rerankers]] 的路线。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
