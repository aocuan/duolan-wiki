---
title: "MAG：一个模型按层深共享检索、重排与搜索规划"
type: 论文笔记
tags:
  - 论文
  - RAG
  - Agentic检索
date: 2026-12-28
updated: 2026-12-28
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.37124
  - https://github.com/deeplethe/mag
publish: true
---

# MAG：一个模型按层深共享检索、重排与搜索规划

MAG（*MAG: Unifying Retrieval, Reranking, and Search Planning through Shared Parameters*，[arXiv:2612.37124](https://arxiv.org/abs/2612.37124)，2026-12-22）研究 agentic RAG 里通常分给不同模型的检索、重排和搜索规划，能否共用一套权重，只靠输入和计算深度来区分。

## 论文在做什么

MAG 用同一个 4B 模型：前 4 层做检索，12 层做过滤，全部 32 层做重排和搜索规划。

## 主张与边界

- **把当前子查询给重排器**：多跳搜索中，agent 当前的子查询往往点名了连接证据和原问题的实体。在 MuSiQue 后续跳的相同候选集上，同时看“原问题 + 当前子查询”的 12 层重排器，优于只看原问题的 32 层重排器（此前未被引用的证据上 recall@10 为 54.0% 对 50.0%）；遮掉这个实体后，12 层的成绩降到 43.5%。
- **浅层过滤省时间**：浅层过滤后只让 100 篇里的 20 篇进入全深度打分，重排耗时降低 26%，最终召回相近。
- **整体结果**：MuSiQue 最终 recall@10 为 94.85%。
- **分任务适配器不划算**：为各任务单独训练适配器只多 0.7 个百分点召回，但合并后推理时峰值显存从 13.7 GB 升到 20.9 GB。

以上数字均为论文自报。

## 有没有代码

有。代码在 [deeplethe/mag](https://github.com/deeplethe/mag)（Apache-2.0），模型在 Hugging Face 的 DeepLethe/MAG-4B。

## 可借鉴的点

给重排器喂“当前子查询”几乎零成本，可以直接在现有多跳检索流程里试。“早退层做检索和过滤、全深度做重排和规划”是压缩 agentic RAG 部署成本的一条路线，即用同一套权重、不同计算深度替代多模型流水线。能否推广到多跳问答之外，还待第三方验证。决策模型直接做重排的另一条合并路线见 [[JevRerank]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
