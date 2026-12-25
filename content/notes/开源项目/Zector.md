---
title: "Zector"
type: 项目卡
tags:
  - 开源项目
  - RAG
  - 向量检索
  - Zig
date: 2026-12-25
updated: 2026-12-25
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://github.com/leverage-computer/zector
  - https://x.com/eimen0/status/2136002120994459990
publish: true
repo: https://github.com/leverage-computer/zector
license: Apache-2.0
stars: 21
verdict: 零第三方依赖的 Zig 嵌入式向量搜索引擎，用正交旋转 + 缓存行对齐 PQ4 FastScan + 两阶段重排把单机本地检索压到极致，适合本地 RAG 与 Agent 记忆备选
---

# Zector

[leverage-computer/zector](https://github.com/leverage-computer/zector) 是 Leverage 团队开源的嵌入式向量搜索引擎（Zig，Apache-2.0 许可，星标 21，截至 2026-12-25），零第三方依赖并提供 Python 绑定。它定位为本地 RAG、工作区文档与 Agent 记忆的进程内检索组件，无需独立部署向量数据库服务。

## 核心技术路径

Zector 的设计重点是把量化图索引与现代 CPU SIMD / 缓存局部性压到极致：

1. **2 轮 FWHT 正交旋转**：降低向量各维度能量不均对低比特量化的影响；
2. **Layer-0 内联 4-bit PQ4 FastScan**：将 16 个邻居打包进缓存行对齐块，利用 AVX-512 / AVX2 / NEON 寄存器并行打分；
3. **自适应 ε 早停 + int8/f32 两阶段重排**：在低精度粗筛后补齐召回精度。

## 性能与成熟度

按作者在单线程 AVX-512 环境下复现的 `ann-benchmarks` 自报数据（仓库附完整复现脚本），在 90% recall@10 下 `nytimes-256` 达 6,236 QPS、`glove-100` 达 3,919 QPS，相比 NGT-qg、量化 FAISS、ScaNN 和 USearch 快 1.5–17×。注意当前项目仍处早期（星标 21），尚未经过大规模第三方生产验证，但代表了嵌入式本地检索走向「零依赖 + 极致 SIMD 缓存优化」的清晰方向。

相关主题见 [[RAG与检索手段]]、[[Supernova]]、[[indexes/RAG检索]]、[[indexes/开源项目]]。
