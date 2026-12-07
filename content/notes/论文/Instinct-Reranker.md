---
title: "Instinct-Reranker：既排序又做“留不留”决策的小型重排器"
type: 论文笔记
tags:
  - 论文
  - 重排
  - 检索
date: 2026-12-06
updated: 2026-12-06
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.00868
  - https://github.com/SerendipityOneInc/instinct-reranker
publish: true
---

# Instinct-Reranker：既排序又做“留不留”决策的小型重排器

论文 [Instinct-Reranker: From Ranking to Decisions in Retrieval](https://arxiv.org/abs/2612.00868)（arXiv 2612.00868，2026-12-01）；代码仓库 Apache-2.0，星标仅 1（截至 2026-12-06，太平洋时间），三个模型放在 Hugging Face。

## 论文在做什么

检索系统和 agent 常把重排分数当决策用：保留哪些文档、有没有任何相关文档。但普通重排器排序好、在单一阈值下决策差；专门的决策模型决策好、排序差。

## 主张与边界

- 0.8B、2B、4B 三个模型，在任务指令下逐个判断候选，一次前向输出 P(yes)，并训练得让分数水平在重训后保持稳定，便于固定阈值。
- 作者自报：作为排序器，在九类基准的多数上追平或超过同尺寸开源重排器；4B 作为决策模型，在答案触发、预算约束等任务上追平或超过前沿决策模型，且不牺牲排序能力。
- 数字没有第三方复测。

## 可借鉴的点

重排阶段「校准分数 + 能拒答」可能成为新标配，适合需要控制送进 LLM 的上下文数量的 RAG 或 agent 链路。和 [[Decision-Models-as-Rerankers]] 是同一问题的两个方向：一个用现成决策模型去重排，一个把重排器训练成能做决策。概念见 [[决策模型检索]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
