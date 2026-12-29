---
title: AI Native 组织对照
type: 主题综述
tags:
  - 品类
  - 综述
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/block/buzz
  - https://github.com/omnigent-ai/omnigent
  - https://github.com/paperclipai/paperclip
  - https://github.com/humanlayer/humanlayer
  - https://github.com/omnigent-ai/omnigent/releases/tag/v0.24.0
  - https://github.com/yc-software/qm
  - https://www.perplexity.ai/changelog/multiplayer-teammates-gpt-6-3-astra-and-security-teammates
  - https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.209
  - https://github.com/elie222/rakazo/releases/tag/v0.31.0
  - https://github.com/openagents-org/openagents/releases/tag/launcher-v1.1.20
  - https://github.com/openagents-org/openagents/pull/1385
  - https://github.com/openagents-org/openagents/releases/tag/launcher-v1.1.22
  - https://github.com/openagents-org/openagents/pull/1095
  - https://github.com/openagents-org/openagents/pull/1097
  - https://github.com/openagents-org/openagents/pull/1595
  - https://github.com/openagents-org/openagents/pull/1609
  - https://github.com/openagents-org/openagents/pull/1612
  - https://github.com/acenta-ai/openagents-cloud
  - https://github.com/getpaseo/paseo/releases/tags/v0.23.0
publish: true
---

# AI Native 组织对照

这里盯的是组织里人和 agent 怎么一起工作，不是个人在自己电脑上养一个助手。个人网关、本机工作台仍看 [[Personal-Agent品类对照]]。

## 几件真正要对上的能力

1. **同一会话里多人进出**：工程师、产品或其他角色进入同一个 agent 会话交替下指令，会话本身成为工作对象。
2. **数字同事进现有工作流**：在团队聊天或任务工具里接活、拆会话、等人拍板。
3. **组织知识给 AI 用**：有统一入口和说明书，而不是每人私下喂一套材料。
4. **人在回路的编排**：并行跑多个 agent，关键步骤由人批准。

## 开源和闭源怎么放在一起看

开源侧，[[Buzz]] 是人和 agent 同处的团队房间，中继可自托管；[[Cumora]] 把人和 agent 写成平级成员，还带看板和日历，前后端都可以自托管；[[Omnigent]] 强调会话分享和共驾；[[Lody]] 能打开同一个编码会话，但跨设备同步主要走官方云；[[Paperclip]]、[[HumanLayer]]、[[Multica]]、[[Agent-Orchestrator]]、[[OpenHands]] 的团队能力，各自落在管理、审批、派活或编码云上。

闭源或非 OSI 许可的产品，也可以对这几项能力，但不要写成开源替代。只能托管使用的团队编码环境，公开产品里常见的有 Dust、Factory、Devin、Amp、Slack Code 等；还有源码可见但使用 Functional Source License 一类条款的房间产品，只能看形态，不能按开源内核来用。比较时只并列能力，不要把「能自托管的房间」和「只能租用的云编码电脑」写成同一个东西。

2026-12-01 的 [[Omnigent]] v0.24.0 让保存的 workflow 按日程自动跑、按权限分享给同事，「数字同事进现有工作流」从手动触发走向组织内共享的定时自动化；[[Cumora]] 同期加了按电脑关闭沙箱的开关，自托管时要当作风险开关看。

派活和审阅这两层还有两个补充样本：[[LoopForge]] 把沙箱、角色和人工审批关卡做成可复用的交付流程；[[Plannotator]] 让人在浏览器里批注 agent 的计划和改动，再把意见回传。面向公司的自托管 agent 平台可看 [[AgenticOS]]。2026 年 12 月初上榜的 [[QM]] 是另一条路：不是让所有人进同一个房间，而是每人先有隔离的工作区，再在频道和项目里协作，记忆、文件、权限按人和房间分作用域。

2026-12 初几个项目的正式版把「多人共用同一个 agent」往前推了一步：[[Lody]] 0.119 给每个成员配独立的 Git 提交身份并允许成员查看远程预览，同时换了跨机同步的传输协议；[[Paperclip]] 从 beta 晋升正式版，Inbox 请求可认领和转交、并有按 agent 的交互权限，断跑会从上次保存的工作续跑；[[OpenClaw]] 2026.12.6 beta 允许把单个 session 分享给他人，分只读、可建议、可发送三档。授权层面，[[OneCLI]] 3.0 改成「密钥进保险库，按条目批准」，对应「数字同事能碰什么」这一层。

## 2026-12 中旬：多人加多个 agent 共用一个会话，竞争点转到权限、交接和审批

2026-12-16 前后，闭源和开源两边几乎同时把「人和多个 agent 在同一个会话里干活」做成正式功能：

- **Perplexity Multiplayer Teammates**（闭源，Max 订阅和开通 Teammates 的企业版，[更新日志](https://www.perplexity.ai/changelog/multiplayer-teammates-gpt-6-3-astra-and-security-teammates)）：一个 Project 里拉同事，再加几个各有指令和工具的 Teammate，共用一个聊天和同一批文件；@ 某个 Teammate 派活，Teammate 之间自己拆任务、交接，需要拍板时 @ 对应的人。同期的 Security Teammates 在撤销会话、合并修复这类后果性动作前等人批准。
- **[[OpenMausBot]] v0.1.209**（开源，可自托管，[发布说明](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.209)）：一个 Inbox 合并同事私聊、命名群聊、团队 bot 的私聊或共享聊天；消息可以转成任务或决策，在 Inbox 里直接批准或打回；管理员按人、按 bot 管访问权限。
- **[[Rakazo]] v0.31.0**（开源，可自托管，[发布说明](https://github.com/elie222/rakazo/releases/tag/v0.31.0)）：多个组织的聊天默认合并进一个收件箱，团队聊天内容静态加密；组织管理员可以限制访客、关掉「永不询问」和永久批准、限制个人 MCP server 和插件。
- **OpenAgents Jam**（[launcher-v1.1.20](https://github.com/openagents-org/openagents/releases/tag/launcher-v1.1.20)，2026-12-16 UTC）：把一个 agent 会话做成可邀请的房间，访客要登录才能发言，Codex、OpenCode agent 对访客请求只读执行；同版还加了 Jam MCP server（从 ChatGPT、Claude 等 MCP 客户端参加 jam）和留在云端跑的 agent 副本。注意开源范围：[PR #1385](https://github.com/openagents-org/openagents/pull/1385)（2026-12-07 合入）已把 Jam 从开源开发分支整体移除，定为只在官方托管版提供；OpenAgents 主仓库是 Apache-2.0，但 Jam 不能当开源功能看。

判断：竞争点正从「一个人和一个助理聊」转到「群聊里的权限、交接和审批」。选型时看三件事：共享会话里每个人能让 agent 做什么（访客是否只读）、谁来审批、记忆和凭证按人隔离还是按会话共享。开源侧 OpenMausBot、Rakazo 已能自托管做到这一层；房间形态做得最轻的 Jam 反而收回到托管版。

入口：[[indexes/品类]]。

## 2026-12-29 补充：OpenAgents 分开托管版与开源自托管版

[OpenAgents launcher-v1.1.22](https://github.com/openagents-org/openagents/releases/tag/launcher-v1.1.22)（2026-12-28）收录了托管版与开源自托管版的分离改动。主仓库 [openagents-org/openagents](https://github.com/openagents-org/openagents)（Apache-2.0，星标 4,621，截至 2026-12-29）以 `develop` 为可自托管的开源主线，从中移除了托管版专用的推广活动、试点赠额，以及 PostHog 和 Google Analytics 数据分析代码；`release` 分支用于发布自托管版本和后端容器镜像。

早期，托管版功能叠加在同一仓库的 `openagents-release` 分支上；后来托管产品移到独立仓库 [acenta-ai/openagents-cloud](https://github.com/acenta-ai/openagents-cloud)，从 `develop` 获取代码来构建和部署。该仓库最初在 PR 中被称为私有仓库，之后的文档改为公开仓库，目前 GitHub 上可以公开访问。

正式发布的桌面安装包仍在主仓库构建，但内置从托管更新源下载、经过签名校验的托管版前端；手动构建默认使用开源前端。因此，自托管版已有独立的发布流程，官方桌面安装包默认携带的前端仍与托管产品一致。评估时要分清下载的是哪一种构建。

同期，[[Paseo]] v0.23.0 增加了实验性的多人共享主机。详见 [[Paseo]]。
