---
title: "oMLX"
type: 项目卡
tags:
  - 开源项目
  - 本地推理
  - Apple-Silicon
  - KV-Cache
date: 2026-12-26
updated: 2026-12-26
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/jundot/omlx
publish: true
repo: https://github.com/jundot/omlx
license: Apache-2.0
stars: "26,320（截至 2026-12-26）"
verdict: Mac 端本地 Agent 长上下文推理基础设施的高完成度样本，适合追求低延迟 KV 复用的开发者跟踪
---

# oMLX

[jundot/omlx](https://github.com/jundot/omlx)（Python / MLX，Apache-2.0 许可，星标 26,320，截至 2026-12-26）是面向 Apple Silicon（M1–M5）深度优化的本地大模型推理服务器，可通过 macOS 菜单栏应用或 Homebrew / CLI 管理，提供 OpenAI 兼容接口与离线 Web 管理面板，同时支持文本 LLM、VLM、OCR、Embedding 与 Reranker 模型。

## 核心能力与开源范围

- **Continuous Batching + 分层 KV Cache**：将 KV Cache 拆分为内存热层与 SSD 冷层，持久化复用前缀上下文，解决本地跑长上下文编码 Agent 时每次微调上下文都要重算 prefill 的痛点。
- **原生 Metal 算子与实验性多机分片**：针对 GLM-5.2、MiniMax M3、Qwen3.5 等新架构提供原生 Metal 定制算子（官方实测 M3 Ultra 上预填充提速可达约 30 倍），并开始实验性支持多台不等内存 Mac 通过 Ring / Thunderbolt RDMA 分片推理。
- **开源范围**：完整推理服务、CLI 与管理面板以 Apache-2.0 协议开源。

## 和相邻项目的差别

- 对照 Ollama / LM Studio：主流桌面运行器胜在上手简单，但在长上下文 KV 持久化、连续批处理与多模态/重排模型同服管理上可控性偏弱；oMLX 直接把 SSD 级 KV 缓存做成开箱即用的桌面基础设施，更契合本地运行 Claude Code、[[OpenCode]]、Codex 等编码 Agent 的工作流。
- 对照 [[Basalt]] 与 [[magnitude]]：[[Basalt]] 专注 NVIDIA Blackwell 的本地 MoE 推理，[[magnitude]] 侧重跨显存/内存/SSD 分摊通用硬件内存墙；oMLX 专注 Apple Silicon 生态与日常桌面可用性。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
