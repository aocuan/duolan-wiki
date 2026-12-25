---
title: "Monty"
type: 项目卡
tags:
  - 开源项目
  - 沙箱
  - Rust
  - Python
date: 2026-12-25
updated: 2026-12-25
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/pydantic/monty
  - https://pydantic.dev/docs/monty/
publish: true
repo: https://github.com/pydantic/monty
license: MIT
stars: 9915
verdict: Rust 实现的亚毫秒级安全 Python 沙箱，默认零文件/环境/网络权限、仅通过显式注入函数交互，适合高频执行 LLM 生成代码与 Code Mode 运行时
---

# Monty

[pydantic/monty](https://github.com/pydantic/monty) 是 Pydantic 团队用 Rust 实现的轻量级 Python 3.15 沙箱（MIT 许可，星标 9,915，截至 2026-12-25），专门用于安全执行 LLM 生成的 Python 代码。项目同时提供 Python（`pydantic-monty`）、JS/TS（`@pydantic/monty`）与 Rust（`monty`）三端包，并配套托管形态 Agent Sandboxes。

## 核心特点

- **亚毫秒级启动**：避开传统容器或 MicroVM 的启动延迟与运维复杂度——从常驻池中检出一个新沙箱耗时低于 1ms（托管版网络调用约 20ms，官方对比常规远程沙箱服务约 1500ms）。
- **默认零能力边界**：沙箱内部默认不存在文件系统、环境变量和网络访问，只能通过宿主显式注入的外部函数与挂载点与外界交互，适合最小权限执行模型拼装的工具脚本。

## 开源范围

核心 Rust 解释器与三端语言绑定均以 MIT 许可开源；托管形态 Agent Sandboxes 属于云端商业/托管层。

## 和相邻项目的差别

- 对照 [[sandbox-runtime]]：两者形成互补。`sandbox-runtime` 用 OS 原语隔离任意本地 CLI / MCP 进程；Monty 则直接解决 Agent 平台高频执行 LLM 生成的 Python 逻辑或 [[Code-Mode代码化工具调用]] 脚本时的低延迟、强隔离难题。
- 对照 [[microsandbox]] 与 Firecracker/gVisor：Monty 不提供完整 Linux 系统与任意二进制执行，换取了极低的冷启动延迟与进程内嵌入能力。

品类与安全上下文见 [[Agent电脑与沙箱层]]、[[Code-Mode代码化工具调用]]、[[indexes/开源项目]]。
