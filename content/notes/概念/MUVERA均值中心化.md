---
title: MUVERA 均值中心化
type: 概念卡
tags:
  - 概念
  - RAG
  - 多向量检索
date: 2026-12-13
updated: 2026-12-13
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://x.com/i/status/2131470432423280710
  - https://github.com/qdrant/fastembed/pull/957
  - https://arxiv.org/abs/2405.19504
publish: true
---

# MUVERA 均值中心化

新一代 ColBERT 类模型的 token 向量挤在一个远离原点的窄锥里，MUVERA 的第一阶段召回因此几乎失效。建索引前减掉语料的 token 均值向量，可以把召回救回来，但不是对所有模型都有用。

## 定义

- [MUVERA](https://arxiv.org/abs/2405.19504) 把一篇文档的多个向量压成一个固定维度编码（FDE），先用单向量 ANN 粗召回，再用精确 MaxSim 重排。它内部用 SimHash 给 token 分桶，也就是随机取过原点的超平面，看 token 落在哪一侧。
- **问题**：较新的 ColBERT 类编码器高度各向异性，两段无关文字的 token 余弦相似度平均在 0.82–0.97。向量聚在远离原点的窄锥里，随机超平面几乎都切不到这个锥，token 落进同一批桶，粗召回接近随机。精确 MaxSim 排序本身受影响不大，因为锥内的相对顺序大体还在。
- **修法**：用目标语料里几百篇文档算出 token 均值，建索引前减掉。查询 token 必须减**同一个**均值，所以这个中心要和索引一起保存；语料变化后要重新检查召回。
- **效果**（帖子作者自报，完整基准表见 FastEmbed 的 [PR #957](https://github.com/qdrant/fastembed/pull/957)，该 PR 给 MUVERA 加可选的中心化）：SciFact 上 answerai-colbert-small-v1 的粗召回（前 100 覆盖精确 MaxSim 前 10 的比例）从约 27% 升到 69%，重排后 nDCG@10 从 0.45 升到 0.73（精确为 0.75）。
- **反例**：colbertv2.0 本来分布就比较均匀，中心化反而让候选召回在 SciFact 上从 80% 掉到 56%，在 FiQA 上从 60% 掉到 15%。有些数据集上即使中心化，召回也上不去。

## 和相近概念的差别

- 和 [[Illusion-of-Test-Time-Reasoning]] 里的「embedding 中心化」是同一类操作，但那里用来去掉检索表示的公共偏置，这里是为了让依赖原点的哈希重新生效。
- 同属「多向量落地的工程坑」，另见 [[LIRK-Bench]]（不同 MaxSim 实现打分不一致）。

用法：凡是依赖原点的第一阶段算法（SimHash/LSH 类），换到新的多向量模型上之前，先看 token 两两余弦，再拿精确 MaxSim 测候选召回，按模型决定开不开中心化。总览见 [[RAG与检索手段]]、[[indexes/RAG检索]]。
