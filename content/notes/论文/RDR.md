---
title: RDR：一个编码器递归生成下一步查询，统一单跳和多跳检索
type: 论文笔记
tags:
  - 论文
  - RAG
  - 多跳检索
date: 2026-12-14
updated: 2026-12-14
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.18472
  - https://github.com/UKPLab/RecursiveDenseRetrieval
  - https://huggingface.co/UKPLab/RDR-8B
publish: true
---

# RDR：一个编码器递归生成下一步查询，统一单跳和多跳检索

[Recursive Dense Retrieval](https://arxiv.org/abs/2612.18472)（UKP Lab 等，Erker、Reimers、Gurevych 等，arXiv，2026-12-11 提交）。

## 论文在做什么

递归检索每一步都要决定「下一步搜什么」和「怎么组织已经找到的证据」，但编码器的训练和推理一直按场景分开做。RDR 把这件事交给一个带指令的稠密编码器：把检索目标、查询和已经看到的文档拼成一个状态，编码成一个查询向量去查固定索引；检到的文档再并进状态重新编码，反复下去长成一棵检索树，最后把树上各节点的证据分数聚合成排序。

因为指令是状态的一部分，同一个编码器换一条指令，就既能细化单跳查询，也能沿多跳证据链往下走，不必每一步都调大模型改写查询。

## 主张与边界

- 训练了 RDR-8B，训练集 Recursive Retrieval Worlds（RRW）共 475 万样本。
- 四层、分叉 3 的检索树在 MuSiQue 和 BrowseComp+ 上 Recall@5 为 80.14 和 25.28，四个多跳基准都超过现有编码器和多跳检索器；单跳上树形聚合把五个基准的均值提高 2.5 分。平均比最强基线高 5.8（多跳 Recall@5）和 3.6（单跳 nDCG@10）。以上为作者自报。
- 代价是一次检索要做多次编码和查索引，延迟和成本随树的深度、分叉增长。

## 有没有代码

[代码](https://github.com/UKPLab/RecursiveDenseRetrieval)和 [RDR-8B 模型](https://huggingface.co/UKPLab/RDR-8B)都已公开，Apache-2.0；仓库还给了 agent skill 和 MCP 接法。

## 可借鉴的点

这是「模型驱动的多轮检索」往检索器内部下沉的一个代表：不是让 agent 反复改写查询，而是让检索器自己按状态走下一步。做多跳或 agentic 检索时，可以拿它当检索端基线，和「LLM 改写 + 普通检索器」比成本与召回。背景见 [[Agentic搜索]]、[[RAG与检索手段]]，「何时停」见 [[ParetoPush]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
