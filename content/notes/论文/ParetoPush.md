---
title: ParetoPush：教搜索 agent 在最可靠的地方停下
type: 论文笔记
tags:
  - 论文
  - agentic搜索
  - 强化学习
date: 2026-12-13
updated: 2026-12-13
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.14034
publish: true
---

# ParetoPush：教搜索 agent 在最可靠的地方停下

[ParetoPush: Expanding the Accuracy-Efficiency Frontier of Search Agents Beyond Their Natural Rollouts](https://arxiv.org/abs/2612.14034)（arXiv，2026-12-08 提交）。

## 论文在做什么

搜索 agent 要在答案准确率和工具调用成本之间取舍。以往方法只看策略自然跑完的终点。作者沿单条搜索路径跟踪模型对正确答案的置信度，发现它常在中途某一步见顶，之后继续搜反而下降。很多自然终点，都不如同一路径上更早、更便宜、也更可靠的停点。

## 做法

用正确答案的置信度构造奖励，只惩罚每条路径上「最可靠停点之后」的调用；再用一个联合梯度更新，在 token 级把这些更早的停点蒸馏进策略，同时用 GRPO 强化最好的自然轨迹。在四个多跳问答基准上，准确率提高、工具调用明显减少，每个基准的 Pareto 超体积都最高（作者自报）。

## 可借鉴的点

检索轮数不是越多越好。「什么时候检索、什么时候停」正在从启发式变成可训练的目标。和 [[Search-When-Needed]]（按中间结论可靠度决定要不要搜）、[[MExAS]]（agent 多搜几轮也找不全）一起读；概念见 [[Agentic搜索]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
