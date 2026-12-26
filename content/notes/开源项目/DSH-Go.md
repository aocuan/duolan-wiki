---
title: "DSH Go"
type: 项目卡
tags:
  - 开源项目
  - Agent客户端
  - 跨平台
  - 多Agent协作
date: 2026-12-26
updated: 2026-12-26
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/ccch1mneyyy/dsh-Go
publish: true
repo: https://github.com/ccch1mneyyy/dsh-Go
license: AGPL-3.0
stars: "78,061（截至 2026-12-26）"
verdict: 值得持续跟踪的多端 Coding Agent 遥控与轻量集群编排样本；注意 AGPL-3.0 传染性许可
---

# DSH Go

[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go)（Flutter / Dart，AGPL-3.0 许可，星标 78,061，截至 2026-12-26）是面向 DeepSeek Harness（DSH）及主流编码 Agent 的社区跨平台客户端，覆盖 Android、iOS、HarmonyOS、Windows、macOS、Linux 六端，既支持在手机本机直接对话运行，也可通过 SSH 远程遥控电脑或服务器上的编码 Agent。

## 核心能力与开源范围

- **多 Agent 统一入口**：同一界面内切换 DSH、Claude Code、Codex、Antigravity、Gemini CLI、[[OpenCode]]、Qwen Code、Goose、[[Pi]] 及自定义 ACP Agent，并通过 Model Channels 一次配置密钥供多个 Agent 共享。
- **Agent Hive 蜂巢协作**：把手机与多台电脑上的 Agent 拉进同一任务板分工或独立思考，并集中审批命令队列。
- **开源范围**：仓库以 AGPL-3.0 协议完整开源客户端代码；包含较多陪伴/桌宠向扩展模块，可在 Simple mode 中隐藏。

## 和相邻项目的差别

- 对照 [[t3code]]：两者共同印证了编码 Agent 从「守在终端前敲命令」向「随时随地从移动端发起、调度、审批多机 Agent」演进的趋势；[[t3code]] 偏极客桌面/终端工作流，DSH Go 则在六端覆盖（含 HarmonyOS）与多 Agent 协作房间上更激进。
- 许可约束：采用 AGPL-3.0，若修改后对外提供网络服务或二次分发，需评估开源义务。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
