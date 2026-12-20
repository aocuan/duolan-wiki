---
title: Ontographia
type: 项目卡
tags:
  - 开源项目
  - 本体
  - 图数据库
  - Rust
  - Cypher
date: 2026-12-20
updated: 2026-12-20
status: seedling
source_bot: 研究 · 企业本体
sources:
  - https://github.com/edgesentry/ontographia
  - https://github.com/edgesentry/ontographia/releases/tag/v0.2.0
  - https://edgesentry.github.io/ontographia/
publish: true
repo: https://github.com/edgesentry/ontographia
license: Apache-2.0
stars: 63
verdict: Rust 核心的确定性本体到 Cypher 25 编译器，把 LLM 限制在输出结构化 Intent JSON，仅覆盖读侧查询、不含操作本体写回层
---

# Ontographia

[Ontographia](https://github.com/edgesentry/ontographia)（Apache-2.0 许可，星标 63，截至 2026-12-20）是以 Rust 为核心的开源确定性图查询编译器，提供 Python 与 Go 绑定、`otg` CLI、浏览器 WASM 包，以及实验性的 `ontographia[llm]` 与 `ontographia[mcp]` 扩展。它的核心目标是不让大模型直接手写 Cypher，而是把「本体定义 + 结构化 Intent JSON」确定性地编译为带参数绑定的 Neo4j 2025+ Cypher 25 查询。

## 开源范围与技术特征

- **确定性编译管线**：`Ontology (RDF / OWL / LinkML / OBO) → Canonical Ontology Model (COM) → Intent 校验 → QueryAst → Cypher 25 + $params`。模型只负责产出受模式约束的 Intent，图模式校验、参数绑定和语法生成全部由 Rust 核心确定性完成。
- **v0.2.0 关键更新（2026-12-19）**：
  - LinkML 适配器新增关系属性（relationship properties）支持，同时移除自定义原生 YAML 格式、统一标准化到 LinkML；
  - 把 `QueryAst` 设为在 `ontographia-core` 外部不可伪造，并加入 Kani 有界模型检验（bounded model checking）、Miri CI 与多适配器属性测试（proptest）。

## 和相邻项目的差别

- 对照传统 Text-to-Cypher / Text-to-SQL：把本体前移为查询生成前的硬校验层，减少字段幻觉与查询注入风险，思路与 [[本体与语义层工具对照]] 中 AWS Knoria 的只读 SQL 防火墙同类。
- 对照 [[操作本体]]：Ontographia 目前解决的是**读侧查询的确定性**，不包含业务写回动作、审批流、权限继承与动作审计日志。若要让 Agent 改写业务数据，仍需在其外单独补齐动作层。

入口：[[indexes/开源项目]]、[[indexes/企业知识与本体]]。
