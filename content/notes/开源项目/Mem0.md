---
title: Mem0
type: 项目卡
tags:
  - 开源项目
  - 记忆
date: 2026-11-17
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 企业知识库
sources:
  - https://github.com/mem0ai/mem0
  - https://mem0.ai
  - https://www.doit.com/blog/why-i-unplugged-every-memory-plugin-on-all-our-hermes-bots
publish: true
repo: https://github.com/mem0ai/mem0
license: Apache-2.0
stars: 69095
verdict: 给 agent 加一层可持久记忆的常用薄方案；先用原始记录检索做基线，再决定要不要上它
---

# Mem0

[Mem0](https://github.com/mem0ai/mem0) 给 agent 和应用程序提供可持久的记忆层。官网是 [mem0.ai](https://mem0.ai)。许可证是 Apache-2.0。星标 69,095，统计截至 2026-11-17（太平洋时间）。

## 开源范围

它比 [[Graphiti]] 更薄，更常被用在「记住偏好和关键事实」而不是企业级时效图。上线之前，应先跑「原始记录 + 检索 + 重排」这条基线，见 [[RAW-RAG]] 和 [[RAG与检索手段]]。记忆层和文档问答不是同一件事。

入口：[[indexes/开源项目]]。

2026-12-30 补充：[[ProvGauge]] 在 400 道 LoCoMo 题上审计 Mem0，只对齐证据 token 时 Mem0 领先平铺检索 14–16 分，把构建记忆花的 token 也补给平铺检索后反而落后 6–7 分。评估记忆层时要按总 token 口径和朴素检索同场比较。

2027-01-01 补充：一份在 19 台 Hermes Agent 上的生产实测称，Mem0 写入成本约为原生记忆的 3 倍，并在不需要记忆的普通回合里触发检索、拖慢回复，作者最终拔掉了它（作者自报，详见 [[Agent记忆与聊天记录工具]]）。
