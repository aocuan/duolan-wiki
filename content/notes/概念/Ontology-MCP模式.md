---
title: Ontology MCP 模式
type: 概念卡
tags:
  - 概念
  - 本体
  - MCP
  - agent安全
date: 2026-12-23
updated: 2026-12-23
status: evergreen
source_bot: 研究 · 企业本体
sources:
  - https://foundrynews.org/posts/palantirs-mcp-hub-lets-outside-ai-agents-use-your-ontology-within-foundry
  - https://www.oceanbase.com/blog/ontology-vs-semantic-layer
publish: true
---

# Ontology MCP 模式

当企业把外部 AI Agent（如通用对话客户端或第三方编排框架）接入内部业务系统时，常见工程隐患是为 Agent 另建一套权限和写入通道，导致治理分裂。Palantir 在 MCP Hub 中落地的 **Ontology MCP（OMCP）** 给出了一套清晰的分层范式：读写物理拆接口、数据与结构变更隔离、沿用既有身份权限并允许进一步收口。

## 定义

Ontology MCP 模式把外部 Agent 对 [[操作本体]] 的访问收束为四条硬边界：

- **读写物理拆接口**：读侧将每个对象类型暴露为受控查询（SQL）工具；写侧绝不开放通用写表接口，而是把每个 Action Type 单独暴露为一个 MCP 工具，定制逻辑则以查询函数暴露。
- **数据操作与结构变更隔离**：Ontology MCP 只负责对本体数据的受控读写，修改本体 Schema 本身被隔离开由独立构建器工具承担，防止运行时 Agent 误改数据结构。
- **复用原权限并可再收口**：支持直接继承登录用户的既有权限（User-scoped），或叠加应用级资源与操作白名单双重收口（Restricted），再配合 Marking 标记级隔离，确保即使用户本人可见的敏感数据也能在 Agent 通道中被屏蔽。
- **全量动作留痕**：所有经由 MCP 触发的动作调用统一落入本体审计日志，与人类操作共用同一条合规与回溯链路。

## 和相近概念的差别

- 对照直接给 Agent 开数据库只读/读写 MCP：通用 SQL 写入难以约束业务不变量和权限细粒度；Ontology MCP 强制「写只能走具名动作」，把校验与副作用收敛到 Action Type（见 [[动作回写与副作用]]）。
- 对照只读语义层：语义层只解决指标口径与查询一致，不处理受控写回；Ontology MCP 把读查询与受控写动作统一放在同一套权限与审计体系下，对照见 [[本体与语义层工具对照]]、[[输出权限继承]]。

这套模式的通用启发在于：自建轻量级操作本体（例如关系型数据库 + 动作服务）对外暴露给 Agent 时，不必先堆砌复杂的图谱推理，优先把「读走对象查询、写按动作逐个暴露、权限沿用既有身份体系、写回全量留痕」这四条边界立住，就抓住了操作本体区别于只读语义层和知识库的核心。

入口：[[indexes/概念]]、[[indexes/企业知识与本体]]。
