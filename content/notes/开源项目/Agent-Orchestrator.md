---
title: Agent Orchestrator
aliases:
  - agent-orchestrator
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/OrchestratorInc/agent-orchestrator
  - https://orchestrator.inc
  - https://github.com/OrchestratorInc/agent-orchestrator/releases/tag/v0.16.3
  - https://github.com/OrchestratorInc/agent-orchestrator/pull/10732
  - https://github.com/OrchestratorInc/agent-orchestrator/pull/11686
publish: true
repo: https://github.com/OrchestratorInc/agent-orchestrator
license: Apache-2.0
stars: 16283
verdict: 从任务规划到变更合并，监督一队编码 agent；有桌面和移动端，属于调度层而不是房间或网关
---

# Agent Orchestrator

[Agent Orchestrator](https://github.com/OrchestratorInc/agent-orchestrator) 用来规划、运行和监督一批 agent，从任务一直跟到变更合并。支持多种编码 agent，并提供桌面和移动应用。官网是 [orchestrator.inc](https://orchestrator.inc)。许可证是 Apache-2.0。星标 16,283，统计截至 2026-12-29。

它和 [[Herdr]]、[[Multica]] 一样属于调度 / 监督层，不是 [[OpenClaw]] 那种个人网关，也不是 [[Buzz]] 那种房间。入口：[[indexes/开源项目]]。

## 2026-12-29：v0.16.3 下线独立 Bot，统一到 Orchestrator V2

[v0.16.3](https://github.com/OrchestratorInc/agent-orchestrator/releases/tag/v0.16.3)（2026-12-29，北京时间）移除了实验性的独立 Bots，包括其设置、API 和命令行入口。已有 Bot 的对话保留在归档会话中；Bot 本身的数据会被删除，不会自动迁移成项目，需要保留的内容要在升级前另存。官方说明回滚也不能恢复这些 Bot 数据（[PR #10732](https://github.com/OrchestratorInc/agent-orchestrator/pull/10732)）。

之后，每个本地或自托管项目对应一个 Orchestrator V2 协调者，协调者也可以运行在远程机器上。Worker 会报告已完成、受阻或等待中，协调者只负责协调，不直接编辑代码；例行任务可以把完整结果交给协调者。

这个项目选择让长期存在的协调 agent 与项目一一对应，不再维护另一套独立 Bot。[[Lody]] 0.126.0 同期则保留了独立 Bot，并让它带着记忆跨机器迁移。
