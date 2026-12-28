---
title: "MemAP：把 Agent 记忆当程序执行，而不是当上下文重读"
type: 论文笔记
tags:
  - 论文
  - Agent记忆
  - RAG
date: 2026-12-28
updated: 2026-12-28
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.38570
  - https://github.com/MemoryAsProgram/MemAP-code
publish: true
---

# MemAP：把 Agent 记忆当程序执行，而不是当上下文重读

MemAP（*Memory as Program: Should Agents Run Their Experience Instead of Rereading It?*，[arXiv:2612.38570](https://arxiv.org/abs/2612.38570)，ICLR 2027）指出，很多 agent 记忆系统把检索到的记忆放进上下文，至于它怎样影响动作选择，全交给模型自己理解。这样用的记忆只是建议：它提示该做什么，却不明确决定哪些动作可以做、候选动作值多少。

## 论文在做什么

MemAP 把 agent 的控制策略写成由累积经验配置的可执行程序。记忆轨迹通过一个可编程的符号接口暴露给程序，程序可以比较决策上下文并使用对应的反馈。执行时，程序检索可迁移的经验，按历史回报计算动作价值，并强制执行可行性约束；回报依据不足时，按新颖度引导探索。交互反馈只更新程序状态，改变已存经验适用的范围和它对后续决策的影响，不改程序定义。

## 主张与边界

- 论文自报在 WebArena 上用 GPT-4o 达到 61.9% 的成功率，整体成功率优于所评测的基于记忆的基线；用 GPT-5 达到 68.7%。
- 消融显示，“执行同样的经验”优于“在上下文里复用”，程序状态的自适应进一步提高成功率。
- 记忆规模最大时，可迁移先例检索的 Hit@5 是 A-MEM 的两倍；把固定的源站点记忆复用到未见过的真实网站上，成功率更高、成功轨迹更短。

以上数字均为作者自报，尚待复现。

## 有没有代码

部分公开。[MemoryAsProgram/MemAP-code](https://github.com/MemoryAsProgram/MemAP-code) 的 README 说明目前只包含框架：模块结构、类、数据结构和公开函数签名；函数体抛出 `NotImplementedError`，提示词和内部辅助函数没有包含。仓库未标注许可证。

## 可借鉴的点

这是 agent 记忆从“存什么、怎么检索”走向“检索结果如何硬约束动作”的一个代表。设计 agent 记忆时，可以区分两层：记忆作为给模型看的参考，和记忆作为决定动作是否允许、如何打分的规则。相关记忆研究见 [[事件日志即记忆]]、[[AgentForgetBench]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
