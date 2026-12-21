---
title: J2List
type: 论文笔记
tags:
  - 论文
  - RAG
  - 决策模型
  - 重排
date: 2026-12-21
updated: 2026-12-21
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.29110
  - https://x.com/i/status/2133823378180218998
publish: true
---

# J2List

论文 *J2List: Two-Level Listwise Scoring with JEV for Long-Document Reranking*（[arXiv:2612.29110](https://arxiv.org/abs/2612.29110)，2026-12-17）提出一种免训练（training-free）的两层 listwise 长文档重排框架，直接复用 JEV 决策模型完成文档内证据筛选与文档间排序。

## 论文在做什么

长文档重排既要找准文档内关键证据，又要跨文档比较，逐块独立打分推理开销过高。J2List 分两层处理：

- **内层（文档内）**：联合给同一文档的所有分块打分，按期望相关性（ER）挑出原文证据块。
- **外层（文档间）**：用同一个决策模型直接 listwise 对比各文档选出的证据，不把内层分数带入外层。

## 主张与边界

论文自报结果：

- 在 TREC DL19 与 DL23 文档排序基准上，nDCG@10 分别达到 0.759 与 0.481，显著优于首块截断和基于 Qwen3 的选块方案。
- 相比逐块独立打分，内层 listwise 在 DL19 上将请求数减少 97.4%、输入 token 减少 57.3%，且排序效果持平甚至更高。
- 消融实验显示，外层 listwise 比较是主要增益来源，且期望相关性（ER）优于最可能等级（MLG）打分。

## 有没有代码

论文摘要未注明公开代码仓库。

## 可借鉴的点

继 [[BlitzRank-PP]] 之后，[[决策模型检索|决策模型]] 免微调做重排的用法已延伸到长文档两层排序：用校准概率选证据、再跨文档直接比对，兼顾精度与推理成本，值得持续跟踪其与传统 cross-encoder 重排器的独立复测对比。

相关条目见 [[决策模型检索]]、[[BlitzRank-PP]]、[[Decision-Models-as-Rerankers]]、[[indexes/论文]]、[[indexes/RAG检索]]。
