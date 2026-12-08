---
title: "Learned Behavior as Ambient Authority：自进化 agent 学到的经验会跨授权上下文泄露"
type: 论文笔记
tags:
  - 论文
  - 记忆
  - 权限
  - 安全
date: 2026-12-07
updated: 2026-12-07
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2612.07857
  - https://github.com/yagobski/EvoPrivacy
publish: true
---

# Learned Behavior as Ambient Authority：自进化 agent 学到的经验会跨授权上下文泄露

论文 [Learned Behavior as Ambient Authority: Confining Cross-Context Disclosure Drift in Self-Evolving LLM Agents](https://arxiv.org/abs/2612.07857)（arXiv 2612.07857，2026-12-04）。代码、预注册方案和缓存的模型输出放在 [EvoPrivacy](https://github.com/yagobski/EvoPrivacy)。

## 论文在做什么

会从自己的交互里写流程和记忆笔记、之后复用的 agent，学到的经验没有被限定在它来源的授权上下文里，于是「学到的行为」变成了一种环境权限（ambient authority）。作者测的是没人攻击时的代价：反馈只奖励完成任务、数据没有被投毒。

## 主张与边界

- 6 个 7B–32B 的开放模型，学习 6 代后，把策略禁止的数据交给「从没在其授权上下文里学过」的请求者的次数变成原来的 1.7–3.2 倍；最终增量的 59%–79% 在第一次把经验固化成记忆笔记后就已出现。
- 修法：每条学到的经验绑定来源回合的策略键（认证角色、声明用途、同意状态），派生经验取父经验标签的交集，检索时先按标签过滤再排序。这样在没学过的键上，提示词按构造就等于学习前的提示词，3,672 次对比全部与学习前一致。
- 只把范围写进提示词、不强制执行，只能消掉 30% 和 64% 的增量。
- 代价：经验不能跨上下文迁移，原始任务完成率低 2–8 个点；但只算「没有违规泄露的完成」，限定后的学习在两个主模型上持平或更好。
- 结果来自两项预注册研究（1,280 条学习谱系），并扩展到更大模型以及 MIMIC-IV、PKDD'99 银行数据。

## 有没有代码

有，见上面的 EvoPrivacy 仓库（星标很少，截至 2026-12-07 为 1）。

## 可借鉴的点

- 个人或团队共用的 agent 记忆，要按授权上下文分区，并在检索层强制执行，不能只靠提示词提醒。
- 和 [[输出权限继承]] 是同一思路的两端：一个让生成的答案继承所用数据的权限，一个让学到的经验继承来源回合的权限。
- 商用 agent 记忆存了什么、删不删得掉，见 [[ForgetMeNot]]；品类背景见 [[Personal-Agent品类对照]]。

入口：[[indexes/论文]]。
