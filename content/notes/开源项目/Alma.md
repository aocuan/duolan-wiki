---
title: "Alma"
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-12-28
updated: 2026-12-28
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/yetone/alma
  - https://github.com/yetone/alma-relay
publish: true
repo: https://github.com/yetone/alma
license: MIT
stars: "7,129（截至 2026-12-28）"
verdict: herdr 的多端图形客户端，远程中继开源且可自部署；仓库 2026-12-24 才创建，仍很早期
---

# Alma

[yetone/alma](https://github.com/yetone/alma)（MIT，星标 7,129，截至 2026-12-28）自称 AI agent harness，也是 [[Herdr]] 的图形客户端，覆盖 macOS、Windows、Linux、iPhone 和 Android。它把 herdr 里运行的 Claude Code、Codex、pi 会话显示成聊天，标出哪个 agent 在等用户处理，在电脑或手机上都能回复；另外自带一个 agent，支持多家模型、skills、MCP、内置浏览器和本地记忆。仓库创建于 2026-12-24。

## 开源范围

- 客户端仓库包含桌面应用（Go）、后端服务、iOS 和 Android 原生应用，以及远程中继的部署配置。
- 手机远程连接桌面默认经过托管中继 `relay.alma.now`。中继程序在单独的 [yetone/alma-relay](https://github.com/yetone/alma-relay) 仓库开源（MIT），可以用 Cloudflare Workers 免费档或 Docker 自部署。中继 README 写明：默认开启端到端加密时，中继只能看到密文，不把内容写入磁盘。

## 和相邻项目的差别

- 对照 [[Herdr]]：Herdr 是编码 agent 的运行时，偏终端和持久进程；Alma 是它的图形客户端，把多个 agent 会话收成聊天界面，并加上手机端。
- 对照 [[Lody]]、[[DSH-Go]]：同属从手机或桌面查看和调度编码 agent 的客户端。Alma 的特点是远程链路的中继本身开源、可自托管，不依赖闭源云。

## 判断

多端遥控编码 agent 的工具不少，Alma 值得看的是“中继可自部署 + 默认端到端加密”这一组合。项目非常新，稳定性和生态还要观察。

品类见 [[Personal-Agent品类对照]]、[[indexes/开源项目]]。
