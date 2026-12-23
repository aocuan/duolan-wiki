---
title: "JevRerank：类型化决策模型作为信息检索重排器"
type: 论文笔记
tags:
  - 论文
  - RAG
  - 决策模型
  - 重排
date: 2026-12-23
updated: 2026-12-23
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.33328
publish: true
---

# JevRerank：类型化决策模型作为信息检索重排器

论文 *JevRerank: Typed Decision Models as Reranking Agents in Information Retrieval*（[arXiv:2612.33328](https://arxiv.org/abs/2612.33328)）系统评估了类型化决策模型（Typed Decision Models，给定状态与问题直接输出候选答案集的校准概率分布）在信息检索重排中的三种范式表现。

## 论文在做什么

作者围绕类型化决策模型设计了三种重排组织方式：

- **Pointwise**：逐篇输出相关性概率打分。
- **Pairwise**：对候选文档两两比较。
- **Listwise**：通过滑动窗口在候选集合内直接排序。

基于 Jev 1.13 的实验显示，在 pointwise 与 listwise 范式下均能稳定提升 BM25 与 BGE-base-en-v1.5 检索基线，并以显著低于闭源大模型的标准化重排 API 成本获得有竞争力的排序质量；尤其在推理密集型检索任务上，pointwise Jev 明显优于受测闭源大模型。

## 主张与边界

- 相比让通用大模型生成自由文本再解析排序，类型化决策模型天然输出结构化概率分布，既省 token 成本，又能直接作为校准分数参与融合。
- 边界在于目前实验主要对照 BM25、BGE-base-en-v1.5 及闭源通用大模型重排，与 Cohere、Voyage、Jina 等专用交叉编码器重排 API 的正面大范围基准对比仍有待补齐。

## 有没有代码

论文摘要未附公开代码仓库链接。

## 可借鉴的点

这是「用决策模型替代重型 LLM 做检索重排」方向的首批系统性学术验证，与 [[J2List]]（两层 listwise 长文档重排）和 [[Decision-Models-as-Rerankers]] 形成呼应，说明结构化概率输出在需要推理判断的相关性任务上具备成本与效果双重潜力。

相关概念见 [[决策模型检索]]，索引见 [[indexes/RAG检索]]、[[indexes/论文]]。
