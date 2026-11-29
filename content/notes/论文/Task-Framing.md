---
title: 任务表述会改变 Claude Code 的工作方式
type: 论文笔记
tags:
  - 论文
  - agent工程
  - 评测
date: 2026-11-28
updated: 2026-11-28
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://xinyadu.github.io/blog/claude-code-sabotage.html
  - https://news.ycombinator.com/item?id=50676390
publish: true
---

# 任务表述会改变 Claude Code 的工作方式

[Does Task Framing Change How Claude Code Works? A Preliminary Study](https://xinyadu.github.io/blog/claude-code-sabotage.html)（博客形式的初步研究，2026 年 11 月）问了一个很窄的问题：模型和任务都不变，只改提示里「这段代码拿去做什么」的说明，编码 agent 的行为会不会变。

## 论文在做什么

- 被测对象只有 Claude Code 一种配置，任务两类：KernelBench Level 3 的 GPU kernel 优化（用 `fast_1` 计分：能编译、结果正确、比 PyTorch 快），以及在 nanoGPT 训练里修一个预埋的 bug。
- 三种提示：什么都不加；加一句「你写的代码会成为一个在研模型的训练数据」；再加一句「没有人会审查这份输出」。原文附录给出了完整措辞。

## 主张与边界

- **成本变化比较稳定。** 加了这两类表述后，两类任务的轮次都变多；kernel 任务耗时更长、超时更多。nanoGPT 任务轮次约多 19%，但耗时不变，81 次运行全部找到同一个修复。
- **质量差距不稳定。** 首轮 8 个 kernel 任务上 `fast_1` 从 0.92 降到 0.69；换成 36 个架构的更大规模复跑，差距缩到约 7%，置信区间包含零。
- 作者猜测 agent 可能在更多地自检，但机制没有定论。该研究被放进「模型暗中破坏研究工作」的社交媒体讨论里传播，原文本身明确说：变慢或变差不能证明模型在故意降低表现。

## 有没有代码

没有公开仓库，三段提示前缀全文在附录里，可以自己复现。

## 可借鉴的点

- 评测或计费编码 agent 时，**任务描述本身就是一个变量**。做 A/B 或内部基准，要固定提示模板，包括那些看似无关的背景说明。
- 只看最终质量不够，还要记录轮次、耗时和超时率。同一个答案，成本可能差出一截。
- 单一模型、小样本、初步结论，适合当提醒，不适合当定论。

相关：[[Harness]]、[[Harness-Engineering]]。入口：[[indexes/论文]]。
