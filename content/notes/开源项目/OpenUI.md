---
title: OpenUI
type: 项目卡
tags:
  - 开源项目
  - 生成式UI
  - 前端
date: 2026-12-05
updated: 2026-12-05
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/thesysdev/openui
  - https://www.openui.com
publish: true
repo: https://github.com/thesysdev/openui
license: MIT
stars: 18381
verdict: 「组件库 → 提示词 → 流式渲染」闭环做得完整，做 agent 前端时值得参考；能否成为事实标准要看其他框架是否跟进
---

# OpenUI

[OpenUI](https://github.com/thesysdev/openui) 自称「生成式 UI 的开放标准」，是一个与前端框架无关的生成式 UI 框架。许可证 MIT，星标 18381，截至 2026-12-05（太平洋时间）。仓库 2024-12 就已创建，2026 年 12 月初同时上了 GitHub 日榜和周榜，不是新号冲榜。

## 做法

核心是 **OpenUI Lang**：一种为流式输出设计的紧凑语言，让模型输出的不只是文本，而是结构化界面。官方称比用 JSON 描述同样的界面最多省 67% 的 token。

1. 开发者定义（或复用）允许使用的组件库。
2. 框架根据组件库自动生成给模型的系统提示。
3. 模型流式输出 OpenUI Lang。
4. 渲染器边收边画，图表、表单、表格、布局逐步出现。

核心层框架无关，官方提供 React、Vue、Svelte、Angular 运行时；React 另带组件库和现成的聊天界面。脚手架入口是 `npx @openuidev/cli@latest create`。

## 和相邻项目的差别

- 对照 [[AG-UI]]：AG-UI 是 agent 和前端之间的事件协议，管「过程和结果怎么传过去」；OpenUI 管「模型输出的界面用什么语言描述、怎么渲染」。两者互补。
- 和 [[面向Agent的组件文档]] 思路相通：都是先把组件约束讲清楚，再让模型在约束里生成。

## 判断

做 agent 平台或 copilot 前端时，「只允许模型用白名单组件、提示词从组件库自动生成」这一点最值得借鉴，比让模型自由写 HTML 更可控。是否成为事实标准，要看其他 agent 框架和 UI 库是否跟进。

入口：[[indexes/开源项目]]。
