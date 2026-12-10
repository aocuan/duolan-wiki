---
title: SPECTER3
type: 项目卡
tags:
  - 开源项目
  - embedding
  - RAG
date: 2026-12-09
updated: 2026-12-09
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://huggingface.co/collections/allenai/specter3
  - https://huggingface.co/allenai/specter3-base
publish: true
repo: https://huggingface.co/allenai/specter3-base
license: Apache-2.0
stars:
verdict: 面向论文和专利检索的开放 embedding 家族，同时给单向量和多向量版本，适合在同一领域基准上比较两种检索方式
---

# SPECTER3

[SPECTER3](https://huggingface.co/collections/allenai/specter3) 是 Ai2 在 2026-12 初放出的开放权重 embedding 家族，面向科学论文和专利检索。四个模型都标 Apache-2.0：small（约 0.27B）、base（约 0.6B）、large（约 4B），以及 late（约 0.6B，late interaction 多向量）。同时发布的还有 SPECTER-Bench 训练和评测数据，以及过滤假阴性的分类器。

## 做法与特点

- 可以读整篇全文（最长约 32k token），支持向量截断和二值量化。
- 据 Ai2 的发布帖转述，做法是从强通用 embedding 起步，再用 LLM 重排器蒸馏相关性分数。

## 判断

通用 embedding 越来越强，但「垂直领域模型 + 自带领域基准」仍有价值。同一家族同时给单向量和多向量版本，便于在同一套数据上直接比较两种检索方式。对照 [[OpenEmbed]]、[[Nemotron-3.5-Retriever]]，总览见 [[RAG与检索手段]]。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
