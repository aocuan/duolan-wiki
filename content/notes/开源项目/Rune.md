---
title: "Rune"
type: 项目卡
tags:
  - 开源项目
  - Rust
  - UI框架
  - Agent工程
date: 2026-12-25
updated: 2026-12-25
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/anomalyco/rune
publish: true
repo: https://github.com/anomalyco/rune
license: MIT
stars: 14506
verdict: 自带无头 Agent 渲染与交互自检能力的 Rust 跨平台 GPU 原生 UI 框架，对 AI 辅助开发原生客户端具长期跟踪价值；当前仍处 pre-release
---

# Rune

[anomalyco/rune](https://github.com/anomalyco/rune) 是用 Rust 编写的跨平台原生 GPU 渲染 UI 框架（MIT 许可，星标 14,506，截至 2026-12-25），目标覆盖 macOS、Windows、Linux、iOS、Android 与 Web。框架内置自研渲染器、文本排版、布局引擎与弹簧动效，不依赖上游 vendored crates。

## 最值得关注的设计：面向 Coding Agent 的无头自检

Rune 把「对 coding agent 友好」做进了框架底层：任意 Rune 应用都支持 **headless 无头运行**，agent 可以直接把界面渲染成 PNG、导出元素树并用脚本驱动交互输入，从而在不拉起桌面会话的情况下闭环自检 UI 改动。

## 开源范围与成熟度

全部框架代码以 MIT 许可开源。项目目前仍处于 **pre-release** 阶段，API 变动频率较高，官方建议按 `dev` 分支固定 commit `rev` 依赖，尚不宜当作稳定生产 UI 底座直接全面押注。

## 和相邻项目的差别

- 对照 [[GPUI]]：两者都是面向高性能原生客户端的 Rust GPU UI 框架（[[OpenCode]] v2.6.0 也已转向 Rust + Rune 原生架构）。相比偏桌面编辑器出身的 GPUI，Rune 明显针对 AI 辅助开发工作流补齐了内置无头视觉验证能力，并把移动端与 Web 纳入同一渲染栈。

相关主题见 [[GPUI]]、[[OpenCode]]、[[UI打磨工作流]]、[[indexes/开源项目]]。
