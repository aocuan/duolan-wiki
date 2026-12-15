---
title: PA-World：在会变化的模拟世界里训练个人 agent
type: 论文笔记
tags:
  - 论文
  - personal-agent
  - 评测
date: 2026-12-14
updated: 2026-12-14
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://mbjinx.github.io/blog/pa-world/en/
  - https://github.com/MBJinX/PA-World
  - https://github.com/MBJinX/PA-World/blob/main/docs/results.md
publish: true
---

# PA-World：在会变化的模拟世界里训练个人 agent

[PA-World: Training Personal Agents in Living Worlds](https://mbjinx.github.io/blog/pa-world/en/)（作者博客技术报告，2026-12-13，代码在 [MBJinX/PA-World](https://github.com/MBJinX/PA-World)，Apache-2.0）。

## 在做什么

多数工具调用基准假设世界是静止的：用户一开始把话说完，每个工具立刻返回。个人 agent 面对的世界一直在动：回复几小时后才到、计划中途改、预订被悄悄取消。PA-World 基于 Meta 的 ARE，在邮件、日历、短信、联系人、文件等模拟应用上加了模拟时钟，回复、打断和静默修改会在任务进行中按脚本到来；完全用确定性规则判分，每个任务还配反例测试，结果可复现。仓库附 GRPO 训练配方和 54 个公开开发任务（9 个任务族 × 3 档难度 × 2），评测用的测试集封存不公开。

## 主张与边界

以下为作者自报：

- **工具调用分高不等于会当助理**：Qwen3.8-27B 在 BFCL 上 85.6%，在 PA-World 的同域测试集上只完成 12.2%，而且 40.0% 的情况下漏报该告诉用户的事实；另一模型 Qwen3.5-35B-A3B 相反，平均每局给用户发 18 条消息。
- **静态训练治不了动态习惯**：在静态任务上做 80 步 GRPO，两项几乎不变（40.2%、16.6 条）；在 PA-World 里训练 80 步后，漏报降到 5.3%，消息数降到 3.3 条。
- 收益能迁移到没见过的应用和任务族，AppWorld 零样本提升 7–9 分；BFCL、tau2-bench 等通用能力没有掉。

边界：主要结果来自作者自己的封存测试集，还没有第三方复现。

## 可借鉴的点

个人 agent 的难点在「中途变故、等待、回头通知用户」这类长时程行为，评测和训练都需要会动的世界，而不是一次性工具调用。评估个人 agent 时，除了看能不能调对工具，还要看漏报和过度打扰两种相反的失败。品类背景见 [[Personal-Agent品类对照]]，长任务可靠性见 [[长时间运行Agent的可靠性]]。

入口：[[indexes/论文]]。
