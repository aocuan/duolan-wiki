---
title: hi harness
aliases:
  - hi-harness
type: 项目卡
tags:
  - 开源项目
  - 个人助手
  - 主动性
date: 2026-12-08
updated: 2026-12-08
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/hi-harness/hi-harness
  - https://hi-harness.github.io/docs/
publish: true
repo: https://github.com/hi-harness/hi-harness
license: Apache-2.0
stars: 205
verdict: 不再造执行器，而是在现有编码 harness 外面加「要不要做 / 持续跟进 / 要不要打扰人」三层；分层思路值得借鉴，项目很早期
---

# hi harness

[hi harness](https://github.com/hi-harness/hi-harness) 想把已经在用的 harness（Codex、[[Pi]]、[[OpenClaw]]）变成会主动跟进的个人助手，而不是再写一个执行器。许可证 Apache-2.0，星标 205（截至 2026-12-08，太平洋时间），仓库创建于 2026-11-30，属于刚开源的早期项目。文档见 [hi-harness.github.io/docs](https://hi-harness.github.io/docs/)。

## 四个核心设计

1. **事件驱动的主动执行**：Channel 插件接入即时通讯和桌面通知，经 Composio 接 Gmail 等应用。一个可单独配置的决策模型（Decision Model）根据用户的上下文、目标和进度判断每个事件：开始干活、等更多信息，或只记录。
2. **Goal 持续跟进**：长期的事组织成 Goal，每个 Goal 有自己的会话、任务、约束和进度；每次运行开始时把这些交给 harness，接着上次往下做。长期存在的是 Goal，而不是常驻的模型进程。
3. **持久记忆**：原始对话、Goal 状态和长期记忆分开存。后台从对话和事件中提炼可复用信息，引用要和原始来源核对，并合并、更新或标出冲突；用户可以查看、编辑和删除；换 harness 后记忆仍然可用。
4. **通知门控**：后台执行和提醒用户走两条路。由独立的审核模型判断一条消息有没有价值，是否重复、过期，或者用户已经处理过。

## 判断

把「判断要不要做」「怎么做」「要不要打扰人」拆给不同的模型，是个人 agent 从被动问答走向主动跟进时值得借鉴的分层。记忆部分「保留原始来源、派生记忆可核对」和 [[事件日志即记忆]] 的方向一致。项目还很早期，实际效果有待观察。

品类见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
