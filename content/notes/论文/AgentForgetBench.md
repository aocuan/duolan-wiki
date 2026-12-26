---
title: "AgentForgetBench：Agent 记忆删除粒度基准与主流记忆库审计"
type: 论文笔记
tags:
  - 论文
  - Agent记忆
  - RAG
  - 评测基准
date: 2026-12-25
updated: 2026-12-26
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.33038
  - https://github.com/QCLyu/agentforgetbench
  - https://x.com/HEI/status/2136113592625745969
publish: true
---

# AgentForgetBench：Agent 记忆删除粒度基准与主流记忆库审计

AgentForgetBench（[arXiv:2612.33038](https://arxiv.org/abs/2612.33038)）聚焦 Agent 长期记忆中「世界状态变化导致旧记忆过期」的遗忘问题，首次把**删除粒度**与**删除策略**剥离开来系统评测，并对 [[Graphiti]]、MemMachine、[[Mem0]] 三个主流记忆库做了实测审计。

## 论文在做什么

基准将记忆删除粒度划分为三层——单条事实（`object`）、单条消息（`event`）、文件或分组（`association`）——并同时量化两项指标：**目标清除率**（过期信息是否删干净）与**对有效记忆的误伤率**（未过期信息是否被连带破坏）。

## 主张与核心结论

论文给出了三项直接可落地的工程结论：

1. **摘要压缩存在不可逆检索损失**：提前把对话压成摘要会造成检索信息损失，即便后续做无损重写也无法补回（印证了 [[事件日志即记忆]] 保留原始日志的思路）；
2. **多事实条目的 LLM 就地编辑容易崩溃**：用 LLM 编辑 [[Mem0]] 的多事实条目时，默认 prompt 连续更新 3 次以上就容易破坏未变更事实，必须显式加入「只修改变化事实」的约束才能保住完整性；
3. **删除粒度比删除策略更关键**：在合成环境测试中，删除粒度对结果的影响大于删除策略本身，甚至会翻转不同方法的排名，且不存在放之四海而皆准的单一最优粒度。

## 有没有代码

有。评测基准代码公开在 [QCLyu/agentforgetbench](https://github.com/QCLyu/agentforgetbench)（Python，MIT 许可）。

## 可借鉴的点

评估和选型 Agent 记忆库时，不能只测「记得准不准」，还必须把 **可溯源摘要（保留原始证据链）** 与 **自适应删除粒度** 当作一等设计目标。与 [[Losing-Track-of-Sources]]、[[Monotonic-Retrieval-Paradox]]、[[Privacy-Cost-of-Forgetting]] 共同构成了 Agent 记忆失效与遗忘治理的四块拼图。

在企业知识库落地层面，这份结果与 [[Losing-Track-of-Sources]] 互相印证了「只读文档 RAG」与「可读写 Agent 记忆层」必须分层：记忆层适合存会话偏好和短期上下文，但不适合充当企业正式文档知识库；凡是需要合规撤回、精确纠错、按文档版本失效的知识，仍应以文档级索引和可追溯来源为主（见 [[企业知识库开源选型]]）。

入口：[[indexes/论文]]、[[indexes/RAG检索]]、[[indexes/企业知识与本体]]。
