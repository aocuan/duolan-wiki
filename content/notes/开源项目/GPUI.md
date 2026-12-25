---
title: GPUI
type: 项目卡
tags:
  - 开源项目
  - Rust
  - UI框架
date: 2026-12-19
updated: 2026-12-25
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/zed-industries/gpui
  - https://gpui.rs/
publish: true
repo: https://github.com/zed-industries/gpui
license: Apache-2.0
stars: 7796
verdict: Zed 团队独立开源的 Rust GPU 加速跨平台 UI 框架，已开始跑出独立桌面应用生态，但仍处 pre-1.0 阶段
---

# GPUI

[GPUI](https://github.com/zed-industries/gpui) 是 Zed 编辑器团队从核心工程中独立开源的 Rust GPU 加速 UI 框架（Apache-2.0 许可，星标 7,796，截至 2026-12-19），结合即时模式（immediate mode）与保留模式（retained mode），支持 macOS、Windows、Linux、FreeBSD 及 WebAssembly（iOS 为实验性支持）。

## 开源范围与技术特征

- **直接调用平台图形 API**：底层直连 Metal、DirectX 11、wgpu 与 WebAssembly，面向 120fps 原生渲染；布局采用 Flexbox，样式以类似 Tailwind 的 Rust 方法链书写，无 Virtual DOM，通过更新 Rust 结构体并调用 `cx.notify()` 触发重绘。
- **成熟度边界**：明确处于 pre-1.0 阶段，随 Zed 和 Delta 演进会有破坏性 API 变更；不承诺最低 Rust 版本（MSRV），跟踪最新稳定版（多线程 Web 构建需 nightly Rust）。

## 和相邻项目的差别

- 对照 Electron / Tauri 等 Web 技术栈桌面方案：GPUI 瞄准原生低延迟、高帧率与低内存占用的桌面客户端场景。近期生态已开始跑出独立项目（如基于 GPUI 的 Windows 任务管理器 Argus、本地 AI 会议记录软件 [[Anarlog]]），可与 [[OpenCode]]（v2.6.0 放弃 Electron 转向 Rust 原生架构）对照观察原生桌面客户端的回潮趋势。

入口：[[indexes/开源项目]]。

## 2026-12-25 补充：与 Rune 的对照

同类 Rust GPU 原生 UI 框架 [[Rune]]（MIT，仍处 pre-release）把 headless 无头渲染、元素树导出与脚本化交互直接做到框架底层，方便 coding agent 在不拉起桌面会话的情况下闭环自检 UI，同时覆盖移动端与 Web。
