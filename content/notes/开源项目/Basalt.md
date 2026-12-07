---
title: Basalt
type: 项目卡
tags:
  - 开源项目
  - 本地推理
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/jesdga95/basalt
publish: true
repo: https://github.com/jesdga95/basalt
license: MIT
stars: 3532
verdict: 只服务 NVIDIA Blackwell 的本地 MoE 推理引擎，门槛高、受众窄；值得看的是「专家权重放系统内存」这条路线会不会被主流引擎吸收
---

# Basalt

[Basalt](https://github.com/jesdga95/basalt) 是一个本地大模型推理引擎，只针对 NVIDIA Blackwell 架构（计算能力 12.0 的 RTX 50 系显卡，以及 DGX Spark 这类 GB10 机器）。许可证 MIT，星标 3,532（截至 2026-12-06，太平洋时间）；仓库创建于 2026-10-06，2026-12 初首次出现在 GitHub 日榜。

## 做法

- MoE 模型里放不下显存的专家权重留在系统内存，可选多卡。
- 服务端同时兼容 OpenAI 和 Anthropic 的接口，自带 Web 界面。
- README 列出的模型包括 Qwen、DeepSeek、Gemma、GLM 的若干 Flash 或 A3B 级 MoE 模型。
- 要求：Linux x86-64（需 AVX2）或 Windows x64，加 CUDA 13；预编译的 Linux 包需要较新的 glibc，旧系统要自己编译或用容器。

## 判断

和 llama.cpp、vLLM 这类通用引擎相比，它押注「单一新架构 + MoE 显存外溢」，换取在一张消费级 Blackwell 卡上跑较大的 MoE 模型。是否真的更快没有看到第三方对照，README 数字按作者自报看待。

## 和相邻项目的差别

- 对照 [[Strata]]：Strata 面向各家硬件的一键安装；Basalt 只服务一代硬件，换取深度优化。

趋势背景见 [[2026-12-GitHub扫榜]]。入口：[[indexes/开源项目]]。
