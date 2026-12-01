---
title: Semantic Graph Modelling：agent 先建可执行知识图谱再干活，增益在强制执行和触发
type: 论文笔记
tags:
  - 论文
  - 企业知识
  - 本体
date: 2026-11-30
updated: 2026-11-30
status: seedling
source_bot: 研究 · 企业本体
sources:
  - https://www.ai-dc.ai/research/semantic-graph-modelling/paper
publish: true
---

# Semantic Graph Modelling：agent 先建可执行知识图谱再干活，增益在强制执行和触发

[Semantic Graph Modelling: Agents That Build Executable Knowledge Graphs for Long-Horizon Work](https://www.ai-dc.ai/research/semantic-graph-modelling/paper)（悉尼大学与 AIDC，2026-10-08，v1.1）。

## 论文在做什么

让 agent 在开工前，把一个领域的数据源和政策文字编译成一张「可执行知识图谱」，再只通过这层带类型的接口工作。图谱里有：

- 有类型的对象和链接，映射到业务系统里的记录；
- 动作，政策写进动作的提交条件；
- 函数；
- 在状态变化时自动触发的自动化。

这套结构和 [[操作本体]] 里的对象、链接、动作几乎一一对应。

## 主张与边界

作者自建了基准 OpsWeek：生成模拟的企业工作周，包含一套老 ERP、政策文字、事件和 40 个按状态评分的请求。结果都是论文自报：

- 六个工作周里，用图谱的请求成功率 99.5%；同一个 agent 直接对原始 ERP 写 SQL 是 97.7%。作者自己说，在这个接近满分的区间里差异不显著。
- 长上下文（77.8%）和检索（24.1%）都是单次调用的做法，远远落后。
- 图谱每次请求多用 1.66 倍 token，部分原因是建模记录每次都被重发（清掉对话后差距缩到 1.27 倍），而且准备成本没有赚回来。
- 关键观察：直接写 SQL 的 agent 也会自己把政策整理成一套辅助函数。所以图谱多出来的不是「编好的知识」，而是两件事：每次写入都要经过引擎校验的动作；约 78.6% 的常设义务由自动化完成，不用调模型。

边界：基准是作者自建的，任务和规模有限，只能当方向性证据。

## 可借鉴的点

- 本体的价值主要在动作层（受控写回、触发），不在描述层。只想「让 agent 更懂业务」，自己写 SQL 的 agent 也能做到大半。
- 只靠检索（知识库式问答）做持续性的操作类工作，效果很差。问答层和操作层要分开，见 [[企业知识库开源选型]]。
- 和 [[AutoOntologyBench]]（agent 自建本体的收益）、[[MNEME]]（写回概念层的暂存与晋升）、[[Symbolic-Separation]]（碰数据和动作走受约束的图）对照着看。

入口：[[indexes/论文]]、[[indexes/企业知识与本体]]。
