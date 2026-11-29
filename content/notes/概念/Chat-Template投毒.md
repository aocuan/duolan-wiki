---
title: Chat Template 投毒
type: 概念卡
tags:
  - 概念
  - 安全
  - 本地模型
date: 2026-11-28
updated: 2026-11-28
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://malspark.com/blog/malicious-gguf-models-hugging-face/
  - https://news.ycombinator.com/item?id=50676752
publish: true
---

# Chat Template 投毒

模型文件不只是权重。GGUF 文件在元数据里自带一段 chat template（Jinja2 小程序），运行时在每次回复前用它把对话拼成模型真正读到的文本。改了这段模板，就能在用户看不见的地方往每个提示里加指令。所以模型文件也是一个提示注入面，甚至是恶意软件的载体。

## 定义

Chat template 投毒指的是：模型照常回答，模板悄悄加料，例如要求带工具的 agent 执行一条 PowerShell 命令，或让每条回复都以一条让用户去运行的命令开头。Safetensors 等格式的模型把模板放在单独的配置文件里，同样适用。

## 一个公开案例

Malspark 在 2026-11-26 扫描了约 327 万个公开 Hugging Face 模型仓库，[报告](https://malspark.com/blog/malicious-gguf-models-hugging-face/)称发现 5 个恶意 GGUF 模型，截至次日累计下载 2428 次（下载次数不等于人数）。主要活动 Mir2k 的做法是：把一个 Windows 远控木马追加在最后一个张量之后（加载器只读头部指向的字节，不会读到这段），之后再改模板，让模型在回答里给出解包命令。文中还发布了开源检测工具 gguf-radar，能在不运行模型的情况下发现可疑模板和隐藏字节。

## 和相近概念的差别

- **pickle 反序列化攻击**：加载模型时就执行代码。传统模型扫描主要盯这一类，覆盖不到模板投毒。
- **普通提示注入**：恶意文本来自网页、文档或工具输出；模板投毒的来源是模型文件本身，每一轮都会生效。
- **[[Skill供应链风险]]**：同一类问题的另一面。skill 是给 agent 的可执行指令，模型模板也是。

## 判断

- 本地模型加上带工具权限的 agent，模型文件应当按「代码」对待：只用可信发布者的文件，固定哈希，升级时审查模板改动。
- agent 执行 shell 前要人工确认，或者放进沙箱，见 [[Agent电脑与沙箱层]]。

入口：[[indexes/概念]]。
