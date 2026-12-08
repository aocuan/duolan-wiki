---
title: Shimmer
type: 项目卡
tags:
  - 开源项目
  - 检索
  - 稀疏检索
date: 2026-12-07
updated: 2026-12-07
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://huggingface.co/minishlab/shimmer
  - https://x.com/minishlab/status/2129851409306657241
publish: true
repo: https://huggingface.co/minishlab/shimmer
license: MIT
stars: 无（模型发布在 Hugging Face，不是 GitHub 仓库）
verdict: 只有 76k 参数、推理时不跑模型的静态稀疏检索模型，作者自报多数基准上超过 BM25；适合作为 BM25 的低成本替代候选，成绩待第三方复现
---

# Shimmer

[Shimmer](https://huggingface.co/minishlab/shimmer) 是 Minish Lab 在 2026-12-07 公开发布的英文稀疏检索模型，基于他们的静态 embedding 模型 blink-8M，定位是「直接替换 BM25」。模型卡写明许可证 MIT，整个模型约 76k 参数、磁盘上 851KB（发布帖写的是约 72k，以模型卡为准）。

## 怎么工作

- 文档侧用分词加稀疏查表编码，查询侧每个词只乘一个常数，查询时不需要编码。
- 权重落在模型自己 3 万词的词表上，可以作为 impact 存进任何倒排索引。
- 和 BM25 的关键区别：不依赖语料统计量，文档表示只取决于文档本身，适合语料分布经常变化的场景。
- 通过 `model2vec[sparse]` 或 Sentence Transformers 的 `SparseEncoder` 加载。

## 成绩（作者自报，nDCG@10）

- BEIR-15：43.0，BM25 41.3，blink-8M 37.7；LightOn 去污染版 BEIR：50.8 对 48.5。
- RTEB（英文 beta）：39.6 对 BM25 32.2；MTEB 英文检索、BRIGHT、MIRACL-en 也小幅领先 BM25。
- 和 150M 参数的学习型稀疏、稠密模型相比仍差一截（BEIR-15 约 43 对 54–57），只在少数领域集上接近或超过。

## 判断

它把「CPU 甚至端侧就能跑的第一路召回」往前推了一步，适合在混合检索里替换 BM25 做对照实验。成绩都是作者自报，单个数据集上也有输给 BM25 的情况（如 FEVER、HotpotQA、Touché），上线前要在自己的语料上比。

## 和相邻项目的差别

- 对照 BM25：同样是倒排索引、无 GPU，但不需要语料统计。
- 对照 [[OpenEmbed]]、[[Nemotron-3.5-Retriever]]：那些是需要跑 transformer 的稠密或多模态检索模型，效果更高、成本也高得多。

趋势背景见 [[RAG与检索手段]]。入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
