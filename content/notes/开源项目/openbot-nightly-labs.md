---
title: openbot（nightly-labs）
type: 项目卡
tags:
  - 开源项目
  - 多agent
date: 2026-12-09
updated: 2026-12-09
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/nightly-labs/openbot
publish: true
repo: https://github.com/nightly-labs/openbot
license: PolyForm-Noncommercial-1.0.0
stars: 15812
verdict: 本地桌面上同时跑多个编码 agent 的工作台，增长快；许可证是非商业源码可见，不是 OSI 开源，商用前先看清
---

# openbot（nightly-labs）

[nightly-labs/openbot](https://github.com/nightly-labs/openbot) 是一个本地优先的桌面工作台，用来同时运行 Codex、Claude、Grok 等 agent，把它们当成「常驻 AI 同事」：每个 agent 有独立工作区、任务队列、文件共享和浏览器控制，agent 之间也能协作。星标 15,812，截至 2026-12-09（太平洋时间），2026-12 首次进入 GitHub 月榜。

注意：它和 [[OpenBot]]（CopilotKit/OpenBot，MIT，可自托管的「每 bot 一台电脑」）同名但不是一个项目。

## 开源范围

仓库许可证是 PolyForm Noncommercial 1.0.0（GitHub 显示为「Other」）：源码可见、可非商业使用，商用要另谈。选型时按「源码可见」而不是「开源」看待。

## 和相邻项目的差别

- 对照 [[t3code]]：t3code 偏远程操控编码 agent；openbot 偏本地多 agent 并行和 agent 身份常驻。
- 对照 [[OpenWorker]]：OpenWorker 是桌面 agent 加 harness SDK；openbot 的差异点在「持久 agent 身份 + 任务队列 + agent 间协作」。

「多 agent 桌面工作台」已经是一个稳定品类，值得继续看它们怎么处理权限审批、共享状态和多人协作。品类见 [[Agent电脑与沙箱层]]。入口：[[indexes/开源项目]]。
