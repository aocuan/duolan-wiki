---
title: Harness²
type: 项目卡
tags:
  - 开源项目
  - Agent工程
  - Harness
date: 2026-12-21
updated: 2026-12-21
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/google-research/harness2
  - https://arxiv.org/abs/2610.14224
publish: true
repo: https://github.com/google-research/harness2
license: Apache-2.0
stars: 31104
verdict: 把 Agent Harness 本身做成可自动递归演化的对象，适合做 Agent 平台架构时长期跟踪
---

# Harness²

[Harness²](https://github.com/google-research/harness2)（对应论文 *Harness^2: Recursive Agent Harnessing for an Open World*，[arXiv:2610.14224](https://arxiv.org/abs/2610.14224)）是 Google Research 开源的即插即用「递归式 Agent Harness」优化框架。它的核心关注点不是微调模型权重，而是自动优化围绕模型运行的整套外围系统（提示词、工具、记忆、技能与编排）。

许可证为 Apache-2.0，星标 31,104（统计截至 2026-12-21）。

## 开源范围

框架代码以 Apache-2.0 开源（Python），支持并行与串行递归优化，已适配 [[OpenCode]] 和 Codex 执行器。

## 核心机制

框架把 [[Harness]] 优化拆成两层递归：

- **任务级递归**：在没有标注答案的开放场景下，通过 Propose–Probe–Compose 对比同一任务的不同执行轨迹，自动提出 harness 修改、验证效果并合并改进。
- **跨任务级递归**：把每个任务沉淀下来的有效修改和有证据支撑的经验写回持久化的改进层，用来指导后续新任务的 harness 演化。

## 和相邻项目的差别

- 对照手工维护的提示词 / [[Skills]] 包或单一上下文压缩插件（如 [[context-mode]]）：Harness² 把「外围工位本身」变成自动迭代的一等对象，而不只是静态配置。
- 对照 [[FreeHand]]、[[MiniMax-Code]] 等极简或固定结构的执行器：Harness² 定位在执行器之上的递归优化层，可挂载到现有编码 agent 上运行。

相关概念见 [[Harness]]，入口见 [[indexes/开源项目]]、[[indexes/Agent工程]]。
