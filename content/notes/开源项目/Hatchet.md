---
title: Hatchet
type: 项目卡
tags:
  - 开源项目
  - 工作流
  - 长任务
  - Agent基础设施
date: 2027-01-02
updated: 2027-01-02
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/hatchet-dev/hatchet
  - https://hatchet.run
publish: true
repo: https://github.com/hatchet-dev/hatchet
license: MIT
stars: 9196
verdict: 以 Postgres 为持久层的后台任务、AI agent 与持久化工作流编排引擎，自建 agent 平台跑长流程或批量任务时可与 Temporal 对照评估
---

# Hatchet

[Hatchet](https://github.com/hatchet-dev/hatchet) 是用 Go 编写的任务与工作流编排引擎，面向后台任务、AI agent 和持久化工作流，提供排队、自动重试、故障恢复、实时监控、告警和日志。许可证 MIT，星标 9,196（截至 2027-01-02）。

## 开源范围

- 可以自托管，也可以使用托管服务 Hatchet Cloud。应用可以用 Python、TypeScript、Go 和 Ruby 编写。
- 任务运行时和可观测系统都以 Postgres 作为持久层，项目方认为这让自托管比较简单。
- 支持定时任务、事件和 Webhook 触发、DAG、持久化等待与恢复，以及优先级、限流、并发控制和 worker 路由。默认支持多租户、用户和角色，并通过 OpenTelemetry、Prometheus 暴露监控数据。
- README 把自动扩缩容、多区域部署、SSO 等列为 Hatchet Cloud 的功能。

## 和相邻项目的差别

以下对照是 Hatchet 自己在 README 中给出的：

- **Temporal、DBOS**：Hatchet 称其持久化任务可以直接替代这两类平台的工作流，同时还能兼作通用队列和 DAG 编排器。
- **Celery、BullMQ**：传统任务队列偏向吞吐量。Hatchet 在设定的保留期内保存执行历史，便于监控、调试和恢复，代价是资源消耗更高。
- **Airflow、Prefect、Dagster**：这类平台主要面向数据工程师，现成的数据连接器更多；Hatchet 更适合嵌入应用、由开发者自己写集成。

对照 [[DeerFlow]]：DeerFlow 是带记忆、沙箱和子 agent 的长任务 agent 运行框架；Hatchet 位于更底层，负责任务调度和可靠执行。

## 判断

agent 跑长任务时，需要可靠的队列、重试和状态持久化。自建 agent 平台、需要跑长流程或批量任务的团队，可以把它和 Temporal 对照评估。看重正确性和可观测性时更合适；只需要极高吞吐的简单队列时，要权衡持久化带来的开销。它是基础设施而不是应用，长期价值不取决于一时的星数。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
