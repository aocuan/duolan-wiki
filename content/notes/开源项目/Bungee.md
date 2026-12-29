---
title: "Bungee"
type: 项目卡
tags:
  - 开源项目
  - computer-use
  - 个人agent
date: 2026-12-29
updated: 2026-12-29
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/sherwinvishesh/bungee
  - https://github.com/sherwinvishesh/bungee/releases/tag/v1.0.0
publish: true
repo: https://github.com/sherwinvishesh/bungee
license: Apache-2.0
stars: "695（截至 2026-12-29）"
verdict: "把桌面操作的可撤销性做成核心设计，值得参考；仍是首个正式版，外界测试有限"
---

# Bungee

[Bungee](https://github.com/sherwinvishesh/bungee) 是 macOS 和 Linux（X11）上的开源桌面 agent。用户按住快捷键说出任务或直接输入，它读取当前窗口，在应用里点击和输入；每一步执行前先记录原状态和撤销方法，事后可以「snap back」恢复。2026-12-28 发布首个正式版 1.0.0。许可证 Apache-2.0；星标 695，截至 2026-12-29。

执行顺序是读取、询问模型、安全检查、写日志、执行、复查。它优先读取窗口控件的无障碍信息，执行完会再次确认变化是否发生，相关概念见 [[操作后状态校验]]。

## 开源范围

- 应用本身开源，可用本地模型（Ollama、LM Studio），也可自带 OpenAI、Anthropic、Gemini 或兼容服务。README 写明没有账号、遥测或项目方服务器；使用云模型时，相关内容会发给所选模型。
- 通过 MCP 让 Claude Code、Codex、Antigravity 操作桌面应用；外部编码 agent 不能代替用户批准操作。

## 撤销的边界

可恢复的包括文本框内容、选项、剪贴板、打开的窗口，以及重命名、移动、复制或放入回收站的文件。发送、付款、发布和永久删除无法撤销，所以这些操作总会先询问用户。如果用户在 Bungee 之后又改过内容，撤销时会保留用户的修改；无法建模的点击会标成「可能无法恢复」。这和 [[动作回写与副作用]] 讨论的边界一致。

## 和相邻项目的差别

- 对照 [[Freefall]]：Freefall 侧重持续的语音和屏幕实时交互，以及规划与快速决策的分工；Bungee 侧重单窗口操作的事先记录和事后恢复。
- 对照 [[Lusor]]：Lusor 让 agent 操作真实手机 App；Bungee 操作桌面应用。
- 对照 [[NOCA]]：NOCA 是 computer-use 的安全参考框架；Bungee 是一个可直接使用的桌面 agent。

README 自报：在真实屏幕测试中，较强的模型在 Drive 模式下完成了 118 个任务中的 107 个，默认配置下较便宜的模型完成 89 个。作者说明项目仍处早期，macOS 版只在一台 Mac 上构建和测试过，Windows 版尚未在 Windows 电脑上运行。

入口：[[indexes/开源项目]]。
