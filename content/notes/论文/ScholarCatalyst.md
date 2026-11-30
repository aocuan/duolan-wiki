---
title: ScholarCatalyst：找「能启发研究」的论文，agentic search 不如直接检索
type: 论文笔记
tags:
  - 论文
  - RAG
  - 评测
date: 2026-11-29
updated: 2026-11-29
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2610.02202
  - https://github.com/stanford-iris-lab/ScholarCatalyst
publish: true
---

# ScholarCatalyst：找「能启发研究」的论文，agentic search 不如直接检索

[ScholarCatalyst: A Benchmark for Retrieving Papers that Inspire New Research](https://arxiv.org/abs/2610.02202)（Stanford 等，2026 年 10 月）。

## 论文在做什么

给出一个初始研究问题，要求从项目开始时已有的文献里找出「能启发这项研究」的论文。标注来自 184 位第一作者，他们对自己 207 篇近期计算机论文亲自判断哪些文献起了启发作用。

## 主张与边界

论文自报：agentic search 把同一个检索器当作工具调用，Recall@20 只有 0.42，低于直接用 embedding 检索的 0.48；更强的 agent 也只到 0.51。作者认为这类检索需要的不是语义相似，而是判断「哪篇对这个问题有用」，应该把这种判断训练进检索器本身。

## 有没有代码

基准和代码在 [stanford-iris-lab/ScholarCatalyst](https://github.com/stanford-iris-lab/ScholarCatalyst)。

## 可借鉴的点

- 「多轮 agent 搜索不一定更好」的一个反例，见 [[Agentic搜索]]。
- 适合给 deep research 类系统做压力测试，并且单独评测检索环节。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
