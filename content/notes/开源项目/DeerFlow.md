---
title: DeerFlow
type: 项目卡
tags:
  - 开源项目
  - Agent框架
  - 长任务
date: 2027-01-01
updated: 2027-01-01
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/bytedance/deer-flow
  - https://github.com/bytedance/deer-flow/tree/main-1.x
publish: true
repo: https://github.com/bytedance/deer-flow
license: MIT
stars: 88371
verdict: 字节跳动开源的长任务 agent 运行框架，2.0 是与 v1 不共用代码的重写；把子 agent、记忆、沙箱、工具、skill 和消息网关打包在一起，适合当搭长任务 agent 平台的完整参考实现
---

# DeerFlow

[DeerFlow](https://github.com/bytedance/deer-flow) 是字节跳动开源的长任务 agent 运行框架（仓库自称 SuperAgent harness），用来做研究、写代码和内容创作这类从几分钟到几小时不等的任务。许可证 MIT，星标 88,371（截至 2027-01-01）。

## 开源范围

- **2.0 是从头重写的版本**，和最初的深度研究（Deep Research）框架 v1 不共用代码。v1 保留在 [`main-1.x` 分支](https://github.com/bytedance/deer-flow/tree/main-1.x) 上维护，新开发都在 2.0。
- 2.0 基于 LangGraph 和 LangChain，自带文件系统、记忆、skill、能感知沙箱的执行，并能规划任务、派生子 agent；另有消息网关，可以从聊天渠道接任务。
- 官方推荐用 Docker 部署，初始化时会一并拉取沙箱镜像；也可以本地运行。

## 和相邻项目的差别

- 对照 [[Hermes-Agent]]、[[OpenClaw]]：它们是常驻的个人助手网关，DeerFlow 更像给单个长任务配齐子 agent、记忆和沙箱的运行框架。
- 对照 [[OpenHands]]：OpenHands 以编码为主，DeerFlow 把研究、写作和编码放在同一套运行框架里。
- 沙箱这一层的选型背景见 [[Agent电脑与沙箱层]]，运行框架的一般概念见 [[Harness]]。

## 判断

适合当搭长任务 agent 平台的完整参考实现，值得重点看它怎么组织子 agent、记忆和沙箱这三部分。v1 和 2.0 是两套代码，看二手资料时要先分清说的是哪一版。

入口：[[indexes/开源项目]]。
