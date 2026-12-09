---
title: OpenCLI
type: 项目卡
tags:
  - 开源项目
  - 浏览器自动化
  - 工具
date: 2026-12-08
updated: 2026-12-08
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/jackwener/OpenCLI
  - https://opencli.info
publish: true
repo: https://github.com/jackwener/OpenCLI
license: Apache-2.0
stars: 32857
verdict: 「先把网页操作沉淀成固定命令，再用浏览器原语兜底」的代表；长期要看适配器能否跟上网站改版，以及借用已登录会话的权限边界
---

# OpenCLI

[OpenCLI](https://github.com/jackwener/OpenCLI) 是面向 AI agent 的通用浏览器自动化命令行工具，自称 [[agent-browser]] 的替代。许可证 Apache-2.0，星标 32,857（截至 2026-12-08，太平洋时间），仓库创建于 2026-03。官网 [opencli.info](https://opencli.info)。

## 它做了什么

- **站点适配器**：内置 170 多个网站适配器，把常用操作（搜索、读列表、取详情等）包成确定性的 CLI 命令。
- **通用浏览器原语**：`opencli browser` 让 agent 在用户已登录的 Chrome 里导航、检查、点击、填表、抽取和截图。
- **对 agent 友好的输出**：命令默认输出 JSON（`{ "ok": true, "data": ... }`），失败时返回非零退出码，日志走 stderr。
- **配套 skills**：`opencli-browser`（临时操作网页）、`opencli-adapter-author`（从侦察到 `opencli adapter test` 端到端写新适配器）、`opencli-autofix`（修坏掉的适配器）、`opencli-usage`。

## 判断

和每次都让模型看页面再点的做法相比，它把重复的网页操作变成一次命令调用，省 token，结果也更稳定。2026-12 上旬重新回到 GitHub 日榜，说明「网页 → 结构化工具」这条路线受到重视。

值得长期看两点：一是适配器靠社区维护，能不能跟上网站改版（它为此专门提供了 autofix skill）；二是直接借用已登录的浏览器会话，agent 拿到的就是用户的全部登录权限，权限和审计边界需要使用者自己把关。相关讨论见 [[Personal-Agent品类对照]] 里「登录网站」一节。

对照：[[agent-browser]]、[[chrome-devtools-mcp]]。入口：[[indexes/开源项目]]。
