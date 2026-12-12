---
title: LangBot
type: 项目卡
tags:
  - 开源项目
  - 聊天机器人
  - agent平台
date: 2026-12-11
updated: 2026-12-11
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/langbot-app/LangBot
publish: true
repo: https://github.com/langbot-app/LangBot
license: Apache-2.0
stars: 23191
verdict: 把 agent、知识库和工作流接进各家聊天软件的「最后一公里」平台，国内外 IM 覆盖都全；值得看插件生态和团队部署
---

# LangBot

[LangBot](https://github.com/langbot-app/LangBot) 是一个开源的 IM 机器人平台：在一处编排工作流、agent 和知识库，再挂到 Discord、Slack、LINE、Telegram、企业微信 / 公众号、钉钉、QQ、Matrix 等聊天渠道里，让 AI 直接在群聊和私聊里干活。Python 项目，许可证 Apache-2.0，星标 23,191（截至 2026-12-11，太平洋时间）。2026-12 中旬连续几天出现在 GitHub 日榜，日增在加速，周榜也排进前列。

## 开源范围

- 平台本体开源：工作流 / agent / 知识库编排、插件系统和各聊天渠道的适配层。
- 模型不绑定：可接 ChatGPT、Claude、Gemini、DeepSeek、GLM、Kimi、Ollama 等，也能把 Dify、n8n、Langflow、Coze 这类已有的编排平台当后端。

## 和相邻项目的差别

- 对照 [[Dify]]、Coze：它们偏「搭应用」，LangBot 偏「接入」，把各家聊天渠道的适配做成现成层，后端可以直接是 Dify。
- 对照多数海外 bot 框架：国内办公 IM 和社交软件的覆盖更全，这是它最明显的差异。

## 判断

「团队知识库 + agent 进聊天群」的需求很实在，渠道适配又是脏活，现成层有价值。热度来自日榜，还要看插件生态和团队自部署的实际情况是否跟上。

品类见 [[indexes/开源项目]]。
