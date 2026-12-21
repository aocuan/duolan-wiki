---
title: Count Bytes, Not Vectors
type: 论文笔记
tags:
  - 论文
  - RAG
  - 多向量检索
date: 2026-12-21
updated: 2026-12-21
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.23342
publish: true
---

# Count Bytes, Not Vectors

论文 *Count Bytes, Not Vectors: At Equal Storage, Many Low-Bit Vectors Beat Few Full-Precision Ones*（[arXiv:2612.23342](https://arxiv.org/abs/2612.23342)，2026-12-14）研究 ColPali 等多向量（late-interaction）文档检索器在固定存储预算下的压缩策略权衡。

## 论文在做什么

ColPali 类检索器每页需存储约上千个向量（bf16 下约 258 KB）。论文在每页 256 B 到 16 KB 的等字节预算下，系统对比了减少向量数（剪枝、合并）与降低单向量精度（量化）等压缩策略。

## 主张与边界

- **不能只按单一维度评估压缩**：每页存储大小由「向量数 × 维度 × 每维比特数」共同决定。
- **更多低比特质心胜出**：在每页 ≤4 KB 的预算内，用 k-means 合并页面向量后，保留更多 1–2 bit 质心显著优于保留更少 bf16 质心。论文自报在 ViDoRe v1 的 1 KB/页预算下，64 个 1-bit 质心比 4 个 bf16 质心高出 12.6 个 nDCG@5 点，且该结论在 ViDoRe v2/v3 及另一检索器上同样成立。
- **极简强基线**：在测试的各类剪枝、合并与量化方案中，没有任何方案在任意预算下显著超过「k-means + 1-bit 质心」。

## 有没有代码

论文摘要未注明公开代码仓库。

## 可借鉴的点

做多向量文档检索的存储压缩时，先以「每页字节预算」而不是「每页向量条数」对齐评测，并把「k-means 聚类 + 1-bit 量化」作为默认基线，能省去大量复杂剪枝策略的工程投入。

相关条目见 [[MUVERA均值中心化]]、[[RAG与检索手段]]、[[indexes/论文]]、[[indexes/RAG检索]]。
