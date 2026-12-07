---
title: DR Tulu 2
type: 项目卡
tags:
  - 开源项目
  - deep-research
  - 检索
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.02821
  - https://allenai.org/blog/dr-tulu2
  - https://huggingface.co/allenai/DR-Tulu2-4B
  - https://github.com/allenai/dr-tulu2
publish: true
repo: https://github.com/allenai/dr-tulu2
license: Apache-2.0
stars: 92
verdict: 小模型加强化学习做 deep research 的全开源样本，训练用本地模拟搜索环境、可复现；分数是 Ai2 自报，待第三方复测
---

# DR Tulu 2

[DR Tulu 2](https://allenai.org/blog/dr-tulu2) 是 Ai2 在 2026-12-01 发布的开源 deep research agent，模型 DR-Tulu2-4B 基于 Qwen3.5-4B，会多轮搜索、读文档、调用搜索和终端类工具，最后给出短答案或长报告。代码和模型许可证 Apache-2.0；仓库星标 92（截至 2026-12-06，太平洋时间），刚发布，热度还很低。

## 做法

- 模型卡写明：直接在 Qwen3.5-4B 上做强化学习，没有 SFT，也不蒸馏教师模型；训练上下文 128K，每次 rollout 最多 150 次工具调用。
- 论文提出 DR-Anything 框架：给定文档集合，用 deep research agent 合成问题和验证器，并构建本地模拟搜索环境，覆盖通用网页、金融和科学三个领域。本地检索让每次 rollout 的搜索等待时间降到约 1/233，也省掉逐次调用搜索 API 的费用。
- 论文称模拟环境和真实搜索训练之间没有观察到差距（sim-to-real gap）。

## 结果（自报）

- Ai2 称 DR-Tulu2-4B 在 10 个基准中的 9 个上超过其他开源 deep research agent；模型卡给出十个基准平均 49.3，比起点模型在每个基准上高 5.7 到 28.2 分。
- 论文称它比体量约 10 倍的专用 agent 更好，与大约 100 倍体量的通用模型相当。

## 判断

「小模型 + 强化学习，学会何时检索、检索几轮」又多了一个全开源样本，而且训练环境可以离线复现，不依赖搜索 API。分数以第三方复测为准。概念背景见 [[Agentic搜索]]、[[RAG与检索手段]]。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
