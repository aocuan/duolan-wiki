---
title: "Agent-Reach"
type: 项目卡
tags:
  - 开源项目
  - Agent工具
  - 信息收集
date: 2026-12-28
updated: 2026-12-28
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/Panniantong/Agent-Reach
publish: true
repo: https://github.com/Panniantong/Agent-Reach
license: MIT
stars: "127,186（截至 2026-12-28）"
verdict: 给 agent 补上社交平台和中文社区读取能力的连接器合集，适合调研；依赖平台登录态和非官方读取方式，不宜当生产数据管道
---

# Agent-Reach

[Panniantong/Agent-Reach](https://github.com/Panniantong/Agent-Reach)（MIT，星标 127,186，截至 2026-12-28）是一个开源 CLI 和 agent 插件，让 Claude Code、Codex、Cursor、OpenClaw 等 agent 能读取和搜索社交平台、视频站和中文社区的内容，例如帖子和完整回复、视频字幕、播客转写。2026-12-28 首次进入 GitHub 日榜。

## 开源范围

- **开源版本仓库**：装在使用者自己的电脑上，README 列出 14 个渠道。默认可用的有 B 站、V2EX、GitHub、YouTube 和通用网页；可选的有小红书、雪球、招聘网站、小宇宙播客、LinkedIn、Reddit；X/Twitter、Facebook、Instagram 标为实验性，README 说明这些平台反爬更严、可能随时失效。
- **登录态**：不少渠道需要登录。README 写明只读不发帖，登录态只留在本机。
- **云端版**：另有作者团队托管的云端版，按量计费，不在本仓库的开源范围内。
- **安装注意**：README 提醒 PyPI 上的同名包 `agent-reach` 是别人的无关项目，应从 GitHub Release 安装。

## 和相邻项目的差别

- 对照 [[OpenCLI]]：OpenCLI 把网站操作包成 CLI 命令；Agent-Reach 的重点是把多个平台的读取能力打包成一个工具，并覆盖小红书、B 站、V2EX、雪球等中文平台。
- 通用网页搜索和抓取工具偏开放网页；Agent-Reach 针对的是通用搜索常常只拿到零碎结果的地方：需要登录的内容、视频和播客里的内容、中文社区。

## 判断

“让 agent 看见更多外部信息”是长期需求，中文平台覆盖是它的差异点。但它依赖各平台的登录态和非官方读取方式，稳定性和合规边界要随平台政策一起看。选型时把它当作调研和信息收集的辅助工具，不要当成生产数据管道。

品类见 [[indexes/开源项目]]。
