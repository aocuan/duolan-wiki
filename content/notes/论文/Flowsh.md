---
title: Flowsh：用信息流控制给 agent 的 shell 少弹审批
type: 论文笔记
tags:
  - 论文
  - 安全
  - agent工程
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2611.41839
  - https://arxiv.org/abs/2611.29977
publish: true
---

# Flowsh：用信息流控制给 agent 的 shell 少弹审批

[Flowsh: An Information Flow-Controlled Shell for AI Agents](https://arxiv.org/abs/2611.41839)（2026 年 11 月，作者来自微软 Azure Research 和 CISPA 等）。

## 论文在做什么

shell 让 agent 能读写文件、联网、跑代码，也带来文件被改坏、数据被带出去的风险（提示注入或单纯的目标压力都可能触发）。现在的两种主流防线都不理想：每条命令都请人或另一个模型审批，人会疲劳、会盲批，模型也会判错；静态沙箱要么限制太多，要么保护不够。

Flowsh 把信息流控制（IFC）扩展到 shell：用 eBPF 和 OverlayFS 观察文件访问，用中间人（MITM）方式观察网络请求，给 agent 的上下文和持久文件维护「可信度 / 机密性」标签，并随命令执行传递。只有在系统无法保证两件事时才阻断或请求审批：一是后果性动作不受不可信数据影响（防注入）；二是数据不会流向无权读取的一方（防外泄和误分享）。

## 主张与边界

- 论文自报：在 Terminal-Bench 和一组真实场景上，审批请求比沙箱方案少 5 到 23 倍，同时每个不安全动作仍会触发审批。
- 结果依赖标签策略的配置（哪些文件、哪些网络来源算可信），换一套工作环境需要重新定标签。
- 同期的 [Conartist](https://arxiv.org/abs/2611.29977) 从反面印证了这条思路：它把恶意步骤伪装成与正常任务逻辑一致，并利用风险审计本身的反馈，绕过了 agent harness 里的一致性检查和风险审计。靠模型自己判断风险的防线可以被多步注入绕过。

## 有没有代码

论文页未见公开代码链接，以原文为准。

## 可借鉴的点

- 审批应该按「数据从哪来、要流到哪去」来决定，而不是按命令长相。这比让模型判断「这条命令危险吗」更确定。
- 给个人 agent 或 agent 电脑做权限设计时，可以先区分可信输入（自己的工作目录、包仓库）和不可信输入（网页、邮件、第三方文件），再决定哪些写入和外发需要人确认。
- 和 [[输出权限继承]] 是同一类想法：权限跟着数据走。

相关：[[Agent电脑与沙箱层]]、[[Harness]]。入口：[[indexes/论文]]、[[indexes/Agent工程]]。
