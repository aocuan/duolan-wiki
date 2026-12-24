---
title: "reverse-api-engineer"
type: 项目卡
tags:
  - 开源项目
  - Agent工具
  - API逆向
date: 2026-12-24
updated: 2026-12-24
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/kalil0321/reverse-api-engineer
  - https://reverseapi.dev
publish: true
repo: https://github.com/kalil0321/reverse-api-engineer
license: MIT
stars: 8831
verdict: 补齐「网页自动化 → 稳定 API 客户端」中间层的轻量工具；适合先用 Agent 探一次路再沉淀成低成本可复用客户端
---

# reverse-api-engineer

[reverse-api-engineer](https://github.com/kalil0321/reverse-api-engineer)（官网 [reverseapi.dev](https://reverseapi.dev)）是一个把任意网站的网络交互自动逆向成强类型 API 客户端的开源工具（Python，MIT 许可，星标 8,831，截至 2026-12-24），支持接入 Claude Code、Codex、Cursor 与 OpenCode。

## 工作流与开源范围

核心流程分为四步：给定目标站点与任务目标 → 由人工或 AI Agent 驱动浏览器完成操作 → 自动将网络请求录制成 HAR 文件 → 由配置的模型分析真实接口并生成可运行的强类型客户端代码（支持 Python、JavaScript、TypeScript、Go、Java、C#、PHP、Ruby、C、PowerShell 十种语言）。项目已开放核心 CLI 源码，近期同步推出了桌面端预览版（RAE Desktop）。

## 和相邻项目的差别

- 对照 [[OpenCLI]]：两者都在做「把现有网站/软件沉淀为 Agent 原生接口」，[[OpenCLI]] 侧重 CLI 适配器与站内工作流封装，reverse-api-engineer 侧重基于 HAR 抓包直接生成多语言强类型 API 客户端。
- 对照 [[agent-browser]] 与通用 Computer-Use：反复让视觉 Agent 在浏览器里点击页面的延迟与 token 成本都高；先探一次路再沉淀成 API 客户端，可大幅降低后续高频调用的开销。
- 边界：目标网站若调整私有接口、加强签名或反爬校验，生成的客户端仍需重新录制维护，且使用时应遵守目标站点条款。

入口见 [[indexes/开源项目]]、[[indexes/Agent工程]]。
