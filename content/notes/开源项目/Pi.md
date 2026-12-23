---
title: Pi
type: 项目卡
tags:
  - 开源项目
  - agent工程
date: 2026-11-17
updated: 2026-12-23
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/earendil-works/pi
  - https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/
  - https://x.com/badlogicgames/status/2135425036278542709
publish: true
repo: https://github.com/earendil-works/pi
license: MIT
stars: 128624
verdict: 常用的 agent 循环和统一模型接口工具箱；很多产品只用它的一层，不要把它和完整助手产品当成同一个东西
---

# Pi

[Pi](https://github.com/earendil-works/pi) 是一套 agent 工具箱：统一的模型接口、agent 循环、终端界面和编码命令行。许可证是 MIT。星标 128,624，统计截至 2026-12-23（太平洋时间）。仓库曾从旧组织迁过来，软件包名称也改过，引用时以当前仓库为准。

## 开源范围

它是底层循环和接口，不是完整的个人助手产品。[[Rakazo]] 等项目会依赖其中的循环和模型层，再自己写工具和产品界面。[[OpenClaw]] 一度内嵌过相关能力，后来把循环收进自己的代码。[[Lorca]] 则按相近设计另写实现。

看一个产品「是不是用了 Pi」，要核对依赖和说明，不能只看品类。入口：[[indexes/开源项目]]。

## 2026-12 动态：Earendil 获 2,500 万美元种子轮与 Pi Roam

2026-12-21，由 Armin Ronacher 与 Mario Zechner 创立的 Earendil 完成 2,500 万美元种子轮融资（USV、Accel、Balderton 领投），并发布开源 agentic OS「Pi Roam」alpha。其核心取舍是「极简内核 + 按需自扩展（tight core, you make it your own）」：不把所有工作流硬编码进内置功能，缺沙箱或调度插件时由模型现场编写并加载扩展。这标志着位于开发者与模型之间的 coding [[Harness]] 正在从 IDE 插件独立成专门赛道。
