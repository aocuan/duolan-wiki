---
title: Strata
type: 项目卡
tags:
  - 开源项目
  - 本地推理
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/Niko1221/Strata
publish: true
repo: https://github.com/Niko1221/Strata
license: MIT
stars: 54433
verdict: 面向普通电脑的一键本地大模型运行器，热度很高；引擎是自研还是包装现有后端、跨硬件的实际性能，都还没有独立验证
---

# Strata

[Strata](https://github.com/Niko1221/Strata) 是一个本地大模型运行工具：Windows、Linux、Mac 一键安装，自带推理引擎和桌面应用，目标是让消费级硬件也能跑较大的模型，做聊天、写代码和处理图片，不需要账号。仓库描述写明引擎支持 Intel、AMD、NVIDIA 和 Apple 硬件。许可证 MIT，星标 54,433（截至 2026-12-06，太平洋时间）；仓库创建于 2026-09-24，2026-12 初连续出现在 GitHub 日榜。

## 开源范围

整个仓库按 MIT 开放，README 提供多种语言版本。它为 Qwen 等 MoE 模型打包了按显存分档的量化包（例如按 12、24、32 GiB 显卡分档），也引用 Unsloth、ISTA-DASLab 等第三方量化。安装器会按显卡下载对应引擎。

## 还没弄清的地方

- 星标只代表热度。README 没有明确说推理引擎是自研还是包装 llama.cpp 一类现有后端，这一点本库没有核实，不要当成「独立引擎」引用。
- 跨 Intel、AMD、NVIDIA、Apple 的实际性能没有看到第三方对比。

## 和相邻项目的差别

- 对照 [[Basalt]]：Basalt 只做 NVIDIA Blackwell 一条窄路线；Strata 走跨厂商、一键安装的通用路线。
- 定位上和 Ollama、LM Studio 这类本机运行器重叠，卖点是「更大模型、更低硬件门槛」。

同期同方向的趋势判断见 [[2026-12-GitHub扫榜]]。入口：[[indexes/开源项目]]。
