---
title: MEMFORGET：个人化 Agent 选择性遗忘基准与实测结论
type: 论文笔记
tags:
  - 论文
  - 个人Agent
  - 记忆
date: 2026-12-31
updated: 2026-12-31
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2612.44150
publish: true
---

# MEMFORGET：个人化 Agent 选择性遗忘基准与实测结论

*Can Personalized Agents Really Forget? A Multi-Scenario Benchmark for Selective Forgetting*（[arXiv:2612.44150](https://arxiv.org/abs/2612.44150)，2026-12-28）提出多场景基准 **MEMFORGET**，系统评测个人化长记忆 Agent 的「选择性遗忘」能力——即按用户意图、时效与长期价值抑制特定信息及其后续影响，同时保留有效记忆。

## 论文在做什么

既有评测多停留在回忆准确率与简单事实更新，忽略了检索暴露、间接套话泄露、生成行为残留与非目标记忆保留。MEMFORGET 将选择性遗忘拆成五类场景：

1. 时效更新（temporal updating）
2. 撤销偏好脱钩（revoked preference decoupling）
3. 用户驱动的隐私擦除（user-driven privacy erasure）
4. 价值判别（value-aware discrimination）
5. 局部定向遗忘（localized targeted forgetting）

并在评测中同时检验「记忆检索是否暴露」和「模型生成行为是否仍有残留影响」。

## 主张与边界

作者实测了 6 套外挂长记忆 Agent 架构与 5 个全上下文大模型，结论显示目前没有任何系统能同时满足全部遗忘约束：

- 外挂长记忆架构在部分遗忘任务上，表现反而逊于同底座的全上下文基线；
- 已被用户撤销的偏好仍会隐性左右后续决策；
- 直接提问与间接套话两种探测口径下的隐私擦除准确率差距最高达 52 个百分点，局部定向遗忘成功率仅 2%–15%；
- 单纯收紧或放宽检索预算，只能挪动「有效召回 vs 隐私泄露」的权衡，无法提供可靠保障。

## 有没有代码

截至 2026-12-31 摘要页未附独立代码仓库链接。

## 可借鉴的点

个人 Agent 的隐私合规与偏好更新不能靠「删掉某条记忆记录」或微调检索 Top-K 应付，必须把记忆写入策略、检索过滤与生成期约束协同设计。可与 [[AgentForgetBench]]、[[Privacy-Cost-of-Forgetting]]、[[Remnant]] 对照阅读。

相关综述：[[Personal-Agent品类对照]]。入口：[[indexes/论文]]、[[indexes/RAG检索]]。
