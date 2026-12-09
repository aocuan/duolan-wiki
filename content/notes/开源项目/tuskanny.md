---
title: tuskanny
type: 项目卡
tags:
  - 开源项目
  - 检索
  - 向量检索
date: 2026-12-08
updated: 2026-12-08
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://github.com/tusKANNy/tuskanny
  - https://pypi.org/project/tuskanny/
publish: true
repo: https://github.com/tusKANNy/tuskanny
license: MIT
stars: 26
verdict: 嵌入式的稠密 / 稀疏 / 多向量检索库合集，适合做检索实验和自己拼两阶段管线；不是向量数据库，刚发布，成熟度待观察
---

# tuskanny

[tuskanny](https://github.com/tusKANNy/tuskanny) 是 tusKANNy 团队把自家三个 Rust 向量检索库打包成的 Python 包（`pip install tuskanny`），三个模块用同一套约定。许可证 MIT，星标 26（截至 2026-12-08，太平洋时间），仓库创建于 2026-11-30。

## 三个模块

| 模块 | 底层库 | 用途 |
|---|---|---|
| `tuskanny.kannolo` | kANNolo | 稠密、稀疏、多向量数据的 HNSW、IVF 和精确索引，支持 f16、乘积量化、RaBitQ 等编码，带重打分阶段 |
| `tuskanny.seismic` | Seismic | 面向学习型稀疏向量（SPLADE 一类）的倒排索引 |
| `tuskanny.tachiom` | TACHIOM | 多向量 / 后期交互（ColBERT 风格）检索，用 MaxSim 打分 |

仓库描述强调「可组合的两阶段索引」：一种表示做首轮召回，再用另一种表示重打分，例如稀疏召回加多向量重排。

## 判断

和 Weaviate、Qdrant 这类完整数据库不同，它是嵌入到 Python 进程里的检索库，适合比较不同索引和向量表示、或自己拼检索管线。「稀疏首召回 + 多向量精排」正是 [[RAG与检索手段]] 里提到的常见组合。项目刚发布、社区很小，生产使用前要自己评估。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
