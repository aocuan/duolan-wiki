---
title: "FISA：迭代与 Agentic RAG 的停止决策资源耗尽攻击"
type: 论文笔记
tags:
  - 论文
  - RAG
  - agent安全
date: 2026-12-23
updated: 2026-12-24
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.30341
publish: true
---

# FISA：迭代与 Agentic RAG 的停止决策资源耗尽攻击

论文 *Uninterrupted Retrievals: Depleting Resources in Retrieval-Augmented Generation*（[arXiv:2612.30341](https://arxiv.org/abs/2612.30341)）指出：迭代 RAG 与 [[Agentic搜索]] 通常把「何时停止检索」交给模型自己输出决定，这一设计在面向公网的线上服务中构成明确的资源耗尽（DoS）攻击面。

## 论文在做什么

作者提出纯查询侧攻击 **FISA（Forced-Iteration State Attack）**：攻击者无需篡改语料库或系统提示词，仅通过构造输入查询即可诱导模型扣留终止信号，把单次请求膨胀为数十轮检索与模型调用。由于常规限流只限制请求频率而非单次请求消耗的计算量，这类攻击可以绕过常规 API 限流。

实验显示，FISA 的表面形式变体（如 FISA-SD、FISA-GSD）会破坏终止信号解析，将检索步数拉高最多 4.04×、服务端延迟拉高 3.85×，并压制 79%–99% 的有效回答；其 schema 合规变体（FISA-DV）还能在 9 组配置中的 7 组里让系统无法作答。

## 主张与边界

- 作者证明漏洞根源在于将停止决策完全耦合在模型输出上，仅靠语法受限解码无法根治。
- 作为防御，论文提出 **Semantic Entropy Guard**：在模型外部监测每轮检索是否带来了实质语义进展，以平均 4.26 ms/步的开销和 0.35% 的误报率消除了 65.78% 的攻击开销。
- 防御仍需与硬步数/硬预算上限配合使用，单一语义进展阈值不能完全替代确定性熔断。

## 有没有代码

论文摘要未列出公开代码仓库链接。

## 可借鉴的点

当迭代 RAG 或 Agentic Search 走向线上服务时，「何时停止检索」不仅是效果与成本优化问题，也是安全边界问题。工程上应遵循 [[Agent安全分层]] 的原则，把终止判定从纯模型输出拆出来，增加独立于模型的语义进展监控与步数/预算兜底。

相关主题见 [[Agentic搜索]]、[[Agent安全分层]]、[[indexes/RAG检索]]、[[indexes/论文]]。
