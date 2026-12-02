---
title: MExAS：测 agent 能不能把相关文档找全
type: 论文笔记
tags:
  - 论文
  - RAG
  - 检索
  - 评测
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2611.41869
  - https://github.com/davidzhangsan/MExAS
  - https://huggingface.co/datasets/CogComp/MExAS
publish: true
---

# MExAS：测 agent 能不能把相关文档找全

[MExAS: Measuring Exhaustive Agentic Search](https://arxiv.org/abs/2611.41869)（2026 年 11 月，宾夕法尼亚大学 Dan Roth 组）。

## 论文在做什么

以往的 agentic search 评测多是「找到答案就算对」。MExAS 测的是另一件事：在大规模语料里把**所有**相关文档找出来。例如找出所有与某种不良反应相关的药物文献，或所有引用了某组判例的法院意见。这类任务在法律、医疗里漏一条就可能出事。

基准覆盖事实核查、编程、法律、医学四个领域的 10 个语料，评测对象是用 Codex 和 Claude Code harness 搭的前沿搜索 agent。

## 主张与边界

- 所有 agent 都表现吃力，最好的 Opus 5.5 也只有 64.4% F1。
- 更值得注意的是行为问题：Codex agent 即使只看了不到一半语料，也很少承认结果可能不全。
- 只评了基于两种编码 agent harness 的搜索 agent，其他检索架构（例如专门的穷举流水线）不在范围内。

## 有没有代码

有。[评测代码](https://github.com/davidzhangsan/MExAS)（MIT）包括工作区构建、官方打分器和「文档暴露度」评测；数据在 [Hugging Face](https://huggingface.co/datasets/CogComp/MExAS)。

## 可借鉴的点

- agentic search 的评测要补上「召回是否完整」和「是否诚实报告不完整」两项，不能只看单答案准确率。
- 需要穷举的场景，不要只靠 agent 自己判断「找够了」；要么给出语料覆盖率等可核对的指标，要么让 agent 在输出里明确写出没看过的范围。
- 和 [[ScholarCatalyst]] 一样，属于「agentic search 不是在所有任务上都更强」的证据，见 [[Agentic搜索]]。

综述见 [[RAG与检索手段]]。入口：[[indexes/论文]]、[[indexes/RAG检索]]。
