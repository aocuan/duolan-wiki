---
title: MaxKB
type: 项目卡
tags:
  - 开源项目
  - 企业知识
date: 2026-11-17
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 企业知识库
sources:
  - https://github.com/1Panel-dev/MaxKB
  - https://maxkb.cn
  - https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-8vq2-738c-w75h
  - https://github.com/1Panel-dev/MaxKB/releases/tag/v3.1.0
repo: https://github.com/1Panel-dev/MaxKB
license: GPL-3.0
stars: 23811
verdict: 相对好上手的企业智能体和知识库平台，但许可证是 GPL-3.0。改了再分发必须开源，不适合闭源二开。
publish: true
---

# MaxKB

[1Panel-dev/MaxKB](https://github.com/1Panel-dev/MaxKB)（GPL-3.0，星标 23,811，截至 2027-01-01；站点 [maxkb.cn](https://maxkb.cn)）是开源的企业智能体和知识库平台，定位是尽快搭出可问的应用，而不是提供一个宽松许可的内核。

和 [[FastGPT]]、[[Dify]] 常被放在「先能用」这一档。差别主要在许可证：GPL-3.0 对修改后再分发的要求更严。只在内部使用、可以接受 copyleft 时，可以把它当成现成产品；若计划改代码并闭源分发，不要选它。

选型见 [[企业知识库开源选型]]。入口：[[indexes/开源项目]]。

## 2026-12 安全公告

2.10.10 及以下版本的部分批量导出、删除和打标签接口没有校验文档是否属于 URL 指定的知识库，导出的压缩包也可能包含无权读取的附件。v2.10.11-lts 修复了这些问题（[安全公告](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-8vq2-738c-w75h)）。通用的防护和测试方法见 [[知识库对象级授权]]。

## 2026-12-31：v3.1.0 集中修复 13 条安全问题

[v3.1.0](https://github.com/1Panel-dev/MaxKB/releases/tag/v3.1.0) 除了新增工作流知识库工具节点和智能体知识库检索技能，发布说明里列了 13 条带 GHSA 编号的安全修复，集中在两类攻击面：

- **共享模型的密钥外带**：共享模型的用户或已登录用户可借可控的 `base_url`/`api_base` 把真实 provider API Key 发到外部主机（如 GHSA-8vj5-w6f2-vjxo、GHSA-2h83-23wp-986c、GHSA-mg8m-83jf-7xhr），或跨工作区消耗他人模型配额（GHSA-vr63-v4qr-v7r4）。
- **嵌套调用与会话失效不全**：匿名访客可借已发布的公开应用执行受登录保护的子应用（GHSA-cx89-q9qh-9m8g）；已注销的对话用户 token 可换成保留原用户 ID 的匿名 token 继续读历史（GHSA-484h-rpf4-x2q6）；批量文档接口信任调用方传入的对象 ID（GHSA-cxff-h4r6-fqgj、GHSA-3cmq-phfv-7xrr）；Python 工具沙箱可通过 `/proc/self/fd/N` 路径别名绕过隔离（GHSA-4v62-6hw3-vwqc）。

判断：知识库或 agent 平台一旦开放「模型共享」「公开应用调用子应用」和「代码沙箱」，鉴权要覆盖嵌套调用、注销后的 token 和外发 URL 校验。对象级检查的通用做法见 [[知识库对象级授权]]；跟踪这类平台的安全状态，除公告页外还要看发布说明。
