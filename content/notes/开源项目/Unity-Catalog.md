---
title: Unity Catalog
type: 项目卡
tags:
  - 开源项目
  - 本体
  - 数据治理
  - MCP
date: 2026-12-19
updated: 2026-12-19
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/unitycatalog/unitycatalog
  - https://unitycatalog.io/
publish: true
repo: https://github.com/unitycatalog/unitycatalog
license: Apache-2.0
stars: 4079
verdict: Linux 基金会 LF AI & Data 旗下的开源多模态数据与 AI 资产目录，正通过 Unity Ontology 原型把数据治理延伸为带权限与 MCP 的 Agent 上下文层
---

# Unity Catalog

[Unity Catalog](https://github.com/unitycatalog/unitycatalog) 是 Linux 基金会 LF AI & Data 旗下的沙箱项目（Apache-2.0 许可，星标 4,079，截至 2026-12-19），提供开源、多模态的数据与 AI 资产治理目录，用统一接口治理和审计结构化表、非结构化文件、函数、AI 模型与 agent 资产。

## 开源范围与核心能力

- **开放规范与实现**：开源 OpenAPI 规范与参考实现，兼容 Delta Lake、Apache Iceberg（含 REST Catalog API）、Apache Hudi（通过 UniForm）以及 Apache Hive Metastore API。
- **Unity Ontology 原型（1.0 路线）**：在 `ontology` 分支中引入面向 AI Agent 与人类协作的受治理上下文层，整合业务定义（Pages）、同步的外部知识片段（Snippets）、业务域（Domains）、RDF/OWL 语义互通，以及内置 MCP 端点。

## 和相邻项目的差别

- 对照传统元数据目录：Unity Catalog 正尝试把「数据资产权限治理 + 企业本体语义 + Agent 上下文 MCP 访问」合入同一开源底座。
- 对照 [[操作本体]] 与 [[auto-ontology]]：Unity Ontology 仍主要落在「读侧受治理上下文层」（详见 [[本体与语义层工具对照]]），与强调「带校验和审计的命名动作写回」的操作本体有明确边界。

入口：[[indexes/开源项目]]、[[indexes/企业知识与本体]]。
