---
title: Ladybird
type: 项目卡
tags:
  - 开源项目
  - 浏览器引擎
date: 2026-12-31
updated: 2026-12-31
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/LadybirdBrowser/ladybird
  - https://ladybird.org/posts/windows-alpha/
  - https://news.ycombinator.com/item?id=51120999
publish: true
repo: https://github.com/LadybirdBrowser/ladybird
license: BSD-2-Clause
stars: 73152
verdict: 从零构建的独立开源 Web 浏览器引擎，补齐原生 Windows Alpha 后覆盖三大桌面平台；目前仍处早期 Alpha，适合作为独立引擎生态风向标持续跟踪
---

# Ladybird

[Ladybird](https://github.com/LadybirdBrowser/ladybird) 是从零编写的独立开源 Web 浏览器，不基于 Chromium、Gecko 或 WebKit。许可证为 BSD-2-Clause，主仓库语言以 Rust 为主，星标 73,152，统计截至 2026-12-31。

## 开源范围

浏览器本体与独立渲染/网络引擎源码均在 BSD-2-Clause 下开源，官网为 [ladybird.org](https://ladybird.org)，由赞助与捐赠支持全职开发。官方明确说明当前仍处 Alpha 阶段，不做安全承诺，暂不适合替代主力浏览器。

## 2026-12-30：原生 Windows Alpha（2026.53.0）

2026-12-30，项目发布原生 Windows Alpha 版本（[2026.53.0](https://ladybird.org/posts/windows-alpha/)，目前支持 x64），将平台支持从 macOS / Linux 扩展至三大主流桌面系统：

- **原生实现**：与 macOS / Linux 共用同一套独立引擎，在 Windows 上采用 Direct3D 渲染、GPU 视频解码，并在沙盒中运行网页内容。
- **系统集成**：接入 Windows 原生拼写检查与媒体控制，内置自动更新、站内损坏反馈与崩溃报告。该移植原本排在较后阶段，因社区需求强烈而提前落地。

## 判断

过去十年 Web 引擎高度收敛于 Blink / Chromium，前端兼容性与 Web 标准实践几乎由单一内核主导。Ladybird 补齐原生 Windows 端后，首次具备在三大桌面系统上接受广泛前端实测与社区贡献的条件，值得作为独立 Web 引擎生态的长期风向标持续观察。

入口：[[indexes/开源项目]]。
