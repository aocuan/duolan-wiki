---
title: Omnigent
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-11-17
updated: 2026-12-01
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/omnigent-ai/omnigent
  - https://omnigent.ai
  - https://github.com/omnigent-ai/omnigent/releases/tag/v0.24.0
publish: true
repo: https://github.com/omnigent-ai/omnigent
license: Apache-2.0
stars: 11636
verdict: 可自托管的元 harness：调度多种编码 agent，并支持会话分享和共驾；适合看「同一会话多人进出」
---

# Omnigent

[Omnigent](https://github.com/omnigent-ai/omnigent) 是开源的 agent 框架和元 harness：编排 Claude Code、Codex、Cursor、Pi 等，强调换 harness 而不用重写，并加上策略、沙箱和跨设备协作。官网是 [omnigent.ai](https://omnigent.ai)。许可证是 Apache-2.0。星标 11,636，统计截至 2026-12-01（太平洋时间），仓库当天仍有推送。

## 开源范围

开源同步和共驾面相对完整，可以 fork 和自托管。它常被放进「同一 Session 多人协作」里看，和只做单人遥控的控制面不是同一需求。

## 2026-12-01 的 v0.24.0：workflow 按日程跑、按权限分享

[v0.24.0](https://github.com/omnigent-ai/omnigent/releases/tag/v0.24.0) 的主要变化：

- 已保存的 workflow 可以按日程自动跑，并分享给有查看和运行权限的人。日程用 RRULE 文本写，新开 sandbox 会话的最高频率是每 10 分钟一次。运行历史会汇总每次开了或处理了哪些 PR；Slack 线程里的回复会回到处理这个线程的 session。
- 每个 agent 可以设持久定时器，脚本也能直接开 session；子 agent 继承父 agent 的权限模式。
- 新增 GitLab 项目级权限策略：哪些项目能读、评论、推送、开合并请求，都要显式授权，未建模的操作需要审批。
- 破坏性变更：harness 遇到自己执行不了的沙箱策略会直接拒绝启动，而不是悄悄放行。

判断：自动化从「人点一下才跑」变成「在组织里按日程共享、按权限查看和执行」，数字同事进工作流又近了一步。对团队来说，要盯的是分享范围和运行频率下限；「执行不了的沙箱策略就拒绝启动」值得其他 harness 借鉴。

## 和相邻项目的差别

- 对照 [[Lody]]：都涉及共享会话，但 Lody 的跨设备同步主要走官方云；Omnigent 把更多协作面放在开源仓库里。
- 对照 [[Buzz]]：Buzz 是团队房间；Omnigent 是 harness 编排加会话共驾。

品类见 [[AI-Native组织对照]]。入口：[[indexes/开源项目]]。
