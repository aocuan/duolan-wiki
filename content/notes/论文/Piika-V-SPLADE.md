---
title: Piika + V-SPLADE：学习型稀疏倒排索引做视觉文档的 agentic 检索
type: 论文笔记
tags:
  - 论文
  - RAG
  - 多模态检索
date: 2027-01-01
updated: 2027-01-01
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.48794
publish: true
---

# Piika + V-SPLADE：学习型稀疏倒排索引做视觉文档的 agentic 检索

*Rethinking Visual Document Retrieval with Agentic Search using Learned Sparse Representations*（[arXiv:2612.48794](https://arxiv.org/abs/2612.48794)，2026-12-30 提交，Tz-Huan Hsu、Jimmy Lin，滑铁卢大学）。

## 论文在做什么

视觉文档检索目前以稠密检索为主：把文字查询和页面图像映射到同一个向量空间。学习型稀疏检索更省存储、检索更快，但单次检索效果差得多。文本检索里已有发现：agent 越强，词法检索和稠密检索的差距越小。作者据此把基于 BM25 的文本搜索 agent **Piika** 扩展到页面图像：

- 用 0.25B 的学习型稀疏模型 V-SPLADE-Efficient 把页面建成普通倒排索引；
- 视觉语言模型驱动的 agent 多轮检索，并用 `zoom` 工具裁剪页面局部细看。

## 主张与边界

在 MMEB-V2 的 16 个视觉文档检索集上，与 2 种 V-SPLADE 和 5 个基于视觉语言模型的稠密检索器（单次检索）对比（论文自报）：

- ViDoRe v1：单次 V-SPLADE-Efficient 的 nDCG@5 为 67.0，落后最强稠密基线 22.6 分；Piika 配 GPT-6.1-Terra 提到 87.1，差距缩到 2.5 分。
- 更难的 ViDoRe v2 和分布外查询集上，超过单次稠密基线。
- 提升最大的是含非英语查询的集合（稀疏与稠密差距也最大）：较单次 V-SPLADE-Efficient，GPT-6.1-Terra 平均提升 50.4 分，开放权重的 Qwen3.8-27B 提升 36.1 分。

边界：效果依赖强 agent 的多轮检索，延迟和调用成本高于单次检索，适合高价值的文档问答而不是毫秒级搜索。

## 可借鉴的点

「强 agent 多轮搜索 + 轻量倒排索引」这条路线正在从纯文本延伸到 PDF 页面图像，多模态检索不一定要上存储和算力都重的稠密或多向量索引。和 [[Agentic搜索]]、[[ADORE]]（纯 BM25 闭环查询扩展）一起看；综述见 [[RAG与检索手段]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
