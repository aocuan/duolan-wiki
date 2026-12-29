---
title: Paseo
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/getpaseo/paseo
  - https://paseo.sh
  - https://github.com/getpaseo/paseo/releases/tags/v0.23.0
publish: true
repo: https://github.com/getpaseo/paseo
license: Apache-2.0
stars: 29118
verdict: 和 Lody 最接近的 ACP 会话控制面之一；许可证以仓库 LICENSE 为准，目前按 Apache-2.0 理解
---

# Paseo

[Paseo](https://github.com/getpaseo/paseo) 用来从桌面和手机编排多个编码 agent。官网是 [paseo.sh](https://paseo.sh)。星标 29,118，统计截至 2026-12-29。LICENSE 写明：除第三方组件外，按 Apache-2.0 授权。

## 开源范围

它走 ACP 这一路，把已有编码 agent 收到统一控制面里。和 [[Lody]] 经常被放在一起比：都是会话控制面，开源边界和同步是否依赖官方云要各看各的文档。

品类见 [[Personal-Agent品类对照]]，协议背景见 [[ACP]]。入口：[[indexes/开源项目]]。

## 2026-12-28：v0.23.0 增加实验性多人共享

[v0.23.0](https://github.com/getpaseo/paseo/releases/tags/v0.23.0) 增加了实验性的多人主机：可以通过邀请链接把一个 daemon 分享给团队，分为 owner 和 collaborator 两种角色，并能看到每条提示是谁发出的。同一版本还推出了基于 [[GPUI]] 的实验性原生桌面端，目前支持 macOS（Apple Silicon）和 Linux，Electron 桌面端继续保留；daemon 状态改存 SQLite，大型聊天按页加载。

这使得 Paseo 从个人编排多个编码 agent 的工具，开始进入团队共享的会话控制面，可与 [[Lody]] 和 [[AI-Native组织对照]] 对照。
