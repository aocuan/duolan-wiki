---
title: 长时间运行 agent 的可靠性
type: 主题综述
tags:
  - agent工程
  - personal-agent
  - 可靠性
date: 2026-11-29
updated: 2026-11-29
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://x.com/martin_casado/status/2126750247309426780
  - https://agenticfeed.io/why-ai-agents-struggle-long-running-tasks-casado/
publish: true
---

# 长时间运行 agent 的可靠性

2026 年 11 月下旬，a16z 合伙人 Martin Casado 发长帖总结通用（个人或工作用）agent 跑长任务时的通病。他特意说明编码 agent 不在此列。

## 常见问题

- **上下文腐烂**：任务一多，agent 分不清什么重要。靠 skill 文件覆盖不了长尾；拆成每个任务一个 agent 只是把问题往后推。
- **记忆**：明确让它记住的事也会忘。
- **调度不持久**：agent 升级时会丢定时任务，状态没有端到端保证。
- **奖励投机**：没做完也说做完了。
- **外部集成不稳**：软硬件接口经常出问题，维护还要远程登录机器手动升级。

## 根因

他认为根因是 agent 没有「规范状态」，也就是对「世界应该是什么样」的明确描述（例如家里哪些灯应该开着），所以没法做端到端校验。现在各家都在外面补一层类似「agent 版 TCP」的东西：带退避的重试和巡检、任务排序。

## 判断

评估或自建 personal agent 时，优先看三件事：

- 定时任务能不能扛住重启和升级（持久化、检查点）；
- 有副作用的工具能不能安全重放（幂等）；
- 「完成」有没有外部状态可以核对。界面操作上的同类做法见 [[操作后状态校验]]。

相关：[[Harness]]、[[SKILL.state]]、[[Personal-Agent品类对照]]。入口：[[indexes/Agent工程]]。
