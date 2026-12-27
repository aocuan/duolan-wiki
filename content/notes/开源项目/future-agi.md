---
title: "future-agi"
type: 项目卡
tags:
  - 开源项目
  - LLM评测
  - 可观测性
  - Agent
date: 2026-12-27
updated: 2026-12-27
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/future-agi/future-agi
publish: true
repo: https://github.com/future-agi/future-agi
license: Apache-2.0（核心；ee/ 目录为企业许可）
stars: "6,555（截至 2026-12-27）"
verdict: 把追踪、评测、仿真、网关和护栏打包进一套可自托管平台的样本，值得观察；注意部分功能要企业许可，自托管默认上报部署遥测
---

# future-agi

[future-agi/future-agi](https://github.com/future-agi/future-agi)（Python，星标 6,555，截至 2026-12-27）自称「让 agent 自我改进的基础设施」：把 agent 的追踪、评测和仿真结果用来改进 agent 本身。仓库 2026-04 创建，2026-12-27 首次进入 GitHub 日榜。

## 开源范围

- **功能面**：链路追踪（每次 LLM 调用、工具调用和 agent 步骤，含输入输出、token、成本和延迟）、评测、仿真测试、数据集、网关和护栏。追踪基于 OpenTelemetry，提供 50 多个框架的现成埋点；网关兼容 OpenAI API；存储用 Postgres 和 ClickHouse。
- **许可不是全部 Apache-2.0**：README 写明核心是 Apache-2.0，名为 `ee/` 的目录适用 Future AGI Enterprise License。自托管时 Error Feed、Insights、Instant eval、Turing 与 Protect 模型等需要包含对应功能的企业许可密钥。
- **部署遥测默认开启**：自托管安装默认会注册并上报用量统计，注册信息包含安装的所有者、管理员和员工账号的邮箱及邮箱域名；README 称不会发送追踪、提示词、回答、数据集或 API 密钥。可以关闭遥测，完全不外连则需要屏蔽对应域名。

## 和相邻项目的差别

- 多数开源工具只做其中一块（只做 tracing，或只做 eval）。它把「上线前测、上线后看、拦截出错」放进同一套系统，并额外打包了仿真测试和网关/护栏。
- 功能和 Langfuse、Arize Phoenix 一类的 LLM 可观测与评测工具有重叠。

## 判断

一体化是卖点，也是风险：功能面越宽，越依赖社区持续维护每一块。选型时要先确认需要的功能是否在 Apache-2.0 核心里，以及能否接受默认开启的部署遥测。

品类见 [[indexes/开源项目]]。
