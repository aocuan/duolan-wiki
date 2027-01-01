---
title: 共享决策本体：换了 agent，决策会不会跟着变
type: 论文笔记
tags:
  - 论文
  - 本体
  - 决策
date: 2027-01-01
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 企业本体
sources:
  - https://arxiv.org/abs/2612.48057
publish: true
---

# 共享决策本体：换了 agent，决策会不会跟着变

*Does the Decision Change When the Agent Does? A Shared Decision Ontology for LLM Agents*（[arXiv:2612.48057](https://arxiv.org/abs/2612.48057)，2026-12-30 提交，Viet-Cuong Huynh、Han Vu、Phat Nguyen、Tai Huynh）。

## 论文在做什么

组织往往让多个模型和 agent 框架同时对接同一套业务系统，而且经常更换。每个 agent 以自己的形式拿到决定业务判断的知识（提示词、文档等），于是同一个案子换一个 agent 就可能判得不一样。

作者提出「写一次、多个 agent 共用」的**共享决策本体**：

- 用 DMN（Decision Model and Notation）的需求图描述一个决策，并为每个节点写明由 agent、规则还是人来决定；
- 任何 agent 都通过 MCP 读取本体，只提交**类型化提案**（typed proposals）；
- 由一个独立于 agent 的**确定性内核**执行规则、做出裁决并留下记录。

这样一来，更换 agent 只能通过留给 agent 的那些节点影响决策。

## 主张与边界

四组研究：SOPBench 上 17 个模型和 tau²-bench 上 4 个模型的公开运行记录（对照由 agent 起草的规则重放）、4 个 agent 处理 200 个 Apache Jira 缺陷、3 个 agent 处理 207 条企业审批（论文自报）：

- 规则覆盖到的情形，agent 结论趋于一致：17 个模型的策略违规率从 3.4%–38.7% 降到 0.6%–1.7%；Jira 优先级一致性 κ 从 0.27 升到 0.82。
- 规则没覆盖到的情形，agent 既不会更安全，也不会更准。
- 内核修不了 agent 报错的事实：审批场景里仍有一个 agent 在 28.5% 的案例上和参考结论不同。
- 大部分收益来自「让 agent 读本体」本身；用同一套规则做外置闸门，错误率和内核持平。内核多给的是一份不依赖 agent 的保证、记录和可重放。
- 薄弱点在共享知识本身：296 份由 agent 起草、通过全部自动检查的规则包里，仍有 31 份是错的。

## 可借鉴的点

这篇给「[[操作本体]] + 确定性动作内核」对比「规则散在提示词和文档里」提供了清楚的实证：决定一致性的不是换哪个模型，而是把确定性规则、裁决和审计从 agent 里抽出来；同时，AI 起草的规则本身仍需要人审。和 [[规则判定与状态登记]]、[[Ontology-MCP模式]]、[[The-Ontology-Bound]]、[[决策模型检索]] 一起看。

入口：[[indexes/论文]]、[[indexes/企业知识与本体]]。
