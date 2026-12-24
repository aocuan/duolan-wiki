---
title: Hermes Agent
aliases:
  - Hermes
type: 项目卡
tags:
  - 开源项目
  - 个人网关
date: 2026-11-17
updated: 2026-12-24
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/NousResearch/hermes-agent
  - https://hermes-agent.nousresearch.com
  - https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0
  - https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6
  - https://www.gadgetpilipinas.net/2026/12/hermes-mobile-app-ios-android/
  - https://x.com/alexandrekerner/status/2133288614612111532
  - https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0
  - https://x.com/NousResearch/status/2135839714569867529
publish: true
repo: https://github.com/NousResearch/hermes-agent
license: MIT（LICENSE 追加第三方凭证说明，GitHub 识别为 NOASSERTION）
stars: 275799
verdict: 开源个人助手里的另一块事实底座，可完全自部署；官方托管层是另外的产品，不要默认等于开源云
---

# Hermes Agent

[Hermes Agent](https://github.com/NousResearch/hermes-agent) 是 Nous Research 的开源个人助手。官网是 [hermes-agent.nousresearch.com](https://hermes-agent.nousresearch.com)。许可证正文是 MIT。星标 275,799，统计截至 2026-12-24。

## 开源范围

主仓库按可自部署的助手来开源。官方另有付费托管（Hermes Cloud 一类）：每个 agent 一个容器、按天计费，模型费用另算。助手本身仍可完全自托管；托管层不要默认看成已经开源。

## 1.0 版（2026-12-08）

2026-12-08 发布 [v1.0.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.0)，结束 beta，定位从「本机 CLI」转向「可以一直开着的 agent」：

- **本地与云端一体**：重新设计的 Desktop 和 Webapp 默认启用；登录后，账号下的 Hermes Cloud 机器自动出现在机器列表里；整个 agent 可以导出成一个文件，或两步迁移到云端 agent。
- **远端 agent 操作本机，需要许可**：跑在云端、SSH 主机或远程地址上的 agent，可以在打开 Desktop 的那台电脑上执行命令、读写文件和操作屏幕。默认关闭，开启时可选每次询问或始终允许，危险命令审批仍然生效。
- **常驻能力**：登录即启动、加消息渠道不用重启、等手头任务做完再重启、子 agent 崩溃后续跑；prompt 缓存只在划算时保温（人工对话默认 1 小时，子 agent 和定时任务 5 分钟）。
- **跨机器群聊**：群聊可以拉其他机器上的 bot，并且能在对话中途调整成员。
- **无人值守的安全默认值**：agent 自己发起的回合（定时任务、唤醒、后台任务）一律不能合并、发版或推送到 `main`，默认开启。
- **许可证说明**：LICENSE 在 MIT 正文后追加了「第三方凭证与 fork 说明」：fork 和再分发必须自备 Google Cloud OAuth client，不能沿用 Nous Research 的；GitHub 因此把许可证识别为 NOASSERTION。二次开发时注意凭证不能照搬。

判断：开源部分仍可完全自部署，云端机器是官方托管服务，发布说明没有说云端部分开源。和 [[OpenClaw]] 相比，Hermes 更强调本地、SSH、云端一体的机器管理和跨机器群聊；「无人值守回合不能推 main」这条默认值，可作为常驻 agent 的通用护栏，见 [[长时间运行Agent的可靠性]]。

## Hermes Mobile 正式上架（2026-12-16）

Hermes Mobile（iOS / iPadOS / Android）结束测试，上架 App Store 和 Google Play（[Gadget Pilipinas 报道](https://www.gadgetpilipinas.net/2026/12/hermes-mobile-app-ios-android/)）。功能是聊天、定时 routine、连接外部服务、在手机上切换模型供应商；Machines 页可以在不同机器上的 agent 之间切换（自己的电脑、家用服务器、Hermes Cloud）。同日的 v1.0.5 把命名的 SSH 机器作为 agent 设备并加了 `hermes machines` 命令，[v1.0.6](https://github.com/NousResearch/hermes-agent/releases/tag/v1.0.6) 修了 Hermes Cloud 中继模式下手机推送断开的问题。

架构上手机只是网关的遥控端，agent 跑在自己的网关或 Hermes Cloud 上。社区给出的自托管接法（[X 上的教程](https://x.com/alexandrekerner/status/2133288614612111532)）：宿主机装 mobile connector 插件、让网关常驻，用 Tailscale serve 这类私网隧道把网关给手机访问，不要用会把 agent 暴露到公网的 funnel。注意两点：按这份教程，自托管模式下仍要登录 Nous 账号、注册 webapp 地址；主仓库 `apps/` 下只有桌面端等，没看到手机端源码，手机 App 不要当成开源部分。

判断：和 [[OpenClaw]] 一样走「自托管 agent + 官方移动端」路线，自托管用户不搬上云也能在手机上用；依赖点是账号和手机 App 由厂商控制。

## 和相邻项目的差别

- 对照 [[OpenClaw]]：两者经常被放在同一层比较，都是可自托管的个人助手 / 网关。
- 对照 [[nanobot]]：同一层里更轻的一条路线。
- 对照 [[Pi]]：Hermes 是完整产品；Pi 更常作为别的产品使用的循环和模型层。

品类见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。

## 1.1 版（2026-12-23，The Marquee Release）

2026-12-23 发布 [v1.1.0](https://github.com/NousResearch/hermes-agent/releases/tag/v1.1.0)（自 v1.0.0 以来约 9,880 次提交、约 2,250 个已合并 PR，汇总 v1.0.1–v1.0.8 补丁），核心演进集中在四个方向：

- **交互提速与多步操作**：Computer Use 改为多步连续规划而非每步停顿；桌面端实时语音（Voice Chat）响应速度压至一两秒级别；长对话上下文压缩改为后台进行，不再打断前台对话，断线恢复也不丢失进行中的任务。
- **跨机控制与细粒度授权**：支持「单 agent 控多机」，远端（Cloud/SSH）agent 首次尝试操控本机时改为按 agent 粒度的一次性卡片授权，替代原先粗粒度的整机开关。
- **插件生态与视频生成**：推出 Python Plugin SDK 首个 beta；目录插件调用 Nous Portal 时不再暴露用户 token；新增可控参考图/音视频片段的视频生成能力（需付费订阅或自备 `FAL_KEY`）。
- **部署策略**：保持开源可自部署，同时通过「一键复制本地 agent 到 Hermes Cloud」补齐托管云端路径，呈现「开源自托管 + 托管云并存」的个人 agent 形态。
