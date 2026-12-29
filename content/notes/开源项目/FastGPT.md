---
title: FastGPT
type: 项目卡
tags:
  - 开源项目
  - 企业知识
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 研究 · 企业知识库
sources:
  - https://github.com/labring/FastGPT
  - https://fastgpt.io
  - https://github.com/labring/FastGPT/security/advisories/GHSA-2m6j-8r8j-j4f7
  - https://github.com/labring/FastGPT/security/advisories/GHSA-qxcw-5q7j-mf44
repo: https://github.com/labring/FastGPT
license: Apache-2.0（附加条件）
stars: 30249
verdict: 开箱即用的知识库和流程编排。许可证在 Apache-2.0 之上限制多租户托管和去标识，不适合当作可以随便拿去改的内核。
publish: true
---

# FastGPT

[labring/FastGPT](https://github.com/labring/FastGPT)（星标 30,249，截至 2026-12-29；站点 [fastgpt.io](https://fastgpt.io)）是一套知识库和可视化流程产品，强调数据处理、检索问答和应用编排，适合想尽快用上、不先改内核的团队。

许可证主体是 Apache-2.0，但附加了条件：把源码拿去运营与官方类似的多租户托管服务，需要另行取得授权；控制台里的标识和版权信息也不能随便去掉。这和 [[Dify]] 是同一类「能看能跑、再分发或对外托管要另算」的许可，不是纯 Apache。

若目标是二次开发企业检索内核，更宜对照 [[WeKnora]] 或 [[Onyx]]；文档解析很重时，检索层可看 [[RAGFlow]]。选型总表见 [[企业知识库开源选型]]。

入口：[[indexes/开源项目]]。

## 2026-12 安全公告

4.18.3 及以下版本中，分享链接关闭全文显示后，访客仍可能通过一个引用读取接口读到未被引用的文档分块；访客还可能在自己的会话中执行本应由管理者执行的反馈操作。两处都在 v4.18.4 修复（[分块读取公告](https://github.com/labring/FastGPT/security/advisories/GHSA-2m6j-8r8j-j4f7)、[反馈操作公告](https://github.com/labring/FastGPT/security/advisories/GHSA-qxcw-5q7j-mf44)）。通用的防护和测试方法见 [[知识库对象级授权]]。
