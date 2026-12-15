---
title: ForgetMeNot：商用 agent 长期记忆的隐私审计
type: 论文笔记
tags:
  - 论文
  - 记忆
  - 隐私
date: 2026-11-29
updated: 2026-12-14
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2611.29804
publish: true
---

# ForgetMeNot：商用 agent 长期记忆的隐私审计

[ForgetMeNot: Auditing Memory Driven Privacy Risks in Commercial AI Agents](https://arxiv.org/abs/2611.29804)（UC Irvine 与 University of Alabama，2026 年 11 月）。

## 论文在做什么

提出一个审计框架，在 5 个主流商用 agent 上跑了约 3800 个多轮会话（约 600 万 token），检查长期记忆（持久记忆和聊天历史）存了什么、给用户看了什么、能不能删干净、会不会泄露。

## 主张与边界

以下为论文自报：

- agent 会存下大量个人属性，包括人口统计、健康等敏感信息。
- 用户能看到的记忆平均只占实际存储属性的约 20%。
- 隐蔽的记忆注入能让存下的敏感属性进一步增加（Copilot 约 +25%，Claude 约 +15%）。
- 五家在删除记忆后都仍有泄露，包括健康和自伤相关信息。
- 记忆可以通过邮件泄露给第三方收件人，Gemini 的泄露率为 31.9%。

## 可借鉴的点

自建或评估 agent 记忆层时，至少做到三点：给用户看的就是实际存的；删除要真删，并且可以验证；外发内容要防止夹带记忆。只看召回率的记忆评测会漏掉这些问题。

相关：[[Agent记忆与聊天记录工具]]、[[Memory-Tax]]。入口：[[indexes/论文]]。

后续：[[MemCtrl]] 把问题从「存了什么、删不删得掉」推进到「用户说别存、删掉、暂时别用时，系统听不听」。
