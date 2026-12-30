---
title: "Marlin"
type: 项目卡
tags:
  - 开源项目
  - 小模型
  - 端侧推理
date: 2026-12-30
updated: 2026-12-30
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/simeronAI/marlin
  - https://arxiv.org/abs/2612.39723
publish: true
repo: https://github.com/simeronAI/marlin
license: Apache-2.0
stars: "253（截至 2026-12-30）"
verdict: "循环语言模型 + 无参数循环 KV 记忆的开源实现，4B–9B 端侧模型值得跟踪；成绩为作者自报"
---

# Marlin

[Marlin](https://github.com/simeronAI/marlin)（包名 `marlin-kv`）是 Simeron Technologies 开源的 PyTorch 库、评测套件和模型家族，对应论文 *Marlin: Recurrent KV Memory for Looped Language Models*（[arXiv:2612.39723](https://arxiv.org/abs/2612.39723)）。许可证 Apache-2.0，星标 253，截至 2026-12-30。

## 它在做什么

循环语言模型（looped LM）把同一组 Transformer 块重复跑多轮，用测试时的「深度」换推理能力，但论文指出，这类模型在没有思维链时做不好没见过的两跳问题。Marlin 给它加了一种不增加参数的循环 KV 记忆：把隐藏状态投影成输入词向量的 top-k 凸组合，放进起始 token 之后的固定槽位，供后面几轮读取。论文报告，短暂微调后四个开放权重循环模型在未见过的两跳题上准确率超过 95%；在 GSM8K、CRUXEval 上固定槽位仍会饱和。

## 模型与成绩（作者自报）

README 在统一的零样本、贪心、不开思考的设置下（Marlin 用 `B=512` 有界槽位）评测六项基准（GPQA Diamond、MATH-500、HumanEval、MBPP、IFEval、LiveCodeBench v6）：

- **Marlin-4B**（基于 Qwen3.5-4B，4-bit 约 2.6 GB，256K 上下文）：六项均分 66.0%，Apple M4 Max 上解码 114.9 tok/s，作者称超过 Devstral Small 2 24B、Phi-4 14B 等更大模型。
- **Marlin-4B-Dory**（基于 NVIDIA Dory 2.0-4B，无外部教师纯自蒸馏）：`K=2` 下 MATH-500 从 21.4% 提到 70.0%。
- **Marlin-9B**（4-bit 约 5.3 GB）：可直接替换 `k=1` 权重，GPQA Diamond 62.1%，比基座高 12.6 个百分点。

仓库在 `eval_results/` 里放了原始 JSON 日志，表格都能追溯到原始记录，复现门槛比只给分数的模型发布低。

## 判断

「循环计算 + 有界 KV 记忆」是 4B–9B 端侧小模型提升推理深度的一条务实路线。以上成绩都是作者自报，且是贪心单次评测；用在本地 agent 子任务或路由前，要自己测长上下文和工具调用的稳定性。开放权重模型的整体走势见 [[2026-12-开放权重模型]]。

入口：[[indexes/开源项目]]。
