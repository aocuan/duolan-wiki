---
title: Agent 记忆的来源撤销误差与溯源分层架构
type: 论文笔记
tags:
  - 论文
  - RAG
  - 记忆
  - 溯源
date: 2026-12-21
updated: 2026-12-21
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.28144
  - https://arxiv.org/abs/2612.27248
publish: true
---

# Agent 记忆的来源撤销误差与溯源分层架构

本笔记合并梳理两篇从评测与生产架构两端指向同一根因的论文：*Losing Track of Sources: Measuring and Preventing Revocation Errors in Agent Memory Systems*（[arXiv:2612.28144](https://arxiv.org/abs/2612.28144)，2026-12-17）与 *Compile-on-Read or Compile-on-Write? A Hybrid Context Graph for Agentic Retrieval*（PayPal Engram，[arXiv:2612.27248](https://arxiv.org/abs/2612.27248)）。

## 论文在做什么

- **Losing Track of Sources**：在 10 个真实场景、40 组双来源合并用例下评测 [[Graphiti]]、[[Mem0]] 和 [[Cognee]] 在撤销单个来源时的两类错误——删不干净导致继续泄露（over-retention）与误删其他未撤销来源仍支持的事实（over-redaction）。
- **PayPal Engram**：针对 compile-on-write（写入时预合成知识）与 compile-on-read（保留原始事件、查询时合成）的两难，提出生产级混合上下文图谱架构。

## 主张与边界

- **撤销误差的根因**（论文自报评测结果）：[[Graphiti]] 会通过共享摘要继续泄露已撤销内容（over-retention），[[Mem0]] 会误删另一份未撤销来源仍支持的事实（over-redaction），[[Cognee]] 在其检索层级下未出现这两类错误。根因在于系统只记「写入来源」而未记录「支持该论断的完整来源集合」；补齐支持集可消除误删，但如果单条记录揉合了需要不同决策的多个论断，撤销内容仍会残留。
- **混合分层解法（Engram）**：底层保留不可变事件账本以保证来源保真度（source fidelity），上层维护可重建、带来源溯源的图谱投影，并在检索层保留相互矛盾的观点而非在写入时强行合并覆盖。

## 有没有代码

两篇论文摘要均未附公开开源仓库链接。

## 可借鉴的点

Agent 记忆架构正在从「写入时压缩成单一摘要」转向「不可变原始事件 + 细粒度来源支持集 + 可重建索引」（参见 [[事件日志即记忆]]）。对于需要合规删除、权限变更或长期知识演化的系统，保留原始事件账本与论断级支持集是必要前提，不能把删改寄希望于单一摘要的二次编辑。

相关条目见 [[ForgetMeNot]]、[[MemCtrl]]、[[事件日志即记忆]]、[[indexes/论文]]、[[indexes/RAG检索]]。
