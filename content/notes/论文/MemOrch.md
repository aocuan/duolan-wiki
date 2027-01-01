---
title: MemOrch：记忆召回之后，模型用得对不对
type: 论文笔记
tags:
  - 论文
  - 记忆
  - 个性化
date: 2027-01-01
updated: 2027-01-01
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.45291
publish: true
---

# MemOrch：记忆召回之后，模型用得对不对

*Memory Is Not Enough: Multi-Axis Utilization of Long-Term Memory in LLMs*（[arXiv:2612.45291](https://arxiv.org/abs/2612.45291)，2026-12-28 提交，Ivaxi Sheth、Padmanabh Pande、Diana Maria Avram、Hugo D Lopes、Mugurel-Ionut Andreica）。

## 论文在做什么

对话助手的记忆管理有四个阶段：写入、更新、检索、利用。以往工作集中在前三个，作者关注第四个：正确的记忆已经在上下文里，不代表模型会恰当地用它。

作者把「恰当利用」拆成四个维度：个性化不足、过度个性化、安全、核心回答质量，并提出免训练框架 **MemOrch**：

1. **生成前规划**：决定这次回答要用哪些记忆、压下哪些；
2. **生成后评审与修订**：检查草稿，解决剩下的冲突。

## 主张与边界

在 3 个基准、闭源和开放权重模型上都有稳定收益（论文自报）：过度个性化和安全类失败平均下降约 18 个百分点，同时个性化不足也减少，核心回答质量保持不变。两步都要额外调用模型，延迟和成本会上升，摘要没有给出这部分数据。

## 可借鉴的点

记忆层的评测不能只看召回：召回之后「该不该用、用多少」是单独的一层。和 [[MemCtrl]]（用户要求不存、删掉、暂时别用时系统听不听）、[[MEMFORGET]]（选择性遗忘）合起来看，记忆研究的重点正从「记得更多」转向「按场景克制地用」。产品选型见 [[Agent记忆与聊天记录工具]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
