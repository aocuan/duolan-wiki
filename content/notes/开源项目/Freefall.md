---
title: Freefall
type: 项目卡
tags:
  - 开源项目
  - computer-use
  - 个人agent
date: 2026-12-15
updated: 2026-12-15
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/walidboulanouar/freefall
  - https://github.com/saadkamal/opensky
  - https://openai.com/index/meet-skydive/
publish: true
repo: https://github.com/walidboulanouar/freefall
license: MIT
stars: 8888
verdict: Skydive 发布后最快冒出来的开源本机替代；值得看的是「规划模型 + 快速决策模型 + 安全门」的分工，速度和可靠性还没有独立评测
---

# Freefall

[Freefall](https://github.com/walidboulanouar/freefall) 是一个跑在本机的语音加屏幕电脑操作 agent：持续把屏幕画面和语音送给模型，用户还在说话时就开始动手。它在 OpenAI 发布闭源的 [Skydive](https://openai.com/index/meet-skydive/)（ChatGPT macOS 端实时电脑操作）后约一天建仓（2026-12-15，UTC），仓库自称 Skydive 的开源替代。许可证 MIT，星标 8,888，截至 2026-12-15（太平洋时间）。

## 开源范围

- 整个应用和「大脑」服务都开源：macOS 14 及以上为主力平台，Windows（MSI，尚未签名）和 Linux（AppImage）是预览版。
- 不绑定厂商：规划模型用一个 `vendor:model` 字符串指定，可接 OpenAI、Anthropic、Gemini、OpenRouter，也可接 Ollama、LM Studio、vLLM 等本地或兼容服务。代价是模型和 key 要自己配。
- 语音转文字可以留在本机：开启后只把音频发给 127.0.0.1 上的本地 Whisper 服务，不跟随重定向；请求文本仍会发给所选模型。
- 提供 MCP server，Claude Code、Codex、Cursor 等其他 agent 可以经同一道安全门看屏幕、下指令。
- 「Live 模式」（一个实时多模态模型边听边看边操作，支持 Gemini Live、OpenAI Realtime）仍是预览，README 写明真实模型上的效果还在测。

## 架构上值得借鉴的一点

它把判断拆成两层：屏幕流和语音交给规划模型，每行写一条命令；「这句话是对我说的吗、这一步做完没、这个动作危险吗、计划过时了吗」这类有界问题交给一个快速的[[决策模型检索|决策模型]]。每条命令执行前再过一道安全门，发送、删除、付款、输入密码前要用户确认；连按两次 Esc 全停，用户碰鼠标键盘即暂停。命令行默认 dry-run。

这和闭源产品「模型外再加一道检查」的思路一致（见 [[Personal-Agent品类对照]]），只是这里的检查跑在用户本机。

## 和相邻项目的差别

- 对照 Skydive：Skydive 闭源、绑定 ChatGPT 桌面端；Freefall 本机运行、模型任选，但没有官方那套实时推理栈和服务端安全检查，速度与可靠性需自测。
- 对照 [opensky](https://github.com/saadkamal/opensky)：同期的另一款开源替代，MIT，星标 1,083（截至 2026-12-15，太平洋时间），Mac、Windows、Linux 都有安装包，可用 Ollama 加 Whisper 离线运行。
- 对照回合制的截图循环：Freefall 走的是流式画面加快慢模型分工，和 [[操作后状态校验]] 里「每步核对界面是否变化」可以互补。

品类见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
