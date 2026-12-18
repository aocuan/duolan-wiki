---
title: Cinetic
type: 项目卡
tags:
  - 开源项目
  - Skills
  - 前端
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/Leonxlnx/cinetic
  - https://x.com/LexnLin/status/2133244776971698626
publish: true
repo: https://github.com/Leonxlnx/cinetic
license: MIT
stars: 3086
verdict: 把「品味」类 skill 从静态页面延伸到代码驱动的发布视频与动效，支持 Codex 与 Claude Code
---

# Cinetic

[Cinetic](https://github.com/Leonxlnx/cinetic) 是面向 Codex 和 Claude Code 的动效与代码视频 skill（仓库采用 MIT 许可，星标 3,086，截至 2026-12-18）。2026-12-16 发布的 v3 以 `cinetic-studio` 为核心：给定一段 brief，由编码 agent 产出可播放、可重新构建的代码片子，覆盖发布广告、更新视频、可视化文章、动画 UI 和动态排版。

## 核心做法

- **默认规格与节奏**：brief 未指定时默认 1920×1080、60fps，配音乐与音效；按片型给时长范围（例如单功能演示 16–22 秒、产品发布 22–32 秒）。
- **先看效果再画分镜**：新片子先打开 effects toolbox，再写分镜；硬要求前两秒必须有与主题相关的可见变化，且静音也能看懂。
- **真实产品核对**：涉及真实产品时，要求核对官方文档、真实素材和当前界面，隐私和账号信息不得入镜，艺术化呈现须与真实功能区分。
- **双端分发**：同时提供 Codex plugin 和 Claude Code 版本，可通过 `npx skills add Leonxlnx/cinetic --skill cinetic-studio` 安装。

## 判断与定位

「品味」类 skill 正在从静态网页设计向动效与代码视频扩展，与 Remotion 等代码出片路线同向。可与 [[前端设计Skills怎么串]]、[[UI打磨工作流]] 配合：前者管页面与交互，这类 skill 管发布演示与动态表达。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
