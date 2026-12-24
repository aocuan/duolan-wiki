---
title: "PocketGraph：按需即时建图的轻量 GraphRAG"
type: 论文笔记
tags:
  - 论文
  - RAG
  - GraphRAG
date: 2026-12-24
updated: 2026-12-24
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.31845
  - https://github.com/senemashak/pocketgraph
publish: true
---

# PocketGraph：按需即时建图的轻量 GraphRAG

论文 *PocketGraph: Just-in-Time Knowledge Graphs for Efficient RAG*（[arXiv:2612.31845](https://arxiv.org/abs/2612.31845)，2026-12-19）针对传统 GraphRAG 离线全量建图成本过高的问题，提出免预建图的「按需即时建图（Just-in-Time KG）」范式。

## 论文在做什么

传统 GraphRAG 在收到第一条用户查询之前就要对全量语料抽取实体和关系，索引成本高昂，且大量被抽取的边在真实查询中从未被命中。PocketGraph 改为查询驱动：
- 引入受在线缓存启发的查询路由器，按当前查询需求决定何时即时建图、复用已有子图或直接回退到常规检索。
- 围绕高中心性实体增量扩展紧凑图谱，只保留高频被访问的关系子集。

## 主张与边界

在多跳问答基准和带时间戳的真实搜索日志流上，论文报告 PocketGraph 在保持有竞争力问答质量的同时：
- 存储的关系数比传统建图方法减少至少 71%。
- 把在线建图、检索与回答的总 token 合并计算，较标准 RAG 最高可省 23%，且查询分布越集中在高频主题，节省越显著。

边界在于首次命中冷门主题时需承担在线抽图延迟，因此更适合查询存在明显热点分布、且语料体量大到离线全量抽图不划算的场景。

## 有没有代码

论文关联仓库 [senemashak/pocketgraph](https://github.com/senemashak/pocketgraph) 截至 2026-12-24 仅包含 README.md（尚未放出完整实现代码与开源许可证）。

## 可借鉴的点

GraphRAG 正在从「离线全量重抽图」走向「去索引期 LLM 调用」与「按查询热点动态建图」并行的轻量化路线。对企业知识库而言，不必一上来就对全部历史文档做全量实体关系抽取，可以先用常规检索承接长尾，只对高频查询簇按需沉淀图结构。

相关主题见 [[RAG与检索手段]]、[[LightRAG]]、[[Graphiti]]、[[indexes/论文]]、[[indexes/RAG检索]]。
