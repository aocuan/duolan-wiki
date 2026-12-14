---
title: LIRK-Bench：MaxSim 不是同一个函数
type: 论文笔记
tags:
  - 论文
  - RAG
  - 多向量检索
date: 2026-12-13
updated: 2026-12-13
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.13986
  - https://github.com/mrsladoje/sweet-search
publish: true
---

# LIRK-Bench：MaxSim 不是同一个函数

[MaxSim Is Not One Function: LIRK-Bench, a Benchmark of CPU Late-Interaction Kernels for ColBERT-Style Reranking](https://arxiv.org/abs/2612.13986)（arXiv，2026-12-08 提交）。

## 论文在做什么

ColBERT 式 late interaction（MaxSim）重排有很多库，它们在归一化、截断（clamping）和 padding 上做法不一样。只比延迟、不查对错，等于在比不同的函数。LIRK-Bench 先把每个实现和它自己声明的打分规则的 float64 参考值做正确性对照，再比速度。打分请求来自开源代码搜索引擎 [sweet-search](https://github.com/mrsladoje/sweet-search) 和两个 BEIR 数据集，对比作者的 int4 kernel 与 NumPy、PyTorch、maxsim-cpu、NextPlaid、NumKong，覆盖五种 CPU。

## 发现

- 查出两个新缺陷（包括 NumKong 在带 AMX 的 Intel CPU 上输出无效分数），并确认了一个已知缺陷。
- 在 ColBERTv2 上几乎无害的选择，在候选分数挤得很近的 answerai-colbert-small 上代价很大：int4 规则最多损失 21% 的 nDCG@10。
- 速度方面，作者的 int4 kernel 在多数 CPU 上快于最快的 float32 精确实现（作者自报，代码和原始结果已公开）。

## 可借鉴的点

多向量检索正在进生产，这篇提醒的是「先验对，再比快」。换 embedding 模型或换 kernel 时要重新做正确性对照，不能沿用在旧模型上得到的结论。同类工程坑见 [[MUVERA均值中心化]]，总览见 [[RAG与检索手段]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
