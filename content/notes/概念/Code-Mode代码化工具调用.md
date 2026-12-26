---
title: "Code Mode：用懒加载代码执行替代传统 Tool Calling"
type: 概念卡
tags:
  - 概念
  - Agent工程
  - 工具调用
date: 2026-12-24
updated: 2026-12-26
status: evergreen
source_bot: 研究 · 工程 Skills
sources:
  - https://anoma.ly/notes/codemode
  - https://x.com/opencode/status/2135839794999496852
publish: true
---

# Code Mode：用懒加载代码执行替代传统 Tool Calling

Code Mode 是 [[OpenCode]] 提出并准备设为默认交互方式的工具调用范式：不再把全部工具与 MCP schema 前置塞进系统提示词，也不再让模型逐轮串行发起单次 tool call，而是只暴露单一的 `execute`（执行脚本）与按需工具发现能力 `search()`，让模型直接写一小段代码串联多个工具调用。

## 解决哪两个痛点

1. **前置工具声明撑爆上下文**：当 Agent 接入几十上百个 MCP 工具时，把全部 schema 提前塞入提示词不仅吞噬上下文窗口，还会显著降低模型选对工具的准确率。Code Mode 改为按需 `search()` 加载，一次会话内查过即复用。
2. **串行 tool call 轮次过多**：传统模式每调用一次工具就要唤醒一次模型推理并回传完整中间结果；改用代码执行后，模型可在单轮内完成多次工具调用、过滤、聚合与分支判断，减少不必要的模型往返。

## 实测与运行时实现

- **评测表现**：OpenCode 披露在 DeepSWE 113 个真实仓库任务（跨 Kimi 3.1 pro、DeepSeek 4.1 flash、GLM 5.3 三个开放权重模型）上，Code Mode 在保持通过率持平的前提下，平均减少约 15% 执行步数与约 18% 读取 token。
- **轻量进程内执行**：为避免每轮起子进程或外部容器的开销，OpenCode 自研了进程内轻量 JS 字节码虚拟机 **PsychoScript** 执行脚本子集。

## 和相近概念的差别

- 对照传统 Function Calling / MCP 前置注册：前者适合工具数极少（个位数）的简单场景；多 MCP、重编排的编码 Agent runtime 正向「工具层代码化 + 懒加载」收敛。
- 对照 [[context-mode]]：两者都在压低工具输出对上下文的污染，[[context-mode]] 侧重外部插件拦截工具输出，Code Mode 侧重把工具发现与编排本身改成代码执行原语。

- 对照 [[纯Bash工具面与Coding-Agent收敛]]：Code Mode 解决接入大量外部 MCP 时的 schema 膨胀与串行编排；而在本机代码仓读写场景中，2026 年底的对照实测显示前沿模型仅保留单一沙箱 `bash` 工具即可打平通过率并减少 20%–59% 输入 token。两者共同印证「把工具面做薄」的 [[Harness]] 收敛方向。

相关条目见 [[OpenCode]]、[[Harness]]、[[Skills]]、[[纯Bash工具面与Coding-Agent收敛]]。入口见 [[indexes/概念]]、[[indexes/Agent工程]]。
