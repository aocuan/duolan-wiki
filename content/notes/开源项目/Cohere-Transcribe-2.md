---
title: Cohere Transcribe 2
type: 项目卡
tags:
  - 开源项目
  - 语音识别
  - 开放权重
date: 2026-12-07
updated: 2026-12-07
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://cohere.com/blog/transcribe-2
  - https://huggingface.co/CohereLabs/cohere-transcribe-2.0
  - https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano
  - https://news.ycombinator.com/item?id=50799662
publish: true
repo: https://huggingface.co/CohereLabs/cohere-transcribe-2.0
license: Apache-2.0
stars: 无（权重发布在 Hugging Face）
verdict: Apache-2.0 的开放权重语音识别模型，2B 主模型加 450M Nano；自托管 ASR 选型时值得和 Whisper 系一起测，准确率排名为官方说法
---

# Cohere Transcribe 2

Cohere 在 2026-12-07 发布的开放权重语音识别（ASR）模型，[官方博客](https://cohere.com/blog/transcribe-2) 和 Hugging Face 模型卡写明许可证 Apache-2.0。

## 开源范围

- [Transcribe 2](https://huggingface.co/CohereLabs/cohere-transcribe-2.0)：2B 参数，支持中文、英文、日文、韩文等 14 种语言，是 2026-03 初代 Transcribe 的后继。
- [Transcribe 2 Nano](https://huggingface.co/CohereLabs/cohere-transcribe-2.0-nano)：450M 参数，功能相同，面向端侧和低延迟场景。
- 两个模型都另有 vLLM 版本的权重，可以直接服务化部署。
- 新增能力：词级时间戳、自动语种识别、逐字稿或清洗稿两种输出，也可以做强制对齐。

## 判断

- 官方称 Transcribe 2 是 Open ASR Leaderboard 上最准确的开放权重模型，并称离线处理和 vLLM 服务吞吐都有提升。这些是官方说法，没有看到独立复测。
- 字幕、会议纪要、语音 agent 输入这类自托管场景，可以把它和 Whisper 系一起在自己的音频上评估。Apache-2.0 对商用友好。
- Hacker News 上有讨论，热度不代表效果。

入口：[[indexes/开源项目]]。
