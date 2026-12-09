---
title: Memory Tax
type: 论文笔记
tags:
  - 论文
  - RAG
  - 记忆
date: 2026-11-17
updated: 2026-12-08
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2610.34073
  - https://p99log.com/designing-memory-for-ai-agents/
publish: true
---

# Memory Tax

[Memory Tax: Dissecting the Net Value of Agent Memory](https://arxiv.org/abs/2610.34073) 把 agent 记忆系统的代价和收益拆开看：维护记忆层要付「税」，不一定总能赚回来。

几组常被引用的数字（转引自 [p99log 的综述](https://p99log.com/designing-memory-for-ai-agents/)）：作者对比了 11 种记忆系统和直接按块检索原始历史，覆盖三个基准和三种模型底座，很多专用记忆系统不如朴素检索，例如 LongMemEval-s 上用小 Qwen 模型，朴素检索 72.2，某记忆系统 31.8。论文把「记忆系统答对而朴素检索答错」记为收益，反过来记为「税」；给一个记忆系统加上回查原始历史的通路并统一重排后，分数从 73.6 升到 82.8，税从 12.0 降到 5.2。

它和 [[RAW-RAG]] 一起，把讨论从「要不要做更聪明的记忆」拉回「先衡量净收益」。对工程上的含义见 [[RAG与检索手段]] 和 [[Agent记忆与聊天记录工具]]。

入口：[[indexes/论文]]。
