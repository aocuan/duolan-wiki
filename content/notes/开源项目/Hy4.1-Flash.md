---
title: "Hy4.1-Flash"
type: 项目卡
tags:
  - 开源项目
  - 开放权重
  - MoE
  - 多模态
  - 推理优化
date: 2026-12-26
updated: 2026-12-26
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/Tencent-Hunyuan/Hy4.1-flash
  - https://news.ycombinator.com/item?id=51053113
publish: true
repo: https://github.com/Tencent-Hunyuan/Hy4.1-flash
license: Tencent Hy License v1.0（基于 Apache-2.0 修改，含大型 MaaS 商业附加条款）
stars: "95（截至 2026-12-26）"
verdict: 2026 年底「极致推理性价比」多模态 MoE 架构代表样本，值得低成本 Agent 与开源推理网关实测
---

# Hy4.1-Flash

[Tencent-Hunyuan/Hy4.1-flash](https://github.com/Tencent-Hunyuan/Hy4.1-flash)（星标 95，截至 2026-12-26）是腾讯混元开源的高性价比多模态 MoE 模型：总参数 220B（155.5B 主干 + 63.5B Engram + 0.43B ViT + 0.85B DFly2.1），单 token 仅激活约 12B（文本 11.3B + 视觉 0.43B），原生支持图文输入与 1M 上下文窗口，并提供 GGUF 量化版及 vLLM / SGLang 部署方案。

## 架构要点与开源范围

相比上一代 Hy4，主要有三项架构演进：

1. **混合注意力**：稀疏注意力（IndexPool）与滑动窗口注意力（SWA）按 1:3 交错排布，在百万级长上下文下兼顾吞吐。
2. **LatentMoE**：在低维潜在空间执行专家路由，每 token 从 512 个路由专家中激活 16 个并配 1 个共享专家，配合 4 流 iHC（identity Hyper-Connections）残差连接。
3. **Engram N-gram 查表 + 原生投机解码**：用 63.5B 参数的多头哈希 N-gram 嵌入表增强知识记忆，同时内置 5 层 0.85B 的 DFly2.1 drafter，直接复用主模型的 KV Cache 与稀疏索引，在长上下文场景下实现低恒定成本投机解码。

- **开源范围与许可**：权重与推理方案公开发布于 GitHub、Hugging Face 与 ModelScope；采用 **Tencent Hy License v1.0**（基于 Apache-2.0 修改，第 10 条对大型 MaaS 商业服务附带额外商业授权条款，并非纯 Apache-2.0）。

## 和相邻项目的差别

- 与同期开放权重模型（见 [[2026-12-开放权重模型]]）相比，Hy4.1-Flash 把超大查表记忆（Engram）、低维潜空间 MoE 与复用稀疏 KV 索引的原生投机解码整合进单一权重，重点压低长上下文与多模态推理的边际成本；实际 Agent 任务表现仍需在自有工作流上实测验证。

入口：[[indexes/开源项目]]、[[2026-12-开放权重模型]]。
