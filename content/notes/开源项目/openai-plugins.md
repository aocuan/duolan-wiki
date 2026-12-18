---
title: openai/plugins
type: 项目卡
tags:
  - 开源项目
  - Skills
  - Agent工程
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/openai/plugins
publish: true
repo: https://github.com/openai/plugins
license: 未声明统一许可证（仓库根目录无 LICENSE 文件）
stars: 11425
verdict: Codex 官方插件规范与市场示范仓，推动生态从零散 Markdown skill 演进为「技能 + MCP + 钩子 + 子代理」一体化插件包
---

# openai/plugins

[openai/plugins](https://github.com/openai/plugins) 是 OpenAI 官方公开的 Codex 插件规范与示范插件合集（星标 11,425，截至 2026-12-18；仓库根目录未提供统一 LICENSE 文件，复用代码或素材前需逐个插件确认许可）。

## 核心结构

- 以 `.codex-plugin/plugin.json` 为清单文件，把 `skills/`、`.mcp.json`、`agents/`、`commands/`、`hooks.json` 与静态资源统一打包成可安装、可分发的插件单元。
- 通过 `marketplace.json` 提供默认插件市场索引。
- 仓库内已收录 Figma、Notion、iOS/macOS/Web 应用构建、Expo、Remotion 等复合示例插件。

## 为什么值得关注

它与 `cursor/plugins` 共同把编程 agent 的扩展机制从「零散的 Markdown [[Skills]]」推进到「技能 + MCP 工具 + 钩子 + 子代理」的一体化封装，对自建 agent 平台的扩展规范和目录约定有直接参考价值。打包和供应链安全注意事项见 [[Skill打包注意事项]]、[[Skill供应链风险]]。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
