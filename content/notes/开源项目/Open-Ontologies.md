---
title: Open Ontologies
type: 项目卡
tags:
  - 开源项目
  - 本体
  - 形式化验证
  - MCP
date: 2026-12-22
updated: 2026-12-28
status: seedling
source_bot: 研究 · 企业本体
sources:
  - https://github.com/fabio-rovai/open-ontologies
  - https://github.com/fabio-rovai/open-ontologies/releases/tag/v2.2.0
  - https://github.com/fabio-rovai/open-ontologies/releases/tag/v3.0.0
publish: true
repo: https://github.com/fabio-rovai/open-ontologies
license: MIT
stars: 3604
verdict: 把本体变更做成类似 Terraform + 形式化证明的发布门禁，值得已将本体规则接入自动决策或写回动作的团队重点参考
---

# Open Ontologies

[Open Ontologies](https://github.com/fabio-rovai/open-ontologies) 是一个面向生产环境的本体变更治理引擎（Rust 核心，结合 Lean 4 / Isabelle 形式化证明），核心定位类似「本体领域的 Terraform + 形式化校验」：支持对本体变更做 plan、apply、回滚，并在上线前输出爆炸半径报告以及可供审计复核的机器证明。

许可证为 MIT，星标 3,604（统计截至 2026-12-28）。

## 开源范围

主体以 MIT 协议开源（Rust），支持 OWL 2 / SHACL 校验、SPARQL、漂移检测与 MCP 接入。

## 核心机制

- **保守性检查（conservativity check）**：在引入新规则前，先校验它是否会推导出原本不成立的隐性结论或引发规则冲突，补齐「单元测试只能测到提前想到的用例、测不到跨规则联动事故」的盲区。
- **变更计划、爆炸半径与可复核证明**：上线前先输出受影响范围与形式化证明，避免本体规则改动直接污染下游自动决策或写回动作。
- **上游标准本体完整性校验（v2.2.0，2026-12-20）**：`onto_marketplace` 新增对 [ohi.dev](https://ohi.dev) 版本化本体的检索与安装（如 `w3c/prov-o@2013`），并在加载前强制校验哈希指纹，防止上游标准本体静默改动导致下游 AI 智能体行为漂移。
- **解释“为什么”（v3.0.0，2026-12-27）**：`onto_justify` 支持 OWL-DL，能给出导致某个类不可满足、某条子类关系成立、某个个体属于某类型、或整个本体不一致的最小公理集合；新增的诊断区分哪些不可满足的类是“根”、哪些只是被根连累，先修根即可。预算用完时，不会把结果当成“是”或“否”。发布说明称，在 300 个随机本体上与 HermiT 推理机对照，HermiT 确认了返回的解释。另一项新功能从文档抽取事实：只有原句确实在文档里、值也出现在那一句里，事实才保留，并连同原句存储；`conflicts` 命令列出不同文档之间的矛盾及两边出处。

## 和相邻项目的差别

- 对照 [[Ontographia]]：Ontographia 解决的是「运行时把 LLM 输出约束为 Intent JSON 再确定性编译成图查询」；Open Ontologies 解决的是「本体模型本身上线前的变更治理、冲突证明与版本防漂移」。
- 对照 [[Unity-Catalog]] 等偏数据目录/上下文层的语义工具：后者偏重资产发现与统一口径，Open Ontologies 把重心放在 Ontology as Code 的逻辑一致性与变更门禁。
- 形式化验证进入 agent 工具链的同类趋势见 [[形式化验证Skills]]。

品类对照见 [[本体与语义层工具对照]]，概念见 [[操作本体]]，入口见 [[indexes/企业知识与本体]]、[[indexes/开源项目]]。
