---
title: BUADive
type: 项目卡
tags:
  - 开源项目
  - 个人Agent
  - Computer-Use
date: 2026-12-31
updated: 2026-12-31
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/AliSharjeell/BUADive
publish: true
repo: https://github.com/AliSharjeell/BUADive
license: MIT
stars: 1326
verdict: 跨平台 Rust 实时语音桌面操作 Agent，主打可打断执行与复用现有 CLI 订阅，目前处于建仓早期，长期稳定性待观察
---

# BUADive

[BUADive](https://github.com/AliSharjeell/BUADive) 是用 Rust 编写的开源跨平台（Windows / macOS / Linux）实时语音 Computer Use Agent。许可证为 MIT，2026-12-25 建仓，星标 1,326，统计截至 2026-12-31。

核心卖点是把「语音流输入 + 桌面操作」做成可打断闭环：用户按快捷键口述指令时，话还没说完即可开始执行前半段动作，任务中途也能直接口头改口转向，或按 `Esc` 立即中止，不再是发完指令干等或取消重来的遥控模式。

## 开源范围

项目在 MIT 协议下完全开源，不绑定自家闭源云，也不收额外订阅费或按次费用。语音识别与本机桌面快捷操作直接跑在本地电脑上；模型层支持复用本机已登录的 Codex、Claude Code、Antigravity、Cursor、OpenCode、Grok、Kiro、Pi 等 CLI 订阅，或自带 OpenAI / Anthropic / Gemini API Key（对应厂商的用量与计费规则仍由用户自行承担）。

## 和相邻项目的差别

- 对照 [[Bungee]]：Bungee 侧重在桌面操作前记录状态以便撤销；BUADive 侧重流式语音输入与中途可打断的实时桌面控制。
- 对照 [[Lusor]]：Lusor 面向真实手机与云端手机上的 App 操作；BUADive 面向桌面三端（Windows / macOS / Linux）。
- 对照闭源云方案：优势在跨平台、零附加订阅费与本地可控，但建仓时间很短、处于快速迭代期，桌面操作的长期稳定性和安全边界仍需继续观察。

品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
