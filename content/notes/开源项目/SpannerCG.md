---
title: SpannerCG
type: 项目卡
tags:
  - 开源项目
  - RAG
  - 代码检索
  - MCP
date: 2026-12-21
updated: 2026-12-21
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://github.com/cloudspannerecosystem/spannercg
  - https://cloud.google.com/blog/products/databases/cut-ai-coding-agent-token-costs-with-code-graphs-on-spanner
publish: true
repo: https://github.com/cloudspannerecosystem/spannercg
license: MIT
stars: 438
verdict: 适合大型多仓库团队分摊建图成本，用预建结构图谱 + MCP 替代编码 Agent 反复盲扫；单仓小项目收益有限
---

# SpannerCG

[SpannerCG](https://github.com/cloudspannerecosystem/spannercg)（Spanner Code Graph）是 Google Cloud 开源的代码图谱索引器与 MCP 工具，将代码仓库中的符号、调用路径与跨仓依赖建成 Spanner Graph，供 Claude Code、Codex 等编程 Agent 通过 MCP 做确定性搜索、代码导航与影响分析。源码留在本地环境，私有 Spanner 实例仅存图谱元数据。

许可证为 MIT，星标 438（统计截至 2026-12-21）。

## 开源范围

索引器与 MCP 服务端以 MIT 开源（TypeScript）；底层图存储依赖 Google Cloud Spanner 实例。

## 解决的问题与效果

在大型企业多文件仓库中，编程 Agent 用传统 grep 与整文件读取探索代码常耗掉大量轮次和 token，且早期加载的原始文件会在后续每轮被重复计入缓存 token 成本。Google 内部基准自报，接入 SpannerCG 后 token 消耗最多降低 50%、工具调用次数最多降低 65%。

## 和相邻项目的差别

- 对照「grep 打底 + 局部结构补位」（参见 [[Harness-Engineering]]、[[RAG与检索手段]]）：SpannerCG 把结构补位前置为共享的跨仓库图谱服务，适合多人高频检索大型多仓代码库的团队分摊建图与运维成本；单仓小项目直接用本地 grep 与 LSP 往往更轻。

入口见 [[indexes/开源项目]]、[[indexes/RAG检索]]。
