---
title: OpenWorker
type: 项目卡
tags:
  - 开源项目
  - agent电脑
  - harness
date: 2026-12-04
updated: 2026-12-04
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/andrewyng/openworker
  - https://openworker.com
publish: true
repo: https://github.com/andrewyng/openworker
license: MIT
stars: 20485
verdict: 桌面 agent 产品和底层 harness 一起开源，适合当「本地优先 AI 同事」的参考架构；热度有名人效应，SDK 是否被二次开发还要再看几周
---

# OpenWorker

[OpenWorker](https://github.com/andrewyng/openworker) 是 andrewyng 账号下开源的项目，分两部分：一个桌面应用，在本机上做调研、写文档、审代码、跨现有工具执行任务；一个 Harness SDK，用来搭自己的桌面或网页 agent 应用。许可证 MIT，星标 20485，截至 2026-12-04（太平洋时间）；2026-12-04 上了 GitHub 日榜。

## 能做什么

- 模型可以接云端，也可以通过 Ollama 等兼容服务跑本地模型。
- 可以给 agent 设权限，指定哪些动作必须人工批准；部分命令可放进 NVIDIA OpenShell 或平台沙箱里执行，动作有记录可查。
- 通过 MCP 接 GitHub、Slack、邮件、日历等工具；在 Slack 里 @ 它，任务在你的桌面上跑，结果回到原线程。
- 支持定时任务（晨报、周报），并保留执行记录供复查。

## 开源范围

桌面应用（macOS、Windows，开放测试中）和 Harness SDK 都在仓库里。SDK 提供 TypeScript 包（`@openworkerai/harness-sdk`），也可以直接嵌入 Rust 引擎，负责 agent 循环、工具调用、审批、流式输出和持久会话，可以逐步加子 agent、团队和沙箱。

## 和相邻项目的差别

- 对照 [[OpenMausBot]]：都是「agent 在你自己的机器上干活」，OpenWorker 多了一层可单独拿来用的 harness SDK。
- 对照 [[t3code]]：t3code 偏远程操控编码 agent，OpenWorker 面向日常办公任务，并把审批和权限当作卖点。
- 和团队级的 [[QM]] 不同，OpenWorker 以个人桌面为中心，Slack 只是派活入口。

品类见 [[Personal-Agent品类对照]]、[[Agent电脑与沙箱层]]，什么是 harness 见 [[Harness]]。入口：[[indexes/开源项目]]。
