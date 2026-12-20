---
title: Anarlog
type: 项目卡
tags:
  - 开源项目
  - Rust
  - GPUI
  - 本地优先
  - 会议纪要
date: 2026-12-20
updated: 2026-12-20
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/fastrepl/anarlog
  - https://anarlog.so
publish: true
repo: https://github.com/fastrepl/anarlog
license: MIT
stars: 11164
verdict: 本地优先的开源 AI 会议记事本，无参会机器人、本地 SQLite + BYOK，基于 Rust + GPUI 原生桌面架构
---

# Anarlog

[Anarlog](https://github.com/fastrepl/anarlog) 是本地优先的开源 AI 会议纪要工具（MIT 许可，星标 11,164，截至 2026-12-20），定位为 Granola 的开源替代品。支持 macOS 15 及以上（`brew install --cask anarlog`），Windows 与 Linux 提供测试版构建。

## 开源范围与技术特征

- **无参会机器人（bot-free）**：直接采集本机设备音频并支持本地转写，不需要往会议里拉入第三方机器人账号，减少隐私与礼仪摩擦。
- **本地存储与自带密钥（BYOK）**：笔记与转写内容全部落在本地 SQLite 数据库，支持自带模型 API Key，在数据可控性与隐私合规上优于纯云端 SaaS 会议助手。
- **Rust + [[GPUI]] 原生客户端**：采用 Rust 与 Zed 开源的 [[GPUI]] 构建原生桌面界面，属于近期 GPUI 桌面生态起势的代表应用之一。

## 和相邻项目的差别

- 对照纯云端会议助手（如 Granola 及常见入会机器人工具）：Anarlog 把音频采集、存储与模型选择权都留在本地设备，适合对会议内容隐私敏感、希望自选模型的个人与团队。
- 对照 Electron 桌面 AI 工具：走 Rust + [[GPUI]] 原生路线，与 [[OpenCode]] 等放弃 Electron 转向 Rust 原生的项目处于同一轮原生桌面客户端回潮。

入口：[[indexes/开源项目]]。
