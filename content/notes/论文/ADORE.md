---
title: ADORE：以检索结果与相关性评估为闭环反馈的 BM25 多轮查询扩展
type: 论文笔记
tags:
  - 论文
  - RAG
  - 检索
date: 2026-12-31
updated: 2027-01-01
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2606.13905
  - https://github.com/aminbigdeli/ADORE
  - https://x.com/amin_bigdelii/status/2138341309362413746
publish: true
---

# ADORE：以检索结果与相关性评估为闭环反馈的 BM25 多轮查询扩展

*ADORE: Iterative Query Expansion with Retrieval-Grounded Relevance Feedback*（[arXiv:2606.13905](https://arxiv.org/abs/2606.13905)，v1 2026-06-11，v2 2026-11-27）指出，HyDE、Query2Doc 等主流 LLM 查询扩展只靠模型单向生成、不看目标语料库的真实响应，很容易发生主题漂移、放大误导词或漏掉关键区分术语。

## 论文在做什么

作者提出 **ADORE（ADapt → Observe → Relevance Evaluate）** 多轮闭环查询扩展框架，把检索结果直接变成下一轮扩展的控制信号：

1. **Adapt**：每轮由 LLM 生成伪段落并交给 BM25 检索；
2. **Observe & Relevance Evaluate**：用 LLM 相关性评估器对新召回文档按 0–3 级打分，评估时始终锚定原始查询以防止多轮漂移；
3. **Feedback**：根据评分反馈指导下一轮扩展——强化命中相关文档的术语、补齐尚未覆盖的查询面向、抑制引入噪声的误导词。

## 主张与边界

在 TREC DL、5 个 BEIR 数据集与 7 个高推理难度 BRIGHT 子域上（统一采用 GPT-4.1，论文自报数据）：

- BEIR 平均 nDCG@10 较原生 BM25 提升 24.5%，较最强查询扩展基线提升 3.6%；
- 在高推理难度的 BRIGHT 上，将 BM25 从 0.170 提升至 0.379（翻倍以上），超过最强查询扩展基线 9.2%。

边界在于多轮 LLM 生成加在线相关性打分带来的延迟与推理成本较高，更适合高价值、高难度的复杂检索任务，而非毫秒级普通搜索。

## 有没有代码

有。代码发布在 [aminbigdeli/ADORE](https://github.com/aminbigdeli/ADORE)（Python，8 星，截至 2026-12-31 仓库未包含显式许可证文件）。

## 可借鉴的点

这项工作把原本只在离线评测中使用的 LLM-as-judge 相关性判断前移为在线检索控制信号，也再次印证：配合强推理模型和语料库闭环反馈，纯词法检索 BM25 的上限远比单轮查询时代更高。

## 对企业知识库的意义（2027-01-01 补充）

很多企业知识库已有 Elasticsearch / OpenSearch，并依赖 BM25 在检索前做权限过滤。遇到需要推理或跨术语的复杂问题时，可以先试这种「检索反馈闭环改写查询」，在不引入新向量库的前提下拉高召回。落地时要给迭代轮数设硬上限，不要把停止权完全交给模型，否则延迟和成本会失控。视觉文档上的同类思路见 [[Piika-V-SPLADE]]。

相关笔记：[[RAG与检索手段]]、[[企业知识库开源选型]]。入口：[[indexes/论文]]、[[indexes/RAG检索]]。
