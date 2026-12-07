---
title: 测试时推理对多模态检索的帮助可能被高估
type: 论文笔记
tags:
  - 论文
  - 检索
  - embedding
date: 2026-12-06
updated: 2026-12-06
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.04601
publish: true
---

# 测试时推理对多模态检索的帮助可能被高估

论文 [The Illusion of Test-Time Reasoning in Multimodal Retrieval](https://arxiv.org/abs/2612.04601)（arXiv 2612.04601，2026-12-02）检验「先生成思维链、再产出 embedding」的推理式 embedder，看它们报告的提升到底来自哪里。

## 论文在做什么

对五个开源推理式 embedder，在 MMEB-V2 全部任务上，把每个检查点开推理和关推理的结果直接对比。

## 主张与边界

- 提升很小，且集中在视频和 moment retrieval 上。
- 对 embedding 做免训练的均值中心化，就能去掉其中很大一部分：显著性检验里，五个模型有三个在中心化前显著，中心化后只剩两个。原因是 embedding 里有一个共同偏移，让高频候选压过正确候选。
- 去掉推理轨迹损失很小；用一小段文本描述替换推理，效果反而持续更好，推理成本也低得多。
- 作者的解释：embedding token 依赖输入而不是推理轨迹，收益更多来自训练方式，而不是测试时推理。
- 范围限于多模态检索和这五个模型，不能直接推到文本检索或别的 agent 场景。

## 可借鉴的点

评估「推理式检索」时，应该把「embedding 中心化」和「简短文本描述」这类便宜基线放进同一张表。和 [[MExAS]]（agent 多搜几轮也找不全）一起读，是对「多推理、多搜索就更强」的两条反面证据。背景见 [[RAG与检索手段]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
