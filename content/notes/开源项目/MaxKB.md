---
title: MaxKB
type: 项目卡
tags:
  - 开源项目
  - 企业知识
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 研究 · 企业知识库
sources:
  - https://github.com/1Panel-dev/MaxKB
  - https://maxkb.cn
  - https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-8vq2-738c-w75h
repo: https://github.com/1Panel-dev/MaxKB
license: GPL-3.0
stars: 23776
verdict: 相对好上手的企业智能体和知识库平台，但许可证是 GPL-3.0。改了再分发必须开源，不适合闭源二开。
publish: true
---

# MaxKB

[1Panel-dev/MaxKB](https://github.com/1Panel-dev/MaxKB)（GPL-3.0，星标 23,776，截至 2026-12-29；站点 [maxkb.cn](https://maxkb.cn)）是开源的企业智能体和知识库平台，定位是尽快搭出可问的应用，而不是提供一个宽松许可的内核。

和 [[FastGPT]]、[[Dify]] 常被放在「先能用」这一档。差别主要在许可证：GPL-3.0 对修改后再分发的要求更严。只在内部使用、可以接受 copyleft 时，可以把它当成现成产品；若计划改代码并闭源分发，不要选它。

选型见 [[企业知识库开源选型]]。入口：[[indexes/开源项目]]。

## 2026-12 安全公告

2.10.10 及以下版本的部分批量导出、删除和打标签接口没有校验文档是否属于 URL 指定的知识库，导出的压缩包也可能包含无权读取的附件。v2.10.11-lts 修复了这些问题（[安全公告](https://github.com/1Panel-dev/MaxKB/security/advisories/GHSA-8vq2-738c-w75h)）。通用的防护和测试方法见 [[知识库对象级授权]]。
