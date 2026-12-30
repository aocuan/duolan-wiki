---
title: "raea"
type: 项目卡
tags:
  - 开源项目
  - 代码即视频
  - 创作工具
date: 2026-12-30
updated: 2026-12-30
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/shinyobjectz/raea
  - https://github.com/shinyobjectz/raea/blob/main/LICENSE
publish: true
repo: https://github.com/shinyobjectz/raea
license: "FSL-1.1-ALv2（源码可见，非 OSI 开源）"
stars: "8,083（截至 2026-12-30）"
verdict: "让编码 agent 用代码做视频、广告、动效和小游戏的本地引擎；适合观察「代码即媒体」这条链路，许可证要先看清"
---

# raea

[raea](https://github.com/shinyobjectz/raea)（Render Anything）是一个在本机渲染视频、广告、动效和小游戏的引擎，引擎和命令都叫 `raea`。剪辑由用户自己的编码 agent 来做，人只说要改什么。星标 8,083，截至 2026-12-30。

## 它怎么工作

- **场景即代码**：文字、素材、3D 和声音写在同一个场景里，用 Solid 和 Three.js 表达；游戏被当作「没有时长的影片」。
- **agent 通过 skill 学会用它**：安装后附带 skill，Claude Code、Codex 等能执行命令的 agent 就能调用。
- **按台词剪**：raea 能识别谁说了什么，agent 选的是台词而不是时间码，剪辑变化时字幕跟着变。
- **一套剪辑出多个版本**：开头、文案、时长、画幅共享同一份剪辑，改一处所有版本同步；`raea serve` 在浏览器里并排查看各版本，并可以在画面上直接批注让 agent 改。
- 支持 macOS（Apple 芯片）、Linux x86_64 和 Windows，免费、不需要账号。

README 给出的对比是：做 12 条广告 raea 用 36.5 秒，Remotion 约 12 分钟、HyperFrames 约 14 分钟（作者自测，测法见其 benchmark 页）。

## 许可证

采用 Functional Source License 1.1（ALv2 Future License）：源码可见，限制拿它做竞争性商业服务，每个版本两年后转为 Apache-2.0。它不是 OSI 意义上的开源许可证。

## 判断

和 [[Cinetic]]、Remotion、HyperFrames 一样走「agent 写代码 → 代码即媒体」的路线，raea 把范围扩到 3D 和游戏，并强调本地渲染、不绑定特定模型。速度数据是作者自测；商用前要先确认 FSL 的限制是否影响自己的用法。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
