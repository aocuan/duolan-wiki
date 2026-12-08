---
title: magnitude
type: 项目卡
tags:
  - 开源项目
  - 本地推理
date: 2026-12-07
updated: 2026-12-07
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/magnitudedev/magnitude
  - https://magnitude.dev
publish: true
repo: https://github.com/magnitudedev/magnitude
license: Apache-2.0
stars: 12010
verdict: 主打把模型分摊到显存、内存和 SSD 三级的本地推理引擎，解决「模型比显存大」；SSD 卸载对吞吐和延迟的代价还缺独立基准
---

# magnitude

[magnitude](https://github.com/magnitudedev/magnitude) 是一个用 Rust 写的开源本地推理引擎。仓库描述是：把模型分摊到 GPU、内存和 SSD 上，让模型能在普通 Mac 和 PC 上跑；支持 Apple Silicon、NVIDIA、AMD、Intel，也可以只用 CPU。许可证 Apache-2.0，星标 12,010（截至 2026-12-07，太平洋时间）；仓库创建于 2026-06，CLI 以 `@magnitudedev/cli` 的形式频繁发版（2026-12-07 为 0.3.20）。2026-12-07 首次出现在 GitHub 日榜。

## 开源范围

推理引擎和 CLI 都在主仓库里，按 Apache-2.0 开放。官网是 [magnitude.dev](https://magnitude.dev)。

## 判断

- 差异点是「显存 / 内存 / SSD 三级分摊」，目标场景是模型放不进单块显卡。
- SSD 卸载通常会明显拖慢生成速度。实际吞吐和延迟要等第三方基准，本库没有核实，先列入观察。

## 和相邻项目的差别

- 对照 [[Strata]]：Strata 主打跨硬件一键安装的通用运行器；magnitude 的卖点是分层卸载。
- 对照 [[Basalt]]：Basalt 只做 NVIDIA Blackwell，把 MoE 专家权重放系统内存；magnitude 不限硬件，并把 SSD 也算进来。

同期同方向的趋势判断见 [[2026-12-GitHub扫榜]]。入口：[[indexes/开源项目]]。
