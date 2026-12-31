---
title: Solo or Spawn：编码 Agent 派发 Subagent 到底划不划算
type: 论文笔记
tags:
  - 论文
  - Agent工程
  - Skills
date: 2026-12-31
updated: 2026-12-31
status: evergreen
source_bot: 研究 · 工程 Skills
sources:
  - https://arxiv.org/abs/2612.41716
  - https://github.com/Scalable-Worlds/sos
  - https://x.com/omarsar0/status/2138300837776826514
publish: true
---

# Solo or Spawn：编码 Agent 派发 Subagent 到底划不划算

*Solo or Spawn: Do Coding Agents Delegate When It Pays Off?*（[arXiv:2612.41716](https://arxiv.org/abs/2612.41716)，2026-12-25）构建了小型评测基准 **SoS**，专门检验现代编码 [[Harness]]（包括 Claude Code、Codex CLI、Qoder CLI 等 8 个系统）在真实工程任务里自主决定「单干还是派发 subagent」到底划不划算。

## 论文在做什么

作者设计了 15 个持续集成（CI）修复任务，在同一模型与同一 harness 下对照三种策略：让 Agent 自由决定是否派发、强制单 Agent 独立完成（solo）、按预定义方案做固定并行拆分，并同时记录通过率、墙钟耗时与模型成本。

## 主张与边界

- **自主派发常不如简单基线**：自由决策时有 5 个系统能 100% 完成全部 15 个修复任务，但对其中每一个系统，都至少存在一个任务——换成「单 Agent 独立完成」或「预定义固定并行拆分」同样能 100% 成功，且平均耗时或模型成本能直接砍半以上，同时另一项不上升。
- **提示词催促并行未必提速**：在受控测试中，显式提示 Claude Opus 5.5 使用 subagent 会让它在全部 3 个测试任务上都派发子任务，但在相同 CPU 预算下，只有 1 个任务明显变快。
- 边界：基准规模较小（15 个 CI 修复任务），主要反映代码修复与构建测试类工作负载，不直接等同于高度独立的多文档调研或批量信息抓取。

## 有没有代码

有。评测任务与运行器已开源在 [Scalable-Worlds/sos](https://github.com/Scalable-Worlds/sos)（MIT 协议，Python，2 星，截至 2026-12-31），包含 15 个 Harbor 任务和 `sos` runner。

## 可借鉴的点

不要把「多开 subagent = 更快更省」当成默认前提。在工程流水线里把子任务派发固化进 skill 或系统提示词之前，应结合自身任务结构和机器的 CPU / 并发上限做对照测量，否则很容易付出额外的协调与上下文重复开销，却没有换来真实提速。

相关笔记：[[Harness]]、[[长时间运行Agent的可靠性]]。入口：[[indexes/论文]]、[[indexes/Agent工程]]、[[indexes/Skills]]。
