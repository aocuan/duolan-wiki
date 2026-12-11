---
title: MiniMax Code
type: 项目卡
tags:
  - 开源项目
  - 编码agent
  - harness
date: 2026-12-10
updated: 2026-12-10
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/MiniMax-AI/minimax-code
  - https://arxiv.org/abs/2612.13801
publish: true
repo: https://github.com/MiniMax-AI/minimax-code
license: MIT
stars: 3076
verdict: 模型厂商把自家编码 harness 连同运行时、SDK 和 ACP 服务端一起开源，可拆开复用；体量还小，卖点集中在省 token
---

# MiniMax Code

[MiniMax Code](https://github.com/MiniMax-AI/minimax-code)（命令行叫 `mcode`）是 MiniMax 开源的编码 agent harness 和本地运行时。许可证 MIT，星标 3,076（截至 2026-12-10，太平洋时间），2026-12-07 发布 v0.8.5；2026-12 上旬首次出现在 GitHub 日榜。配套[技术报告](https://arxiv.org/abs/2612.13801)，报告里「同一模型换 harness，token 账单差近三倍」的结论记在 [[Harness]]。

## 开源范围

- 一套运行时，几种入口：终端 TUI（`mcode`）、无头 CLI（`mcode exec`，以及做本地 diff 评审的 `mcode exec review`）、TypeScript 和 Python SDK、[[ACP]] 服务端（`mcode acp`，可接 Zed、JetBrains、Neovim 等支持 ACP 的编辑器）。
- 不绑自家模型：可以登录 MiniMax 账号，也可以自带 OpenAI、Anthropic、Gemini 协议的 API key。
- 默认开启「程序化工具调用」：模型在内嵌的 QuickJS WebAssembly 沙箱里写 JavaScript，一次批量调 `read`、`grep`、`web_fetch` 等工具，先在本地过滤大输出，再把精简结果放回上下文；可以用 `--no-ptc` 关掉。
- 按 token 预算触发、对 prompt 缓存友好的自动压缩，压缩时保留可直接复用的命令和已排除的死路。
- 预览中的 Bunny 协调器：一个长期存在的主对话，用 SQLite 记工作状态，可以开并行工作区、派子任务。

## 判断

定位接近 Claude Code、Codex CLI 这类厂商自带的 harness，差别是把运行时和 SDK 一起开源，并附技术报告，方便拿其中一层（比如程序化工具调用或压缩策略）去改自己的 harness。省 token 的数字都来自厂商自测，选型前要在自己的任务上复测。值得跟的是「模型厂商开源自家 harness，再用 ACP 接编辑器」会不会变成常态。

## 和相邻项目的差别

- 对照 [[FreeHand]]：FreeHand 只给模型一个 bash 工具、尽量做薄；MiniMax Code 是功能完整的产品级 harness，省钱靠工具编排和上下文工程。
- 对照 [[Pi]]：Pi 是 agent 循环和统一模型接口的工具箱，很多产品只用其中一层；MiniMax Code 是开箱即用的完整编码 agent，同时也开放 SDK 供嵌入。
- 对照 [[hi-harness]]：hi harness 不造执行器，而是套在现有编码 harness 外面；MiniMax Code 本身就是执行器这一层。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
