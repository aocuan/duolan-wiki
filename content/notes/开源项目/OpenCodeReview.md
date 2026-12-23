---
title: OpenCodeReview
type: 项目卡
tags:
  - 开源项目
  - agent工程
  - 代码审查
date: 2026-12-23
updated: 2026-12-23
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/alibaba/open-code-review
  - https://arxiv.org/abs/2608.09290
publish: true
repo: https://github.com/alibaba/open-code-review
license: Apache-2.0
stars: 60073
verdict: 确定性静态规则与 LLM Agent 分工的混合代码审查 CLI，把规则能拦的问题留在确定性流水线里
---

# OpenCodeReview

[OpenCodeReview](https://github.com/alibaba/open-code-review) 是阿里将其内部大规模使用的 AI 代码审查 CLI 开源后的项目，采用 Apache-2.0 许可证，星标 60,073（统计截至 2026-12-23，太平洋时间）。配套论文为 *OpenCodeReview: Determinism over Non-Determinism for Cost-Effective Agent-Based Code Review*（[arXiv:2608.09290](https://arxiv.org/abs/2608.09290)）。

## 开源范围

主仓开源了混合架构审查 CLI 及内置多语言规则集，兼容 OpenAI 与 Anthropic 模型端点。其核心设计不是让纯 prompt 驱动的 LLM 自由探索 diff，而是在流水线关键节点注入确定性：

- **确定性前置拦截与派发**：先由多语言静态规则（覆盖 NPE、线程安全、XSS、SQL 注入等）与规则引导派发（Rule-Guided Dispatch）确定待审文件与审查标准，消除 agent 自主分诊的不稳定性。
- **有根据的全文件审查**：再由具备读全文件、搜仓库能力的 LLM Agent 生成行级精准评论，克服只看 diff 导致的上下文局限与幻觉评论。

## 和相邻项目的差别

- 对照纯 prompt / Skill 驱动的 PR Review：OpenCodeReview 明确划清了「静态分析、类型检查、确定性规则能抓住的问题」与「需要跨文件语义推理的问题」的边界，把 LLM 预算留给后者，既降成本又降误报。
- 对照 [[Harness]] 与 [[薄技能与重框架]]：这是把「确定性围栏前置、模型专注高价值推理」落在代码审查场景的代表性工程实现。

相关工程实践见 [[AI-native-SDLC]]、[[indexes/Agent工程]]，项目总表见 [[indexes/开源项目]]。
