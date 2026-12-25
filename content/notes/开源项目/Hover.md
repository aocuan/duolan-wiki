---
title: "Hover"
type: 项目卡
tags:
  - 开源项目
  - Computer-Use
  - Personal-Agent
  - macOS
date: 2026-12-25
updated: 2026-12-25
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/hcompai/hover
  - https://hcompany.ai/blog/hover
publish: true
repo: https://github.com/hcompai/hover
license: MIT
stars: 21
verdict: H Company 开源的 macOS 语音/文字桌面 Computer-Use 客户端，人机接管、不可逆操作硬确认与点击前视觉位移复核三项交互安全设计值得同类参考
---

# Hover

[(Holo) Hover](https://github.com/hcompai/hover) 是 H Company 于 2026-12-23 开源的 macOS（Apple Silicon，macOS 14+）桌面 Computer-Use 应用（Swift，MIT 许可，星标 21，截至 2026-12-25）。用户可以通过语音或文字直接让模型看屏、点击和输入，无需目标应用提供 API 或 MCP。

## 开源范围与模型授权分层

Hover 把客户端、语音识别与推理模型的开放边界拆得很清楚：

- **客户端代码**：MIT 开源。
- **语音识别**：支持下载 483MB 本地免费模型（无需账号、音频不出本机），也可选接 ElevenLabs。
- **推理与模型权重**：默认走 H Company 云端 API（官方标注 2026-12-31 前免费）。背后默认使用的 **Holo4 27B** 仅开放研究与非商业使用；同系列的 **Holo4 35B-A3B** 采用 Apache-2.0 许可，允许商用。

## 值得借鉴的交互安全设计

- **人机即时让权**：用户一动鼠标或键盘立即暂停接管，松手 2 秒后重新看屏续跑，避免与人抢光标。
- **高风险动作硬停**：凡涉及发送、删除、购买、发布、分享、安装等不可逆或对外操作，一律暂停等待人工确认，且不设倒计时自动放行。
- **点击前视觉位移复核**：每次点击前对目标区域做二次视觉比对，确认元素未发生位移再落点，降低动态界面误点风险（与 [[Clicking-the-Past]]、[[操作后状态校验]] 关注的问题互补）。

## 和相邻项目的差别

- 对照 [[FlashCUA]]：FlashCUA 聚焦用定制 vLLM 压低开源 VLM 的截屏到动作延迟（~100ms），偏推理栈优化；Hover 更偏面向最终用户的 macOS 语音桌面壳与安全接管交互范式。

相关品类与安全主题见 [[Personal-Agent品类对照]]、[[Agent安全分层]]、[[indexes/开源项目]]。
