---
title: TrojanMaxxing：直接改权重给视觉语言模型植入后门
type: 论文笔记
tags:
  - 论文
  - 安全
  - 模型供应链
date: 2026-11-29
updated: 2026-11-29
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://arxiv.org/abs/2611.27425
  - https://news.ycombinator.com/item?id=50689903
publish: true
---

# TrojanMaxxing：直接改权重给视觉语言模型植入后门

[TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space Programming](https://arxiv.org/abs/2611.27425)（Purdue 与 Stony Brook，2026 年 11 月）。

## 论文在做什么

把「权重空间编程」（weight-space programming：由一个大模型读懂另一个网络的权重并直接编辑，不走梯度训练）用在攻击上：只给一句自然语言写的目标，就能一次性往视觉语言模型里写进后门。

## 主张与边界

以前植入后门通常要投毒数据或做微调，这类方法降低了门槛，也不留下训练痕迹。论文的具体成功率和适用模型范围以原文为准。

## 可借鉴的点

- 使用开源或第三方的视觉语言模型权重、LoRA 时，来源校验（哈希、签名、可信发布方）和上线前的行为测试比以往更重要。
- 只看基准分数发现不了这种后门。
- 和 [[Chat-Template投毒]] 一起看：模型文件里的权重和模板都可能成为攻击载体。

入口：[[indexes/论文]]。
