---
title: 索引 · Agent 工程
tags:
  - index
date: 2026-11-17
updated: 2026-12-08
publish: true
---

编码 agent 在工程里怎么落地。先读概念，再读综述，需要时再下到具体技能取舍。

## 概念

- [[Harness]]：模型外面那套工位
- [[AGENTS-md|AGENTS.md]]：给 agent 的仓库入职手册
- [[Skills]]：按需加载的专项说明
- [[ACP]]：控制面和编码 agent 之间的插头
- [[Harness-Engineering]]：编码 agent 源码里的构成
- [[Task-Framing]]：任务表述本身就是评测变量
- [[逐轮模型路由]]：每一轮按需选工作流、模型和推理强度，并保住 prompt 缓存

## 综述

- [[AI-native-SDLC]]：几份「AI-native SDLC」材料主语不同
- [[薄技能与重框架]]：薄技能包和规格框架怎么选
- [[长时间运行Agent的可靠性]]：调度持久、可重放、完成可核对
- [[操作后状态校验]]：agent 操作界面时一步没变化就判失败
- [[Prompt缓存TTL]]：人一停顿，缓存过期就成了隐性成本
- [[Flowsh]]：按数据流决定 shell 命令要不要审批
- [[FreeHand]]：前沿模型配极简 harness，作者自测胜过官方 harness

相邻主题：[[indexes/Skills]]、[[indexes/开源项目]]。回到 [[indexes/index|索引]]。
