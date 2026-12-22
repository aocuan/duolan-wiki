---
title: 去中继 Agent 互联与读写分离沙箱
type: 概念卡
tags:
  - 概念
  - 安全
  - PersonalAgent
  - Agent工程
date: 2026-12-22
updated: 2026-12-22
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/
  - https://muse.ai/blog/how-we-built-muse-network
publish: true
---

# 去中继 Agent 互联与读写分离沙箱

当个人 agent 从「单人云端电脑」演进到「代表不同用户互相通信协同（Agent-to-Agent）」时，它会天然同时满足提示词注入的**致命三要素**（私密数据 + 不可信外部输入 + 对外通信能力）。去中继互联 + 读写分离沙箱是一种系统级防线：中心服务端不碰明文消息与密钥，外部对话的「读权限」和「外发权限」在进程与容器层面彻底解耦。

## 工程范本（Meta Muse Network，2026-12-21）

Meta 发布的 Muse Network 让用户各自的个人助手可以直接协同排期、传话与共享协作空间（Shared Spaces）。其工程博客给出了两道可复用的底层设计：

1. **去中继的 VM-to-VM 端到端加密**：依托每用户独立 VM，两台 VM 之间建立内层 Noise 加密通道（各自独立的 `hatch-authd` 守护进程保管 32 字节连接密钥）。中心后端仅负责核验社交关系身份、签发短期准入票据与吊销连接，不中转消息内容也不持有解密密钥；邀请链接的密钥放在 URL `#` fragment 之后，服务端与发起请求的模型均不可见。
2. **读写分离沙箱（Peer Cell + 独立审查守护进程）**：每段外部 agent 对话运行在独立的 `peer cell` 容器内，与用户凭据库和主对话隔离；读取外部消息的 agent **没有直接发信权限**，只能生成草稿，再由独立守护进程 `Hatch` 的审查器按该连接的共享边界规则放行。

## 为什么值得开源与自托管项目参考

- **把防外泄做成确定性边界**：即使外部发来的消息成功诱导了处理该会话的模型，受感染的模型在 `peer cell` 里既拿不到凭据库，也无法直接调用外发通道，只能把草稿交由外部策略层审核。
- **按关系设定最小共享面**：例如协同约饭时，对方 agent 只需要收到「周四有空」，不需要读取整个日历。

## 和相近概念的差别

- 和 [[Agent安全分层]]：这是把第 2 层（隔离）、第 4 层（凭据不进模型环境）与第 7/8 层（模型外动作裁决）组合落地到跨用户 Agent-to-Agent 场景的具体架构样本。
- 和 [[NOCA]]：NOCA 聚焦单机桌面 / computer-use 场景下的模型外部确定性防线；去中继互联与读写分离沙箱解决的是多用户、多 VM 之间的跨信任域通信问题。
- 产品对照见 [[Personal-Agent品类对照]]（Muse 本身闭源托管、不可自部署，但该通信与隔离模式可直接供开源自托管 agent 借鉴）。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
