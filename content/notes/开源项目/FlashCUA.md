---
title: FlashCUA
type: 项目卡
tags:
  - 开源项目
  - computer-use
  - Personal-Agent
date: 2026-12-23
updated: 2026-12-23
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://cmu-l3.github.io/blog/2026/flashcua/
  - https://github.com/Pranjal2041/flashcua
publish: true
repo: https://github.com/Pranjal2041/flashcua
license: 未附标准开源许可证
stars: 81
verdict: 用工程优化证明开源 VLM 无需重训也能做到 ~100ms 实时 computer-use，但依赖高端 GPU 且尚未挂标准开源许可证
---

# FlashCUA

[FlashCUA](https://github.com/Pranjal2041/flashcua) 是卡内基梅隆大学（CMU）开源的实时 computer-use 推理与交互栈（定制 vLLM fork + Mac 客户端），主打不重新训练模型，直接把现成开源 VLM 改造成类似 OpenAI Skydive 的实时桌面操作代理。星标 81，统计截至 2026-12-23（太平洋时间）；仓库目前尚未附带标准开源许可证文件。

## 开源范围

已公开定制 vLLM 推理服务端与 macOS 客户端代码，全栈可自部署、不依赖闭源云。在单张 B300 GPU 上运行 Qwen4-35B-A3B 时，作者实测从截屏到动作的端到端延迟约 100ms；在 Human Benchmark Aim Trainer 30 目标测试中平均每目标 219ms，约为 OpenAI Skydive（504ms）的 2 倍速。代价是准确率仍有差距：OSWorld-50 得分 75.8%，低于前沿模型约 12 个百分点。

项目核心价值在于用工程实测证伪了「LLM 天生太慢、做不了实时 computer-use」的直觉：瓶颈主要来自高冗余截图 token 编码、长结构化工具语法以及截屏、网络与调度的串行开销。

## 和相邻项目的差别

- 对照 [[Freefall]]：Freefall 走本机「规划模型 + 快速决策模型」分工并加本地安全门，强调零门槛在个人电脑运行；FlashCUA 聚焦把单一开源 VLM 的端到端视觉操作延迟压到百毫秒级，对高端 GPU 算力依赖更重。
- 对照 [[NOCA]]：NOCA 解决的是 computer-use 的外部确定性安全边界与凭据隔离；FlashCUA 解决的是推理与交互延迟，两者处于不同层。

品类对照见 [[Personal-Agent品类对照]]，项目总表见 [[indexes/开源项目]]。
