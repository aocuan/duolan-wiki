---
title: Goose
type: 项目卡
tags:
  - 开源项目
  - agent电脑
date: 2026-11-17
updated: 2026-12-18
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/aaif-goose/goose
  - https://goose-docs.ai/
  - https://www.oi-kit.org/showcase/buzz/
publish: true
repo: https://github.com/aaif-goose/goose
license: Apache-2.0
stars: 57829
verdict: 开源的本机编码 agent（桌面、命令行和接口都有），适合当 harness，而不是当团队房间
---

# Goose

[Goose](https://github.com/aaif-goose/goose) 是可扩展的开源 AI agent，能安装、执行、修改和测试，不限于代码补全。文档站是 [goose-docs.ai](https://goose-docs.ai/)。许可证是 Apache-2.0。星标 56,703，统计截至 2026-11-17（太平洋时间）。仓库先前也以 `block/goose` 为人所知，当前主仓是 `aaif-goose/goose`。

## 开源范围

桌面、命令行和接口都在开源范围内，模型自己接。它是本机编码 harness，可以被接进 [[Buzz]] 这类房间，但本身不是团队聊天产品。

## 2026-12：核心能力拆分为开源 SDK `oi-kit`

Goose 团队把核心组件拆成开源 SDK **Open Intelligence Kit（oi-kit）**，让宿主应用通过 [[ACP]] 和插件机制把 Goose 嵌入桌面或团队协作产品（如 [[Buzz]] 1.0 把基于 oi-kit 的 Goose 设为默认内置 harness，并补齐了中途 steer、瘦身版 `goose-acp` 与渐进式工具发现）。

## 和相邻项目的差别

- 对照 [[Maka]]、[[OpenHands]]：同属编码 agent 工作台，Cloud 分层和许可证要各看各的。
- 对照 [[Lody]]：Goose 自己干活；Lody 调度你已经在跑的 CLI。

品类见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
