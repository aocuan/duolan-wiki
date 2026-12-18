---
title: OpenCode
type: 项目卡
tags:
  - 开源项目
  - Agent工程
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/anomalyco/opencode
  - https://opencode.ai/changelog/v2.6.0
publish: true
repo: https://github.com/anomalyco/opencode
license: MIT
stars: 233964
verdict: 头部开源 AI 编码客户端；v2.6.0 放弃 Electron 转向 Rust + Rune 原生架构，并把多层 Subagent 和轻量脚本插件做成标配
---

# OpenCode

[OpenCode](https://github.com/anomalyco/opencode) 是开源 AI 编码 agent 与桌面/终端客户端（MIT 许可，星标 233,964，截至 2026-12-18）。

## 2026-12-17：v2.6.0 放弃 Electron，转向 Rust + Rune

[v2.6.0 更新日志](https://opencode.ai/changelog/v2.6.0) 标志着客户端底层的彻底重构，也折射出重度编码 agent 客户端的几个趋势：

- **脱离 Electron**：移除 Electron，改用基于 Rust 的 Rune 框架统一构建原生桌面端与 Web 端，启动不再拉起 Chromium。官方称 Windows 下内存占用可低至约 40 MB CPU / 90 MB GPU，安装包体积缩小最高 40%，性能最高提升 100 倍。
- **零构建 GUI 插件**：引入实验性 Psychoscript GUI 插件系统，用纯 JavaScript（`.js` + `plugin.toml`）扩展桌面界面并支持热重载（`--plugin-hot`），复用内置浏览器、终端和审阅插件的同一套契约。
- **多层 Subagent 编排**：默认支持两层嵌套 Subagent，且本地会话可直接创建与通信，多层级派活成为编码客户端标配。
- **自动压缩对齐厂商默认策略**：自动上下文压缩阈值主动对齐模型厂商官方默认策略（例如 1M 上下文 Claude 在约 367k token 触发压缩而非撑到 850k），减少长会话后期的推理变慢与成本失控。压缩机制可对照 [[OpenClaw]]、[[事件日志即记忆]]。

## 判断

重度 AI 编程客户端正在走出 Electron 的内存与启动开销，向「Rust 原生 GUI + 轻量脚本插件 + 多层 Subagent + 精细压缩策略」演进。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
