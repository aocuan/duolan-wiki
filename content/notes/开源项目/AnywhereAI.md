---
title: AnywhereAI
type: 项目卡
tags:
  - 开源项目
  - 个人助手
  - 知识库
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/Fanzy27/AnywhereAI
publish: true
repo: https://github.com/Fanzy27/AnywhereAI
license: Apache-2.0
stars: 199
verdict: 以纯 Markdown 为唯一数据源、Chief 派活 + Inbox 验收的自托管个人 agent 工作台，尚处早期
---

# AnywhereAI

[AnywhereAI](https://github.com/Fanzy27/AnywhereAI) 是完全自托管的单用户个人 AI 工作台（Apache-2.0，2026-12-05 建仓，星标 199，截至 2026-12-18）。采用 24/7 Server 加多端客户端（macOS/Windows/Linux/Web/iOS/Android）架构，支持在自有 VPS 上一行脚本部署，内置嵌入式 PostgreSQL，无闭源云或强制同步服务。

## 核心设计

- **分级路由与集中验收**：外部邮件、聊天和自定义 HTTP 源先经 Chief 与 Project Bots 路由到多台本机或 SSH 远端机器上的 Claude Code、Codex 等 28+ 编码 agent，完成后统一回到 Inbox 验收交付物。
- **纯 Markdown 为唯一数据源**：日程、待办、项目和笔记都以普通 Markdown 文件保存，PostgreSQL + `pgvector` 仅作搜索与同步索引，避免个人数据锁死在私有数据库里。

## 和相邻项目的差别

- 对照 [[OpenClaw]]：OpenClaw 偏「多聊天渠道统一网关」；AnywhereAI 更偏「Chief 派活 + Inbox 验收 + 可读 Markdown 知识库」的工作台形态。
- 对照 [[Herdr]]：Herdr 专注在多机挂起和调度已有编码 CLI；AnywhereAI 在此之上加了个人收件箱和 Markdown 知识库层。

项目刚建仓不到两周，稳定性与社区活跃度仍需持续观察。品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
