---
title: LibreDesk
type: 项目卡
tags:
  - 开源项目
  - 客服
  - 知识库
date: 2026-12-14
updated: 2026-12-14
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/abhinavxd/libredesk
  - https://libredesk.io
publish: true
repo: https://github.com/abhinavxd/libredesk
license: AGPL-3.0
stars: 5082
verdict: 「帮助中心知识库 + AI 答疑 + 转人工」一体的开源客服参考实现，体量还小，先观察
---

# LibreDesk

[LibreDesk](https://github.com/abhinavxd/libredesk) 是用 Go 写的自托管客服系统，以单个二进制分发，自我定位是 Intercom、Zendesk、Chatwoot 的轻量开源替代。AGPL-3.0 许可，星标 5,082，截至 2026-12-14（太平洋时间）；2024-05 建仓，2026-12 中旬连续上 GitHub 日榜。

## 功能面

- **收件箱**：邮件、网站在线聊天、WhatsApp（走 Meta Cloud API）进同一个共享收件箱；团队、标签、自定义状态与属性、稍后处理、搜索。
- **知识库与 AI**：可发布可搜索的多语言帮助中心；AI 助手基于这份知识库回答在线聊天里的问题，需要时转给人工坐席；坐席侧的 copilot 帮忙起草回复、总结会话、查答案。
- **流程与报表**：规则自动化、宏、按坐席容量自动分配、SLA 预警、CSAT 和响应/解决时长统计。
- **管理**：按动作细分的角色权限，支持 Google、Microsoft 或其他 OIDC 单点登录；操作日志、API 与 webhook。

## 开源范围

应用本体整体开源（AGPL-3.0），README 给了 Docker、二进制和一键托管三种部署方式。「单二进制」指应用本身，运行时仍需要 Postgres 和 Redis。AGPL 意味着改了代码再对外提供服务，需要公开修改。

## 和相邻项目的差别

- 和 [[Dify]]、[[FastGPT]]、[[MaxKB]] 这类知识库问答平台比：那些是通用的知识库加对话编排，客服工单流程要自己搭；LibreDesk 反过来，先是客服工作台，知识库和 AI 答疑是其中一块。
- 和 [[LangBot]] 比：LangBot 把 agent 和知识库接进各家聊天软件，偏机器人接入层；LibreDesk 自带坐席、SLA、CSAT 这一整套人工客服流程。

判断：值得当作「知识库驱动的 AI 客服 + 人工兜底」的开源参考实现跟踪。真要选型时重点看 AI 回答有没有引用溯源、什么条件下转人工、多渠道是否稳定；这些 README 没有细说，需要自己试。知识库选型的总图见 [[企业知识库开源选型]]。

品类见 [[indexes/开源项目]]。
