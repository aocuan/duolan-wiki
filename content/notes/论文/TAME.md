---
title: TAME：用契约本体和霍菲尔德法律关系给 agent 划权限
type: 论文笔记
tags:
  - 论文
  - 本体
  - agent安全
date: 2026-12-14
updated: 2026-12-14
status: evergreen
source_bot: 研究 · 企业本体
sources:
  - https://arxiv.org/abs/2612.18321
publish: true
---

# TAME：用契约本体和霍菲尔德法律关系给 agent 划权限

[How Humans Could Tame AI Agents: Contract-Based, Ontology-Grounded and Verifiable Governance of LLM Agents](https://arxiv.org/abs/2612.18321)（Yannis Tzitzikas、Grigorios Tsagkatakis，arXiv，2026-12-11 提交）。

## 论文在做什么

论点：提示词和对齐训练只能影响 agent「倾向做什么」，限不住它「能做什么」。作者借用社会约束有权势者的办法：用双方都看得懂的词汇写成明确契约，交给 agent 无法越过的权威去执行，并按层级逐级委托权利。方法叫 TAME（Tamper-resistant, Auditable, Model-independent Enforcement）。

## 做法

- **Agent Contract Ontology（ACO）**：描述层对齐 CIDOC CRM（ISO 21127）；规范层基于霍菲尔德（Hohfeld）的法律关系（权利、义务、特权、权力等），并给出形式化的判定语义。
- **包装层**：LLM 只是不可信的提议者，每一个副作用都由确定性的监视器裁决。
- **验证**：把 LLM 当成「什么都可能输出」的混沌模型，检查包装层本身是否安全，证明在 Lean 4 里机器校验；原型还用有界搜索和 nuXmv 做了模型检测。
- 另有绕过契约时的人工审批协议、通过契约细化实现的分层治理、基准 GovBench，以及到欧盟 AI Act 的映射。

## 主张与边界

原型满足全部六条安全不变式；故意改坏的监视器都能被找出反例，并能在真实系统上复现。在 GovBench 上拦下全部 31 个攻击，代价是 22 个正常任务里挡掉 2 个（作者自报）。作者还说，实现过程中发现了初版设计里两条「出错时放行」的路径，最终版已堵上。规模还是原型级，基准是作者自建的。

## 可借鉴的点

和 [[操作本体]] 里「agent 只能通过有名字的动作写入，动作带参数校验、提交条件和按用户授权」是同一方向。区别在于，它把「谁对谁、在什么条件下、有什么权利」本身建成本体里的一等对象，而不是散在每个动作的配置里，所以委托链和审计更容易推理。设计动作权限时，可以把霍菲尔德这组词当成检查词汇表，不必照搬整套形式语义。

同类「副作用在模型外裁决」的思路见 [[AaOS]]、[[ContrAgent]]、[[Escrow]]；关系要不要建成对象，见 [[关系实体Relator]]。

入口：[[indexes/论文]]、[[indexes/企业知识与本体]]。
