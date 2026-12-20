---
title: Knolo
type: 项目卡
tags:
  - 开源项目
  - RAG
  - MCP
  - 多Agent
  - 可验证检索
date: 2026-12-20
updated: 2026-12-20
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/HiveForensics-AI/knolo-core
  - https://knolo.org
publish: true
repo: https://github.com/HiveForensics-AI/knolo-core
license: Apache-2.0
stars: 507
verdict: 面向多 Agent 知识共享的可验证知识镜像框架，不依赖向量库，用摘要固定版本并通过 MCP 挂载，目前仍处早期
---

# Knolo

[Knolo](https://github.com/HiveForensics-AI/knolo-core)（核心包 `@knolo/core` 6.2.6 / Knolo 6.2.0，Apache-2.0 许可，星标 507，截至 2026-12-20）是面向 AI Agent 之间共享知识的本地优先开源框架。核心思路是把知识打包为可移植的 **Knowledge Image（知识镜像）**，用摘要（digest）固定版本，在另一台机器上通过 MCP 本地挂载，并校验推理过程读取的知识资产。

## 开源范围与技术特征

- **知识镜像与摘要校验**：一个 Agent 把知识打成单个镜像文件并生成摘要；接收方 Agent 在本地挂载该镜像，对照摘要校验完整性。Knolo 本身不调用模型，也不运行 Agent。
- **确定性检索（KAR）与可审计回执**：V6 引入 KAR（基于 V5 知识镜像与 Committed Evidence Graph 的最小证据集确定性检索，不依赖向量数据库）；6.1.0 增加可验证组合，6.2.0 增加 Knolo Cortex（带可验证轨迹的有界证据检索）。每次查询返回 `receipt id` 与 `state root`（回执文件留在执行查询的本机）。
- **边界声明清晰**：项目明确区分「完整性校验」与「事实正确性」——`SATISFIED` 仅表示声明的证据要求已满足、读取的镜像未被篡改，不代表模型最终回答为真。

## 和相邻项目的差别

- 对照传统向量数据库 RAG（见 [[RAG与检索手段]]）：向量检索把知识藏在应用内部的不透明索引里，召回结果受嵌入模型与近似搜索影响；Knolo 把知识库变成可版本化、可迁移、可校验的独立制品（artifact），适合多 Agent 协作分发与需要追溯「到底读了哪份知识」的场景。
- 成熟度观察：仓库星标与社区规模仍处早期，在大规模文档集上的检索效果、构建维护成本与实际生产落地表现有待继续观察。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
