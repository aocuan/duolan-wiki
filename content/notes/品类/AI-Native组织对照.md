---
title: AI Native 组织对照
type: 主题综述
tags:
  - 品类
  - 综述
date: 2026-11-17
updated: 2026-12-06
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/block/buzz
  - https://github.com/omnigent-ai/omnigent
  - https://github.com/paperclipai/paperclip
  - https://github.com/humanlayer/humanlayer
  - https://github.com/omnigent-ai/omnigent/releases/tag/v0.24.0
  - https://github.com/yc-software/qm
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

入口：[[indexes/品类]]。
