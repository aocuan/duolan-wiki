---
title: HeadMem：用模型自带的检索头做紧凑记忆
type: 论文笔记
tags:
  - 论文
  - RAG
  - 记忆
  - 长上下文
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2611.41395
publish: true
---

# HeadMem：用模型自带的检索头做紧凑记忆

[HeadMem: Turning an LLM's Retrieval Heads into a Compact Memory for Later Question](https://arxiv.org/abs/2611.41395)（2026 年 11 月，香港中文大学、北京邮电大学）。

## 论文在做什么

文档、代码库和 agent 历史通常是「先读进来，之后被问很多次」。现有做法各有代价：问题来之前压缩 KV cache，会丢证据；保留完整 KV cache，每份文档要占 GB 级内存；稠密检索又要另配 embedding 模型和索引。

HeadMem 的观察是：模型内部本来就有一小撮做 token 匹配的「检索头」。每个模型只需检测一次（Llama-3.1-8B 检出 16 个），之后对每份上下文只存这些头的压缩 key。提问时，只用问题本身经过这些头算 softmax，选出最相关的一段 token 让模型重读。

## 主张与边界

以下为论文自报：

- 默认配置下，内存约为 Llama-3.1-8B 完整 bf16 KV cache 的 1/290。
- 不需要训练，不需要 LLM 之外的模型，也不需要每个问题重新过一遍上下文。
- 在多问题的 RULER 式长上下文上明显超过四种 KV 压缩方法；和 BM25 或稠密检索融合后，在 128k token 上超过 BM25 和带重排的稠密 RAG（Llama-3.1-8B 和 Qwen2.5-7B）。
- 问题和证据没有共同词、长聊天历史、超出模型上下文窗口时也能用。

边界：需要能拿到模型内部注意力，只适用于自己部署的开源权重模型，调用闭源 API 用不上。评测集中在 7B–8B 模型。

## 有没有代码

论文页未见公开代码链接，以原文为准。

## 可借鉴的点

- 它是「全塞进长上下文」和「外挂 RAG」之间的一条中间路线：把检索放进模型自己的注意力里。
- 它只负责「建议重读哪些 token」，所以能和现有 KV 压缩、BM25、稠密检索叠加，不是二选一。
- 自部署模型做 agent 长期记忆时值得试；记忆层整体取舍见 [[Agent记忆与聊天记录工具]]，朴素基线见 [[RAW-RAG]]。

综述见 [[RAG与检索手段]]。入口：[[indexes/论文]]、[[indexes/RAG检索]]。
