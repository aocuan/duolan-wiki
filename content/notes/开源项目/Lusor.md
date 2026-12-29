---
title: "Lusor"
type: 项目卡
tags:
  - 开源项目
  - 手机
  - computer-use
date: 2026-12-29
updated: 2026-12-29
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/lusor-ai/lusor
publish: true
repo: https://github.com/lusor-ai/lusor
license: "MIT（apps/ios-wda 为 BSD-3-Clause）"
stars: "2,737（截至 2026-12-29）"
verdict: "让 agent 操作真实手机 App 的早期基础设施，值得关注；本地开源与托管云要分开评估，使用第三方 App 需遵守其条款"
---

# Lusor

[Lusor](https://github.com/lusor-ai/lusor) 让 Claude、ChatGPT、Cursor、Codex 等 agent，或通过 `@lusor/sdk`、`npx lusor-ai` 编写的脚本，操作真实的 iPhone 和 Android App。GitHub 仓库描述侧重在云端规模化部署真实手机。它运行在 [[Pi]] 编码 agent 运行时上。许可证以 MIT 为主，iOS 使用的 WebDriverAgent 分支采用 BSD-3-Clause；星标 2,737，截至 2026-12-29。

已知流程用确定性的 `phone.*` 脚本执行；界面变化导致旧引用失效时，脚本会停下并重读屏幕，布局变化超出脚本处理范围时，再把同一个会话交给 Pi agent。

## 开源范围

- **开源部分**：CLI、TypeScript 与 Python SDK、本地运行程序，以及 Kits 和 Skills。本地操作 Android 通过 Wi-Fi 或 USB 上的 adb，也可以用模拟器，不需要 Lusor 账号；本地操作 iPhone 需要装有 Xcode 的 Mac 来运行 WebDriverAgent。Android 上的 Chrome 可通过 Chrome DevTools Protocol 接 Playwright。
- **托管部分**：Lusor Cloud 提供托管的 Android 和 iPhone，以及托管 API 和远程 MCP。使用托管云手机需要 Lusor 账号和付费方案。
- README 公布的 AndroidWorld 成绩测自托管的生产版本，并注明开源的 CLI 和本地运行程序没有做过该基准测试。

## 和相邻项目的差别

- 对照 [[agent-browser]]：后者让 agent 操作网页浏览器；Lusor 操作原生手机 App。
- 对照 [[DSH-Go]]：DSH-Go 让人在手机上运行或遥控编码 agent；Lusor 的方向相反，是让 agent 去操作手机里的应用。
- 对照 [[Bungee]]：Bungee 面向桌面应用，重点是执行后撤销；Lusor 面向手机应用和数据读取。
- Lusor 自己的 README 也建议：主要做自有应用的 QA 和端到端测试时，可以看 agent-device 或 Midscene.js。

它说明 agent 的操作范围正在从浏览器、桌面扩展到真实手机 App，值得持续观察。项目本身要求只在获准使用的账号和应用上使用，并遵守各应用的条款。手机上替用户操作第三方 App 的其他限制，见 [[Personal-Agent品类对照]]。

入口：[[indexes/开源项目]]。
