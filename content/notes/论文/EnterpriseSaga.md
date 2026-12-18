---
title: EnterpriseSaga：12 亿 token 跨 12 系统企业演化知识检索基准
type: 论文笔记
tags:
  - 论文
  - RAG
  - 企业知识
date: 2026-12-18
updated: 2026-12-18
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.25235
  - https://enterprisesaga-leaderboard.onrender.com/
publish: true
---

# EnterpriseSaga

微软与 Emory 大学提出企业级证据检索与推理基准 **EnterpriseSaga**（[arXiv:2612.25235](https://arxiv.org/abs/2612.25235)），模拟一家 B2B SaaS 公司 18 个月、12 个企业系统的演化历史，导出序列化规模达 12.13 亿 token，包含 966 道需要跨系统、按时间与业务范围辨析相似活动的问答。

## 论文在做什么

现有企业 RAG 基准往往语料偏小、缺少时间演化和跨系统同名干扰。EnterpriseSaga 用粗到细的企业仿真框架生成跨邮件、工单、文档、代码库等 12 套系统的长期演化记录，专门考「参与者相同、术语相同、但时间和业务范围不同」的证据拼接与消歧。

## 核心发现

- 在 7 套检索/问答系统上，**重排（reranking）与迭代搜索（iterative search）**都能显著提升答案质量，但全库检索表现仍大幅落后于直接提供金标证据的上限。
- **多跳推理（multi-hop）与信息综合（synthesis）之间出现系统排名反转**：擅长关系追踪的系统未必擅长全局覆盖召回，两种能力往往此消彼长。
- 固定问题和金标文件、只扩大公司背景噪音规模时，所有系统性能持续下滑。

## 可借鉴的点

企业级检索的真正难点不在「能不能搜到关键词」，而在历史积累后如何从大量同名、同参与者、同术语的干扰项里消歧，以及在多跳精准定位和全局覆盖之间做策略路由。可与 [[RAG与检索手段]]、[[RELEVER]]、[[MExAS]] 对照阅读。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
