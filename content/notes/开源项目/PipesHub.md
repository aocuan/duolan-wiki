---
title: "PipesHub"
type: 项目卡
tags:
  - 开源项目
  - 企业知识
  - 权限
date: 2026-12-29
updated: 2026-12-30
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/pipeshub-ai/pipeshub-ai
  - https://github.com/pipeshub-ai/pipeshub-ai/releases/tag/v2.0.0-rc.1
  - https://github.com/pipeshub-ai/pipeshub-ai/releases/tag/v2.0.0
  - https://github.com/pipeshub-ai/pipeshub-ai/blob/main/LICENSE
publish: true
repo: https://github.com/pipeshub-ai/pipeshub-ai
license: "Apache-2.0（ee/ 目录为企业许可）"
stars: "4,231（截至 2026-12-30）"
verdict: "可自托管的企业搜索与 agent 上下文层；2.0 正式版把权限同步和 SAML 移入付费功能，选型时要分开评估"
---

# PipesHub

[PipesHub](https://github.com/pipeshub-ai/pipeshub-ai) 自称面向 AI agent 和企业搜索的开源上下文层，连接 Slack、Google Drive、Jira、GitHub、Microsoft 365 等数据源，为人和 agent 提供带权限控制的搜索和引用答案，并提供 MCP、SDK 和内置 agent。星标 4,231，截至 2026-12-30。

## 开源范围

主体采用 Apache-2.0，`ee/` 目录及标注为企业代码的文件采用 PipesHub Enterprise License。可以自托管，也可以使用 PipesHub Cloud。

2026-12-29（北京时间）发布的 [v2.0.0-rc.1](https://github.com/pipeshub-ai/pipeshub-ai/releases/tag/v2.0.0-rc.1) 是测试版，官方明确说不要用于生产。该版本宣布项目仍开源、可免费运行，但两项功能改为需要 Business 或 Enterprise 许可：

- **权限同步**：搜索、聊天和 agent 只向每个人展示其在源应用中有权打开的内容。
- **SAML 单点登录**。

已在使用这些功能的安装，升级后有 21 天宽限期。到期仍没有许可时，SAML 登录停止，公司级连接器的数据只对添加该连接器的人可见；数据不会删除，安装许可后功能恢复。

存储方面，用安装程序新建的部署把文档和图谱都放进 PostgreSQL，不再运行 MongoDB 和 Neo4j，仍保留 Qdrant 和 Redis。已有安装继续使用原来的数据库；这一版的 Helm chart 和离线包也仍使用旧的数据库组合。

## 2.0 正式版（2026-12-30 更新）

[v2.0.0](https://github.com/pipeshub-ai/pipeshub-ai/releases/tag/v2.0.0) 已于 2026-12-29（UTC）正式发布，自 1.3.0 起合入 2,700 多个 PR，预发布版宣布的收费边界照原样落地：权限同步和 SAML 需要 Business 或 Enterprise 许可密钥。补充几点：

- 已在用权限同步的安装有 21 天宽限期；到期无密钥时，公司级连接器的记录只对添加者可见，最多 5 人可以各自为同一数据源添加个人连接器。SAML 没有宽限期，没有密钥就不能用。
- 许可页内可以直接购买 Business 席位，也可以申请 14 天试用或免费的开发密钥。
- 升级会先下载全部内容再改动，新增状态、日志、诊断和备份/校验/恢复命令，发布镜像带签名；官方提醒有两项存储升级不可回退，升级前要备份。
- 新增按权限过滤的知识图谱浏览，以及默认关闭的 agent harness（Beta）：运行可跨重启续跑，审批和提问在对话里等待，编码引擎在沙箱中执行。

## 判断

这是开源核心（open-core）调整收费边界的一个样本：基础系统仍能免费自部署，但企业多人使用时最需要的权限隔离和单点登录进入付费层。评估可自部署的企业搜索项目时，要分开核对「能不能免费跑起来」和「多人权限隔离能不能免费用」，并在升级前检查许可变化。

## 和相邻项目的差别

- 对照 [[Onyx]]：同样属于企业搜索 / 知识问答，也是核心开源、企业目录另有许可。PipesHub 在 2.0 中明确调整了权限同步的收费方式，比较两者时应按具体版本核对哪些权限功能免费。

选型见 [[企业知识库开源选型]]，权限测试见 [[知识库对象级授权]]。入口：[[indexes/开源项目]]、[[indexes/企业知识与本体]]。
