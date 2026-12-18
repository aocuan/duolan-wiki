---
title: agent-trace-analyzer
type: 项目卡
tags:
  - 开源项目
  - Skills
  - Agent工程
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/hwchase17/agent-trace-analyzer
  - https://x.com/hwchase17/status/2133613793179734497
publish: true
repo: https://github.com/hwchase17/agent-trace-analyzer
license: MIT
stars: 4
verdict: 用专门的轨迹分析模型从本地编码会话日志反推规则与 skill，代表「从自身轨迹长出仓库专属约束」的路线
---

# agent-trace-analyzer

[agent-trace-analyzer](https://github.com/hwchase17/agent-trace-analyzer) 是 LangChain 开源的 Claude Code / Codex 插件与 skill（MIT 许可，2026-12-17 建仓，星标 4，截至 2026-12-18）。它调用专门面向 agent 轨迹分析的模型 Raven-1，对本地编码会话日志提问，并输出带 transcript 行号与时间戳引用的证据报告。

## 为什么值得关注

- 把「往 [[AGENTS-md|AGENTS.md]]、CLAUDE.md 或自建 skill 里写什么」从拍脑袋变成从真实历史会话里挖高频翻车点和重复纠错模式。
- 和 [[MergeReady-Bench]] 揭示的「通用高星流程 skill 往往无效甚至倒退」互补：与其盲装外部通用包，不如从本仓库的真实会话轨迹里提炼短而硬的专属规则。

## 使用边界

- 依赖 OpenRouter 调用 Raven-1，需要在外部环境配置 API key。
- 上传本地会话日志前必须先做 dry-run 与脱敏检查，避免把仓库密钥、内部地址或未公开代码片段发往外部模型服务。

## 和相邻项目的差别

- 对照 [[AgentsView]]、[[Beacon]]：前者偏会话归档、检索与记忆层；agent-trace-analyzer 偏事后根因分析与反推规则。
- 对照 [[MergeReady-Bench]] 配套的 `relai-ai/agent-eval-loop`：前者挖轨迹找模式，后者把历史 PR 转成可执行 eval 验证规则到底有没有收益。

入口：[[indexes/开源项目]]、[[indexes/Skills]]、[[indexes/Agent工程]]。
