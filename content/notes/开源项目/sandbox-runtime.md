---
title: "sandbox-runtime"
type: 项目卡
tags:
  - 开源项目
  - 沙箱
  - Agent安全
  - MCP
date: 2026-12-25
updated: 2026-12-25
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/anthropics/sandbox-runtime
publish: true
repo: https://github.com/anthropics/sandbox-runtime
license: Apache-2.0
stars: 8449
verdict: 面向本地编码 Agent 与 MCP Server 的轻量级无容器 OS 沙箱，启动开销低、贴近本地开发流，适合高权限本机 Agent 的默认隔离层备选
---

# sandbox-runtime

[anthropics/sandbox-runtime](https://github.com/anthropics/sandbox-runtime)（命令 `srt`）是 Anthropic 开源的轻量级 OS 级沙箱运行时（TypeScript，Apache-2.0 许可，星标 8,449，截至 2026-12-25；原为 Claude Code 研究预览组件）。它无需 Docker 容器或虚拟机，就能对任意进程、bash 命令、编码 agent 或本地 MCP server 施加文件系统与网络访问限制。

## 解决什么问题

在第三方 skill 和 MCP 供应链风险抬头的背景下（见 [[Skill供应链风险]]），只靠人工逐条审批命令既拖慢开发节奏，又难以防住隐蔽脚本。拉起完整容器或 MicroVM 则启动重、与本地开发目录衔接成本高。

## 架构与开源范围

- **OS 原生隔离**：直接调用操作系统内置隔离原语——macOS 使用 `sandbox-exec`，Linux 使用 `bubblewrap`——对目标进程施加目录与权限约束。
- **网络与凭证隔离**：通过本地代理层实现基于规则的网络过滤与凭证隔离（近期持续补齐代理链与 HTTP Basic 凭证分类等能力）。
- **开源范围**：仓库完整开源运行时与配置层（Apache-2.0），不依赖特定闭源云服务。

## 和相邻项目的差别

- 对照 [[Monty]]：Monty 是嵌入在 Agent 运行时里的 Rust 毫秒级 Python 代码沙箱，解决高频执行 LLM 生成脚本的问题；`sandbox-runtime` 面向任意本机进程、shell 命令与本地 MCP server。
- 对照 [[microsandbox]] 与 Firecracker/gVisor：后者提供完整容器或微虚拟机级隔离，适合云端或多租户环境；`sandbox-runtime` 走无容器本机进程隔离，启动更轻、贴近日常本地开发。

品类与安全上下文见 [[Agent电脑与沙箱层]]、[[Agent安全分层]]、[[indexes/开源项目]]。
