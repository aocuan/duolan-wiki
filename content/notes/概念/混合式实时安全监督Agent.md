---
title: "混合式实时安全监督 Agent"
type: 概念卡
tags:
  - 概念
  - Agent安全
  - Personal-Agent
date: 2026-12-25
updated: 2026-12-25
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://deepmind.google/blog/bringing-real-time-security-oversight-to-ai-agents/
publish: true
---

# 混合式实时安全监督 Agent

**混合式实时安全监督 Agent** 是 Google DeepMind 于 2026-12-21 公开的运行时安全监督架构（已用于保护 Google 内部数千万次开发者操作，并开始向 Google Antigravity Auto 模式与 Gemini 代码执行推送）。它解决的核心矛盾是：**纯静态规则覆盖不了开放式多步任务，而纯 AI 监控器自身同样可能被间接提示词注入欺骗**。

## 定义与机制

在主 Agent 真正执行高影响动作（跑命令、访问外链、写删文件、外传数据）之前，由独立的混合监督层做**跨步骤上下文审查**：

- **混合信号**：把经典确定性安全规则、既有安全生态工具与选择性 AI 推理结合起来，而不是把全部判断压在单个 LLM 裁判上；
- **三档处置**：常规安全动作静默放行；明确威胁自动阻断；高风险或边界动作暂停，交由人工确认。

## 实测效果

- 在外部开源攻击框架的直接对抗测试中，混合监督架构相比纯 AI 监控器将攻击成功率降低 **4 倍**；
- 在 Gray Swan AI 第三方评测（Gemini 3.8 Flash）中，叠加该监督层后提示词注入成功率下降 **近 3 倍**。

## 和相近概念的差别

- 对照 [[Escrow]] 与 [[Flowsh]]：三者都试图把审批频率与安全拦截从「逐条问人」升级为运行时裁决；Flowsh 侧重信息流标签，Escrow 侧重任务范围与动作托管，DeepMind 的混合监督层强调把确定性安全工具与选择性 AI 跨步推理编织进同一条预执行门禁。
- 在整体防线里的位置见 [[Agent安全分层]]（与 [[sandbox-runtime]] 等底层隔离互为纵深）。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
