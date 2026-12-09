---
title: FreeHand
aliases:
  - Freehand
type: 项目卡
tags:
  - 开源项目
  - harness
  - 编码agent
date: 2026-12-08
updated: 2026-12-08
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/microsoft/FreeHand
  - https://arxiv.org/abs/2612.02442
  - https://microsoft.github.io/FreeHand/
publish: true
repo: https://github.com/microsoft/FreeHand
license: MIT
stars: 8444
verdict: 「harness 越薄越好」的一份有代码、有论文的样本；数字是作者自测，只在前沿模型上成立，换弱模型时官方 harness 反而更好
---

# FreeHand

[FreeHand](https://github.com/microsoft/FreeHand)（README 里写作 Freehand）是微软开源的通用 agent harness。许可证 MIT，星标 8,444（截至 2026-12-08，太平洋时间），仓库创建于 2026-11，PyPI 包名 `freehand-ai`，目前标注为 Alpha。配套论文是 [Freehand: The Bitter Lesson Comes to Agent Harnesses](https://arxiv.org/abs/2612.02442)（arXiv，2026-12-01 提交）。

## 它做了什么

只给模型四样东西：约 200 词的运行说明、一个 `bash` 工具、由模型自己管理的上下文（包括自己的记忆），以及一个显示上下文、成本和时间消耗的计量器。不预设工作流、工具套件、超时和按阈值触发的压缩，这些都交给模型自己决定。

## 作者给出的结果

- 5 个基准 × 3 个前沿模型家族共 11 组设置里，它都比该模型的官方 harness（Codex、Claude Code、Gemini CLI）分数高、成本低；平均高约 5.1 分，成本低的幅度论文摘要写 49%、README 写 45%。也胜过 OpenCode、Pi、DeepSeek Harness 和只有 bash 的 mini-swe-agent。
- 换成较弱的模型，顺序反过来：在 Terminal-Bench 4 上，几家官方 harness 配各自的小模型都比 FreeHand 高。
- 这些都是作者自己跑的数字，尚无独立复现。

## 注意

README 明说没有沙箱：模型的命令以当前用户权限直接执行，不会先询问。要跑不可信代码，得自己放进容器或虚拟机。

## 判断

它把 [[Harness]] 的取舍问题量化了：预设流程是给弱模型的拐杖，对强模型可能变成束缚。对 skills 和规格流水线的启示是，模型越强，越该只留下真正改变结果的约束（验收标准、测试、预算可见），去掉替模型做决定的步骤。取舍讨论见 [[薄技能与重框架]]；需要审计留痕或用弱模型的场景，预设流程仍有价值。

对照：[[Pi]]（同样常被当作轻量循环层，接在别的产品里）。入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
