---
title: llmfit
type: 项目卡
tags:
  - 开源项目
  - 本地推理
  - 模型选型
date: 2026-12-13
updated: 2026-12-13
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/AlexsJones/llmfit
publish: true
repo: https://github.com/AlexsJones/llmfit
license: MIT
stars: 40309
verdict: 本地或私有化部署前做「跑哪个模型、用哪档量化」选型的速查工具，值得长期跟；集群模式还是预览，结果要实测
---

# llmfit

[llmfit](https://github.com/AlexsJones/llmfit) 是一个 Rust 写的命令行和 TUI 工具。它检测本机的 CPU、内存、GPU 和显存，再从上百个开源模型和提供方里，按常见量化档位列出这台机器能跑得动的模型。MIT 许可，星标 40,309，截至 2026-12-13（太平洋时间）；2026-02 建仓，12 月中旬进入 GitHub 日榜。

## 集群模式

新版加了集群模式：指向 Kubernetes 集群、Ray dashboard，或者手写一份 `cluster.toml`，llmfit 会拿当前空闲的 GPU，给某个模型家族里能用 vLLM 部署的各个变体排序，显示张量/流水并行会占用哪些 GPU，并估算能撑多少并发会话。它会挑一种 vLLM 接受的切分方式，没有能放下的切分就直接说明，免得 vLLM 启动时才报错。llmfit 只读集群状态，不启动、不调度任何任务。README 写明 Ray 部分是预览，目前只对模拟的 Ray dashboard 测过。

## 开源范围

整个工具都在仓库里，MIT 许可。它只做选型和容量估算，不负责推理本身。

## 和相邻项目的差别

- 对照 [[Strata]]、[[magnitude]]、[[Basalt]] 这类本地推理运行器和引擎：它们解决「怎么跑」，llmfit 解决「跑什么、放不放得下」，两类工具可以一起用。
- 本地推理这一波让模型和量化档位的选择成了每个想自己部署的人首先要解决的问题，见 [[2026-12-GitHub扫榜]]。

判断：单机部分可以当选型速查直接用；集群容量规划方向有用，但估算准不准要在自己的集群上验证。

品类见 [[indexes/开源项目]]。
