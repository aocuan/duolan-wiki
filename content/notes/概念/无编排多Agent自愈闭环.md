---
title: 无编排多 Agent 自愈闭环
type: 概念卡
tags:
  - 概念
  - Agent工程
  - 团队房间
date: 2026-12-18
updated: 2026-12-18
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://engineering.block.xyz/blog/autohealing-buzz-inside-buzz
  - https://x.com/buzzdotxyz/status/2133726006536237340
publish: true
---

# 无编排多 Agent 自愈闭环

不写专门的 webhook 服务器或工作流编排引擎，而是让多个职责分离的 agent 在团队公开频道里用自然语言定义岗位、靠 `@mention` 交接、靠定时或消息唤醒完成「用户反馈 → 分诊 → 修复 → 独立审查 → 人工合入」的工程闭环。

## 实践样本：Block 在 Buzz 公开频道跑三角色修 Bug

Block 公开了在 [[Buzz]] 内部跑通的自愈修 Bug 闭环（[工程博客](https://engineering.block.xyz/blog/autohealing-buzz-inside-buzz)，2026-12-12）：自 11 月中旬运行至发文，已合入 47 个修复（由 18 位工程师审核，34 个已发版，并跟进了 83 个工单上的至少 98 位反馈者）。

为什么拆成**三个角色（客服、调度/审查、修复）**而不是一个全能 agent：

1. **安全隔离**：公开反馈频道里的客服 agent 只有回复和提单权限，不能碰代码库；修复 agent 只接调度派下的单，前面必须经过人工分诊，最后每个 PR 仍由人批准，防止公开频道的 prompt injection 直接穿透到代码写入。
2. **避免自己测自己**：调度/审查 agent 以独立视角尝试击破修复 agent 的补丁，而不是让写补丁的同一上下文自审。
3. **限流匹配人类吞吐**：调度把在途单数压在 20 个以内，避免 agent 产出速度把工程师的 PR 审核队列冲垮。

## 两条硬教训

- **卡节奏的始终是人**：分诊、审 PR、做产品设计拍板都是人类环节。必须给每个人类决策点建独立短队列，不能让待决策线程淹没在日常群聊里。
- **适用边界清晰**：47 个合入修复里有 43 个是边界清晰、本地可复现可测的单仓库 Bug。跨仓库、需要线上凭据或涉及产品拍板的任务，agent 更适合先查清代码并给出选项，再交给人。

## 和相近概念的差别

- 对照 [[AI-Native组织对照]]：那里看的是「多人 + 多 agent 同室」的产品形态对照；这里是把这种房间直接当编排层跑通生产修 Bug 闭环的具体模式。
- 对照 [[Agent安全分层]]：把公开入口 agent 与写代码 agent 按权限和角色拆开，本身就是第 2、3 层边界控制。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
