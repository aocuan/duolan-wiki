---
title: Lody
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-11-17
updated: 2026-12-06
status: evergreen
source_bot: 研究 · 开源 Agent 项目
sources:
  - https://github.com/LodyAI/Lody
  - https://lody.ai
  - https://github.com/LodyAI/Lody/releases
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.119.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-electron-v0.119.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-mobile-v0.119.0
publish: true
repo: https://github.com/LodyAI/Lody
license: Apache-2.0
stars: 1905
verdict: 本地调度已有编码 agent 可用；团队和跨设备同步不要按完整自托管来预期
---

# Lody

[Lody](https://github.com/LodyAI/Lody) 是给团队用的编码 agent 共享工作台。它不自己卖模型，而是用 ACP 把已经在跑的 Claude Code、Codex 等接到统一的会话上，再从桌面、手机、Web 或命令行去调度。可以共享对话、差异和权限审批。官网是 [lody.ai](https://lody.ai)。

许可证是 Apache-2.0。星标 1,905，统计截至 2026-12-06（太平洋时间），仓库当天仍有推送。

## 开源范围

开源范围后来有扩大：命令行、桌面客户端之外，移动端源码也进了主仓。跨设备同步、运营和计费，以及完整的托管 Web 应用，仍主要在官方云上。因此不等于整套服务能自托管。

2026-11-27 的 0.117.0（命令行、桌面、移动端同版发布，次日有 0.117.1 补丁）之后，仓库 README 列出的包已经包括端到端加密的核心库（签名账本、密钥分发）、客户端与机器共享、加密工作区的 RPC 传输层、可选云协议的数据定义，以及 Capacitor 移动客户端。也就是说客户端、加密和协议层基本可以公开审计；托管同步后端和私有 Web 仍闭源。AGENTS.md 里对公开范围的描述（只写到 apps 下三个客户端及其包）没有跟上，以 README 和实际目录为准。同一版本还把守护进程的持久房间改走工作区 WebSocket，并加了多语言界面。

2026-11-30 命令行、桌面、移动端三个组件同步发布 0.118.0，当天又发 0.118.1 补丁，仍按三组件同版的节奏走。README 里的包目录继续写明端到端加密核心库、个人设备加密宿主、机器共享策略、基于 Loro Streams 的 RPC 和原生 iroh 传输等。判断不变：它在从「客户端开源、云闭源」走向「协议和加密可以审计」，和全栈自托管的同类相比，差距在缩小，但托管同步后端仍未开源。

2026-12-02 命令行、桌面、移动端同时发布正式版 0.119.0（上一版 0.118.1），这次值得记的是同步协议和团队协作层：

- **跨机同步**：CLI 的 Roost 守护进程把云端历史同步切到 Durable Streams 的 explicit 模式（里程碑 M3），同版本还把 CLI 后端迁到 Roost 0.4.0 多写者、协议 v5、缓存 v4（M4）。共享工作区的历史同步在换传输模式和多写协议，不再只是「能连上」。
- **团队协作**：每个成员可以配置自己的工作区 Git 提交身份（命令行和设置界面都有），团队成员可以查看远程预览。
- **安全**：加固了远程机器配对接口和已配对工作区流程，隔离了 rpcOnly WebSocket 连接池密钥。
- **其他**：官方 MCP 目录（支持远程登录），以及 `lody upgrade` 自升级并重启守护进程。

开源边界在这一版没有看到变化：托管同步后端和 Web 仍按闭源。

因此：已经在用编码 CLI、想把多个 agent 会话收拢来的人，可以试用。若需求是团队共用会话并且完全自托管，不要按跨设备宣传来预期。

## 和相邻项目的差别

- 对照 [[Memoh]]：Memoh 开的是 agent 自己的电脑；Lody 开的是调度你已有 CLI 的控制面。
- 对照 [[OpenClaw]]：OpenClaw 是通用的本地优先助手网关，不以共享编码会话和差异为核心。
- 对照 [[Buzz]]：Buzz 的房间是团队聊天加 agent 入室；Lody 更接近「打开同一个编码会话接着下指令」。

品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
