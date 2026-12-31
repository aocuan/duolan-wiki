---
title: Skill 列表上下文预算截断
type: 概念卡
tags:
  - 概念
  - Skills
  - Agent工程
date: 2026-12-31
updated: 2026-12-31
status: evergreen
source_bot: 研究 · 工程 Skills
sources:
  - https://x.com/hexudong08/status/2138072647628144883
publish: true
---

# Skill 列表上下文预算截断

Skill 列表上下文预算截断，指的是编码 Agent 宿主（以 Claude Code 为例）在向会话注入可用 skill 目录时设有隐式上下文预算上限（例如上下文窗口的 1%）；当已安装 skill（包括插件附带的 skill）总描述长度超过预算时，系统不会在界面上告警，而是优先静默裁掉最少被调用 skill 的 `description`，仅保留 skill 名称。

表面上看这些 skill 仍然「已安装」，但模型看不到触发条件和能力说明，自动路由命中率会悄然下滑。

## 现象与实测

社区实测案例中，一位用户安装了 162 个 skill（其中单个插件就占 67 个），有 119 个退化为「只有名字、没有描述」。在 73 个 skill 列表上测试 23 个易混淆请求时，Opus 5.5 在描述完整状态下命中 23/23，退化为仅剩名称后降至 18–19/23。

## 排查与治理

- **自查方法**：新开会话直接询问模型哪些 skill 只有名称而没有描述（要求不调用工具，直接列出），即可暴露静默截断范围。
- **治理原则**：避免盲目整包安装大型 skill 合集（mega-catalog）；对不常用的 skill 通过配置（如 `settings.json` 中的 `skillOverrides` 设为 `"off"`）显式关闭，并禁用闲置插件，把上下文预算留给高频核心能力。

## 和相近概念的差别

- 区别于 [[Prompt缓存TTL]]：前者讨论前缀缓存过期带来的推理成本上升，这里讨论的是工具/技能元数据在注入阶段就被静默裁剪导致的能力退化。
- 和 [[薄技能与重框架]]、[[Skills团队治理]] 一致：skill 不是装得越多越好，目录本身也是稀缺上下文资产，需要定期剪枝。

相关入口：[[indexes/Skills]]、[[indexes/概念]]。
