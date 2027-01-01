---
title: Lody
type: 项目卡
tags:
  - 开源项目
  - 会话控制面
date: 2026-11-17
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 开源 Agent 项目
sources:
  - https://github.com/LodyAI/Lody
  - https://lody.ai
  - https://github.com/LodyAI/Lody/releases
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.119.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-electron-v0.119.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-mobile-v0.119.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.123.0
  - https://github.com/LodyAI/Lody/pull/3066
  - https://github.com/LodyAI/Lody/pull/4688
  - https://github.com/LodyAI/Lody/pull/4784
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.125.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-electron-v0.125.0
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.125.1
  - https://github.com/LodyAI/Lody/pull/5130
  - https://github.com/LodyAI/Lody/commit/6db3084dbb
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.126.0
  - https://github.com/LodyAI/Lody/pull/5448
  - https://github.com/LodyAI/Lody/pull/5170
  - https://github.com/LodyAI/Lody/pull/5441
  - https://github.com/LodyAI/Lody/pull/5289
  - https://github.com/LodyAI/Lody/pull/5569
  - https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.127.0
  - https://github.com/LodyAI/Lody/pull/5562
  - https://github.com/LodyAI/Lody/pull/5573
  - https://github.com/LodyAI/Lody/pull/5603
publish: true
repo: https://github.com/LodyAI/Lody
license: Apache-2.0
stars: 2328
verdict: 本地调度已有编码 agent 可用；团队和跨设备同步不要按完整自托管来预期
---

# Lody

[Lody](https://github.com/LodyAI/Lody) 是给团队用的编码 agent 共享工作台。它不自己卖模型，而是用 ACP 把已经在跑的 Claude Code、Codex 等接到统一的会话上，再从桌面、手机、Web 或命令行去调度。可以共享对话、差异和权限审批。官网是 [lody.ai](https://lody.ai)。

许可证是 Apache-2.0。星标 2,328，统计截至 2027-01-01。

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


2026-12-20 发布的 0.123.0（cli / electron / mobile 同版）带来三项架构与安全变化：

- **可选 Rust CLI/daemon 运行时**：`apps/cli-rs` 合入主分支，附带跨平台 E2EE runtime 与移动端 UniFFI；默认仍关闭，桌面与 CLI 需设 `LODY_CLI_RUNTIME=rust` 启用（连续崩溃 3 次自动退回 Node CLI），移动端在开发者模式中开启。CLI/daemon 密钥不再依赖系统钥匙串，改为仅所有者可读写的文件（0700 目录 / 0600 文件，带符号链接检查；Windows 使用仅所有者 DACL）；Electron 的 safeStorage 未变。
- **Code Collab v3 改为按需分页读取**：不再发布完整文件索引；加密工作区的远程读取改走签名 RPC，仅经认证的机器所有者可发现，回复密钥绑定目标与设备身份。
- **收紧加密工作区的明文出口**：E2EE 下禁用工作区数据导入导出、`workflow.zip` 明文导出前要求确认、模拟器预览对只读访客关闭、远程预览隧道提示走明文中继，CLI 导出目录与文件权限收紧至 0700/0600。

2026-12-25 发布的 0.125.0（cli / electron / mobile 同版）把 0.123.0 里可选的 Rust 引擎又往前推了一步：

- **桌面和 CLI 继续切到 Rust**：桌面端在 Nightly 的开发者选项里，用一个开关就能把整个桌面 UI 切到 Rust 引擎；开关关闭时，稳定版桌面不变（[PR #5130](https://github.com/LodyAI/Lody/pull/5130)）。CLI 会把本地工作区的 session 和 project 命令转给 Rust daemon；Rust 模式也能运行插件和工作流，并在加密工作区里托管插件身份。
- **私有加密会话**：私有加密会话在 Rust 和 TypeScript 两侧都能用，并会在已配对机器和原生客户端上保持同步。Roost 写入 turn 时改用公开的 owner ID，不再用签名种子。
- **兼容性**：仍停在 Roost 0.4.0 的客户端，包括当时的 iOS 和 Android 应用，在升级前会显示不完整的 v2 会话。

同日的 0.125.1 在 cli 和 electron 上加固了 ACP/MCP 相关的安全处理。

2026-12-26，main 新增公开包 `packages/cloudfs`（Apache-2.0）：一套与 Lody 业务解耦的 Rust 文件系统基础，用同一套接口覆盖纯本地目录和托管的 TiDB Cloud Filesystem，并支持本地与云之间按需迁移。配套规格 `specs/cloudfs-foundation.md` 仍标为草稿，列出的目标场景包括跨机器的 Bot Memory、不绑定单台机器的项目，以及工作区产物。开源边界的规则没有变化，托管同步后端和私有 Web 仍未开源。

2026-12-28 发布的 [0.126.0](https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.126.0) 让 Bot 可以带着记忆跨机器迁移：

- **跨机迁移**：Bot 所有者可以把 Primary 或 Specialist Bot 换到另一台在线机器，保留身份、链接、日程、连接器和记忆。记忆可以继续留在云端、从本地迁到云端、复制到目标机器，或重新创建。旧机器会停止该 Bot 的连接器和触发器；加密的共享机器不能作为迁移目标（[PR #5448](https://github.com/LodyAI/Lody/pull/5448)）。
- **可选云端记忆**：Bot 记忆可以选用托管的 CloudFS（TiDB Cloud Filesystem / Drive9）。本地开源构建仍然不连接云端，加密工作区和类型未知的工作区会拒绝使用这一功能（[PR #5170](https://github.com/LodyAI/Lody/pull/5170)）。
- **通过 Bot 管理 Bot**：新增 MCP 工具 `lody_bot_manage`，所有者可以让自己的 Bot 创建、更新、重置或归档其 Specialist Bot；队友会话和后台触发的会话不能使用（[PR #5441](https://github.com/LodyAI/Lody/pull/5441)）。
- **聊天渠道插件化**：聊天渠道改为插件形式，新增 Discord Bot 集成。

Lody 的 Bot 由此从绑定单台机器的执行者，变成可以携带记忆和渠道迁移的长期协作对象。托管的云端记忆仍是可选服务，本地开源构建与云服务之间的边界没有改变。对照 [[Agent-Orchestrator]]：后者在 0.16.3 下线了独立 Bot，改为每个项目一个协调者。

## 和相邻项目的差别

- 对照 [[Memoh]]：Memoh 开的是 agent 自己的电脑；Lody 开的是调度你已有 CLI 的控制面。
- 对照 [[OpenClaw]]：OpenClaw 是通用的本地优先助手网关，不以共享编码会话和差异为核心。
- 对照 [[Buzz]]：Buzz 的房间是团队聊天加 agent 入室；Lody 更接近「打开同一个编码会话接着下指令」。

品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。

### 2026-12-30：团队共享 Bot 改为工作区成员共用单一会话

2026-12-30 合并到 `main` 的 [PR #5569](https://github.com/LodyAI/Lody/pull/5569) 调整了团队共享 Bot（Team Shared Bots）的会话模型：此前每位工作区成员与同一个团队共享 Bot 对话都会各自生成私有会话，现在有权限的成员进入同一个当前会话，任务记录和上下文也随之合并。

权限与隔离边界仍保留：新建对话、连接器与 Bot 设置只对所有者开放；后台上下文、非当前会话以及其他成员的 Primary Bot 不因此共享。成员不能直接干预另一位用户正在进行的回合，其输入会作为新回合排队处理；当所有者回合与队友回合之间的工具暴露范围发生变化时，系统会结束原有的 [[ACP]] 会话。

### 2026-12-31：CLI 0.127.0 由执行任务的 CLI 统一提供待处理交互

[lody-cli-v0.127.0](https://github.com/LodyAI/Lody/releases/tag/lody-cli-v0.127.0)（2026-12-31）把待处理的审批、提问和计划改由实际执行任务的那台 CLI 直接提供（[PR #5562](https://github.com/LodyAI/Lody/pull/5562)），目的是解决「看到在等待却找不到对应问题」或「别的设备已回复、旧问题又冒出来」这类多设备不同步问题。同一版本还有：

- 所有者对远程机器上 Bot 的触发器和连接器的管理改走加密 RPC 通道（[PR #5573](https://github.com/LodyAI/Lody/pull/5573)）；
- 检测到多台设备使用相同机器 ID 时给出警告，同一安装只允许一个进程托管 agent 运行环境（[PR #5603](https://github.com/LodyAI/Lody/pull/5603)）；
- 上文团队共享 Bot 共用单一会话的改动随此版本发布。

思路和 [[OneCLI]] 3.6 的异步审批一致：待人处理的事项以执行方为唯一来源，多端只是查看和回复的入口。
