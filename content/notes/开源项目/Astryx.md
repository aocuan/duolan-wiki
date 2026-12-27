---
title: "Astryx"
type: 项目卡
tags:
  - 开源项目
  - 设计系统
  - 前端
  - Agent
date: 2026-12-27
updated: 2026-12-27
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/meta/astryx
  - https://astryx.atmeta.com
publish: true
repo: https://github.com/meta/astryx
license: MIT
stars: "37,886（截至 2026-12-27）"
verdict: Meta 开源、明确面向人和 coding agent 共用的 React 设计系统，是「agent 生成前端」方向里少有的组件实现层，值得跟踪
---

# Astryx

[meta/astryx](https://github.com/meta/astryx)（TypeScript，MIT，星标 37,886，截至 2026-12-27）是一套完全可定制、同时面向人和与人协作的 agent 的开源设计系统。README 称它在 Meta 内部发展了八年，支撑 13,000 多个应用。目前处于 Beta，基于 React 19+ 和 StyleX。2026-12-27 进入 GitHub 日榜。

## 开源范围

- 150 多个可访问组件、品牌级主题、深色模式、可直接使用的模板和 CLI，作为一个整体发布。使用方直接引入预编译 CSS 和带类型的 React 组件，不需要构建插件。
- **开放内部结构**：组件可以在任意层级组合；需要更深定制时，可以用 swizzle 把组件完整源码导出到项目里自行维护。
- **不绑定样式方案**：内部用 StyleX 写样式，使用方可以用 `className` 配合 Tailwind、CSS Modules 或普通 CSS 覆盖；主题就是一组 CSS 自定义属性覆盖。
- **面向 agent 的入口**：CLI 的 `init` 会把 Astryx 使用指南写进项目的 `AGENTS.md` / `CLAUDE.md`，让人和 coding agent 按同一份参考来写界面。

## 和相邻项目的差别

- 对照 [[OpenUI]]：OpenUI 定义的是模型流式输出结构化界面的生成式 UI 协议；Astryx 提供的是 agent 可以直接调用的组件实现。
- 近一个月「让 agent 写出好看界面」的热门项目多是 DESIGN.md 合集或设计 skill 包（见 [[前端设计Skills怎么串]]）；Astryx 处在中间，是带组件实现的设计系统，并主动把用法说明交给 agent。这和 [[面向Agent的组件文档]] 的思路一致。

## 判断

值得长期关注，看它能否成为 agent 生成 React 前端时的默认组件底座。目前仍是 Beta，API 可能变化。

品类见 [[indexes/开源项目]]。
