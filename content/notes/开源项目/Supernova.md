---
title: "Supernova"
type: 项目卡
tags:
  - 开源项目
  - RAG
  - 向量检索
  - 评测基准
date: 2026-12-24
updated: 2026-12-24
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://github.com/qdrant-labs/supernova
  - https://qdrant-labs.github.io/supernova/
  - https://arxiv.org/abs/2612.37646
  - https://huggingface.co/datasets/Qdrant/FineWeb-10B
publish: true
repo: https://github.com/qdrant-labs/supernova
license: Apache-2.0
stars: 42
verdict: 补齐百亿级多类型向量（稠密/稀疏/多向量/带过滤）精确真值生成与评测工具链，适合大规模向量引擎选型基线
---

# Supernova

[Supernova](https://github.com/qdrant-labs/supernova) 是 Qdrant Labs 开源的分布式嵌入生成与大规模精确近邻检索工具链（Python，Apache-2.0 许可，星标 42，截至 2026-12-24），配套论文 *Supernova: Scaling Vector Search Evaluation to 10 Billion Vectors*（[arXiv:2612.37646](https://arxiv.org/abs/2612.37646)，2026-12-22）同步发布了包括 [Qdrant/FineWeb-10B](https://huggingface.co/datasets/Qdrant/FineWeb-10B)（50+ TiB，含 100 亿稠密向量、100 亿稀疏向量及 FineWeb 原文与元数据）在内的三套检索基准。

## 解决什么问题

现有向量数据库基准普遍停留在单机规模或纯稠密向量，缺少过滤检索、稀疏检索、多向量检索以及百亿规模下的精确 ground truth。当向量规模超过单节点内存与存储上限时，连生成可信的召回真值本身都很困难。

Supernova 将分布式嵌入生成与可扩展精确近邻检索做成统一工具链：论文报告其在稠密、稀疏、多向量与带过滤检索上对齐或超越现有基线，精确稠密检索较 FAISS 快至多 2.17×、较 cuVS 快至多 3.65×；在 20 台 EC2 实例上用 41.6 分钟、约 $32.41 成本即可为 12 万条稠密/稀疏/过滤查询计算出 100 亿向量上的精确真值。

## 判断与参考价值

对需要评估超大规模混合检索与带元数据过滤召回率的团队，Supernova 提供了可复现的真值计算管线与公开基准，避免用过小或纯稠密测试集误判引擎在生产过滤场景下的真实召回退化。

相关主题见 [[RAG与检索手段]]、[[indexes/开源项目]]、[[indexes/RAG检索]]。
