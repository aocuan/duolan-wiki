---
title: jcode
type: 项目卡
tags:
  - 开源项目
  - Agent工程
  - Harness
  - Rust
date: 2026-12-22
updated: 2026-12-22
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/1jehuang/jcode
  - https://jcode.sh
publish: true
repo: https://github.com/1jehuang/jcode
license: MIT
stars: 23489
verdict: 用 Rust 重写的多编码 Agent 并行运行底座，适合观察编码 Agent 从单会话 CLI 向原生高并发 Harness 演进的方向
---

# jcode

[jcode](https://github.com/1jehuang/jcode) 是用 Rust 编写的高性能编码 agent 运行框架（[[Harness]]），主打重度多 agent 并行开发工作流。它通过共享后台进程同时调度多个编码 agent 并行工作，把终端交互的性能瓶颈从单会话串行转移到多任务并发编排。

许可证为 MIT，星标 23,489（统计截至 2026-12-22）。

## 开源范围

主体代码以 MIT 协议开源（Rust），支持终端 TUI 与 MCP 接入，适配主流大模型（Claude、OpenAI 等）。

## 核心定位

- **原生高并发底座**：相比 TypeScript / Python 编写的编排层，Rust 实现在多会话常驻、低内存占用和终端响应速度上更具工程优势。
- **共享后台多会话**：不是把每个 agent 会话孤立成重型进程，而是由共享后台守护进程统一调度多路编码任务。

## 和相邻项目的差别

- 对照 [[OpenCode]]：两者都在往 Rust 原生性能方向演进；OpenCode 侧重完整开源编码 agent 产品与多层 subagent，jcode 更聚焦多 agent 并行运行的轻量高并发 harness。
- 对照 [[FreeHand]]、[[MiniMax-Code]]：前两者分别代表极简单工具 harness 与厂商完整编码 harness，jcode 的切入点在于重度多 agent 并发调度。

品类见 [[indexes/开源项目]]、[[indexes/Agent工程]]。
