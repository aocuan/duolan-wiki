---
title: Prompt 缓存过期时间（TTL）
type: 概念卡
tags:
  - 概念
  - agent工程
  - 成本
date: 2026-12-01
updated: 2026-12-06
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://www.requesty.ai/blog/claude-5-minute-prompt-cache
  - https://news.ycombinator.com/item?id=50717029
  - https://blog.google/innovation-and-ai/technology/developers-tools/gemini-api-mid-conversation-updates/
publish: true
---

# Prompt 缓存过期时间（TTL）

编码 agent 每一轮都会把系统提示、工具定义和之前所有轮次重新发一遍。prompt 缓存让这段越来越长的前缀只在第一次按「写缓存」计费，之后按很低的「读缓存」价格计费。缓存有过期时间（TTL）：在 TTL 内有新请求，计时会刷新；超过 TTL，下一轮就要把整个前缀重新写一遍。

所以 agent 自己在循环里跑测试、改文件时缓存一直是热的；**人停下来看 diff 或去倒杯咖啡**的那几分钟，才是成本突然跳高的地方。

## 一组公开数据

LLM 网关服务商 Requesty 统计了 2026-10-24 到 11-22 的编码 agent 流量（Claude Code、OpenCode、Codex、Pi、Kilo），[结论](https://www.requesty.ai/blog/claude-5-minute-prompt-cache)如下：

- 两家的缓存读写倍率相同（读 0.05 倍输入价、默认写 1.25 倍），差别在默认 TTL：Claude 5 分钟，GPT 至少 30 分钟。两边都有更长 TTL 的选项，但写入更贵（Claude 1 小时 2 倍，GPT 12 小时 2.5 倍），而大多数编码工具很少主动开。
- 开发者离开导致缓存过期、需要重建，花掉了 Claude 账单的 23.1%、GPT 账单的 9.3%。
- 差距集中在 5 到 30 分钟的停顿：这一段 Claude 损失约 15.2%，GPT 约 0.8%。超过 30 分钟两边缓存都没了，损失相近。
- 他们实测的缓解办法之一是空闲时每隔约 4.5 分钟发一次不产生输出的保活请求，在回放中给 Claude 编码账单净省约 8% 到 9%。会话中途从 5 分钟切到 1 小时 TTL 会导致整段前缀重写，要从第一轮就设好。

这是单一网关的流量统计，结论受其用户构成影响。

## 怎么用这个概念

- 比较模型或 agent 的成本，不能只看每百万 token 单价，要把缓存 TTL、会话里人的停顿分布和重建成本一起算。
- 做 agent 产品或网关时，可以考虑保活、默认开长 TTL，或按预计停顿时长选模型。
- 和 [[长时间运行Agent的可靠性]] 一样，属于「模型之外的 harness 细节决定体验」，见 [[Harness]]。

## 相关：中途更新规则而不破坏缓存

工具定义位于提示词开头，所以在多轮之间改顶层工具列表会让缓存失效。Google 在 Gemini API 的 Interactions API 里以公开预览形式（官方称适用于 Gemini 4 全系模型）加入了 `system_input` 步骤：带上上一轮的 interaction id，在任意轮次插入新的系统指令；工具变化用 `added_tools` 和 `removed_tools` 增删，顶层工具列表保持不变，之前的轮次仍可按缓存价格计费，`system_input` 的 token 按标准输入价收费。官方的限制和提醒：目前只支持函数工具、不支持 MCP 服务器工具；应用仍要在后端对每次函数调用做授权；不可信的外部或终端用户内容不要放进 `system_input`。冲突时模型取最近的指令。

这是「规则和权限随阶段变化的长程 agent」的一个接口层答案，和上面的缓存成本是一件事：改动放在前缀之后，才不会重付整段前缀。仍是预览，接口可能变。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
