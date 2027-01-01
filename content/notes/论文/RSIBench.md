---
title: RSIBench：Agent 能不能改进自己的 Harness
type: 论文笔记
tags:
  - 论文
  - Harness
  - 评测
date: 2027-01-01
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 工程 Skills
sources:
  - https://arxiv.org/abs/2612.41450
  - https://github.com/AgentExams/RSIBench
  - https://rsigym.org/
publish: true
---

# RSIBench：Agent 能不能改进自己的 Harness

*RSIBench: Can AI Agents Improve Their Own Harnesses?*（[arXiv:2612.41450](https://arxiv.org/abs/2612.41450)，2026-12-24 提交，Yuxuan Zhang 等，末位作者 Kelsey R. Allen）。

## 论文在做什么

递归自我改进（RSI）的最小闭环是：系统改进自己，新版本再重复这一过程。作者认为，在模型权重不变的前提下，改 [[Harness]]（模型怎么用上下文、工具和反馈）是近期最现实的一种实现方式，于是做了 RSIBench：

- 每一轮，agent 读取自己在训练任务上的执行轨迹，修改开源的 [[Pi]] harness；
- 修改后在训练任务上变好，就替换当前 harness，再用新 harness 做下一轮；
- 和多数同类工作不同，**最终 harness 要在留出（held-out）任务上评测**。作者把「最终 harness 的留出集得分减初始 harness 的留出集得分」定义为 RSI lift。

## 主张与边界

论文 v1 评测了 7 个模型，共 100 道任务，覆盖终端、环境学习、软件工程和科学四类（论文自报）：

- Claude Opus 5 在全部留出任务上的 RSI lift 为 +8.33 个百分点；
- GPT-5.5 整体只有 +0.55 个百分点，而且不均衡：在科学类训练任务上有提升，在留出任务上反而掉 8.33 个百分点；跨领域迁移因源、目标领域组合不同差异很大。

结论是：harness 自我迭代在训练集上的收益不一定能泛化，评测必须看留出集。

## 有没有代码

有。[AgentExams/RSIBench](https://github.com/AgentExams/RSIBench)（Apache-2.0，133 星，截至 2027-01-01），项目页 [rsigym.org](https://rsigym.org/) 有榜单。当前 README 描述的版本比论文 v1 更大：6 个容器隔离领域、冻结的 train/test 切分，共 168 道任务（默认评测 154 道），agent 后端支持 `pi`、`claude-code` 和 `codex`。

## 可借鉴的点

调 prompt、加 skill、改 harness 这类改动，长期缺少能区分「真泛化」和「对单批任务过拟合」的客观基准。RSIBench 的做法可以直接借用：固定模型、冻结切分、只用留出集判断改动是否有效。和 [[Harness2|Harness²]]（自动优化 harness 的框架）、[[Skill评测]]、[[Harness-Engineering]] 一起看。

入口：[[indexes/论文]]、[[indexes/Agent工程]]。
