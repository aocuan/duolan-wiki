---
title: RELEVER：找「明确陈述了某个关系」的段落，late interaction 明显领先
type: 论文笔记
tags:
  - 论文
  - rag
  - 检索评测
date: 2026-12-16
updated: 2026-12-16
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.19826
  - https://github.com/airbagdeer/Relever
  - https://x.com/i/status/2133027429287342189
  - https://x.com/i/status/2133048380779872403
publish: true
---

# RELEVER：找「明确陈述了某个关系」的段落，late interaction 明显领先

[Similar but Not Asserted: RELEVER, a Benchmark for Relation Evidence Retrieval](https://arxiv.org/abs/2612.19826)（arXiv 2612.19826，2026-12-12 提交，已被 EACL 2027 主会接收；作者 Eyal Stolov、Yoav Goldberg、Oren Glickman）。

## 论文在做什么

把「关系证据检索」单独拿出来测：给定两个实体和一种关系，要找的是**明确说出这条关系**的段落，而不是只同时提到这两个实体、话题相近的段落。高风险场景（核查、合规、溯源）要的是前者，通用检索基准测的多半是后者。

规模：1,100 条查询，约 108 万个英文维基百科段落，224 万多个查询—段落对，由经人工校验的 LLM 评审打标。

## 主张与边界

- 评测了 18 个检索器和 10 个重排器，整体有明显天花板：最好的检索器是 2021 年的 ColBERTv2（约 1.1 亿参数，late interaction），Precision@R 也只有 0.245；第二名是另一个 late interaction 模型 jina-embeddings-v4 的多向量版。最好的单向量 dense 模型 P@R 在 0.2 左右。
- 通用检索榜预测不了这个任务：RTEB 排第一的 Octen-Embedding-8B 在这里只排第 11。
- 边界：只覆盖英文维基百科和实体间关系这一类查询；标注依赖 LLM 评审（有人工校验）。

后续线索（厂商自报，未经独立复现）：论文发布后，X 上贴出 mixedbread V4 Preview（旧版）只做第一阶段检索、不加重排的成绩，nDCG@10 0.607、P@R 0.402，高于 ColBERTv2 的 0.375 / 0.245，也高于论文里 Qwen3 重排器加 oracle 的两阶段上限 0.559 / 0.355。

## 有没有代码

有。代码在 [airbagdeer/Relever](https://github.com/airbagdeer/Relever)（MIT），论文称代码、数据和评测产物全部公开。

## 可借鉴的点

- 场景要的是「证据真的陈述了某件事」时，token 级匹配的 late interaction 比单向量 dense 更占优，和 [[RAG与检索手段]] 里「单向量装不下全部细节」的判断一致；多向量的工程坑见 [[MUVERA均值中心化]]、[[LIRK-Bench]]。
- 只按 MTEB / RTEB 排名选 embedding 模型可能选错：上线前用自家任务的小样本测一遍，尤其是区分「相似」和「被断言」的任务。
- 「相似但没断言」是一类典型干扰项，适合加进自己的检索回归集。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
