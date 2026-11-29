---
title: 面向 Agent 的组件文档
type: 概念卡
tags:
  - 概念
  - 前端
  - skills
date: 2026-11-28
updated: 2026-11-28
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/vercel-labs/ui/pull/1447
  - https://github.com/vercel-labs/ui/pull/1426
  - https://x.com/shadcn/status/2126412976559128658
publish: true
---

# 面向 Agent 的组件文档

给人看的组件文档通常按层级逐步展开：先看概览，再点进单个组件。给 agent 用的文档正好相反，最好一次读完就能动手：单个文件、版本跟着包走、从源数据生成，并由 CI 保证它一定存在。

## 定义

一个公开样本是 [vercel-labs/ui](https://github.com/vercel-labs/ui)（Apache-2.0，星标 7,915，截至 2026-11-28 太平洋时间）：

- [PR #1447](https://github.com/vercel-labs/ui/pull/1447)（2026-11-27 合入）让 web components 包随包附带一份 `docs/components.md`，把所有组件写进一个文件：加载方式；各组件共用的规则（parts、原生元素、属性、事件、弹层、表单）；怎么用 `web.css` 和设计 token 改样式；最后逐个列出组件的组合方式和属性、事件表。这份文件和 `custom-elements.json` 由同一份元素数据生成，打包检查时缺了它会直接失败。
- [PR #1426](https://github.com/vercel-labs/ui/pull/1426)（2026-11-27 合入）加了一份在 Claude Artifacts 里使用的指南，可以写进 CLAUDE.md：先查最新版本，读包里自带的文档，从 CDN 按固定版本加载 `web.js`，再把 `web.css` 作为 artifact 自己的文件（单个 HTML 时放进 style 标签）。这样没有构建步骤的环境也能用。

## 可以复用的做法

1. 全量参考单文件化，随包发布，版本与代码一致。
2. 由源数据（组件元数据）生成，不靠手写同步。
3. CI 检查它存在，缺了就失败。
4. 只有需要看示例时，agent 才去打开单个组件页。

## 和相近概念的差别

- 和 [[AGENTS-md|AGENTS.md]] 不同：AGENTS.md 讲仓库怎么协作，这类文档讲一个库的完整 API。
- 和 [[Skills]] 互补：skill 讲流程和取舍，组件文档提供事实参考。同一个库的 skill 还可以带上 bug 回报流程，见 [[Skill内置Bug回报流程]]。

## 判断

无样式的行为层组件加上 web components，让「在沙箱 artifact 里做一个完整、可访问的应用」变得可行。以后 agent 宿主如果支持 WebMCP，这类 artifact 也可能被 agent 直接操作。后一条还只是方向判断。

设计类 skill 怎么串，见 [[前端设计Skills怎么串]]。入口：[[indexes/概念]]。
