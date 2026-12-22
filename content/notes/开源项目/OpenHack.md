---
title: OpenHack
type: 项目卡
tags:
  - 开源项目
  - 安全
  - Agent工程
date: 2026-12-22
updated: 2026-12-22
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/openhackai/OpenHack
  - https://openhack.com
publish: true
repo: https://github.com/openhackai/OpenHack
license: AGPL-3.0
stars: 4250
verdict: 本地优先的源码审计与授权渗透测试 Harness，适合作为 DevSecOps 静态+动态联合安全验证的参考实现
---

# OpenHack

[OpenHack](https://github.com/openhackai/OpenHack) 是一个本地优先的开源 AI 安全扫描与授权渗透测试框架（Pentest Harness），把静态源码审查（SAST）与动态 Web 应用授权渗透测试整合在同一套 agent 工作流里。开发者选定代码仓库或授权目标并接入自选大模型后，即可在终端或本地浏览器看板中复核发现的漏洞。

许可证为 AGPL-3.0，星标 4,250（统计截至 2026-12-22）。

## 开源范围

主体代码以 AGPL-3.0 开源（TypeScript），本地运行，支持接入外部大模型 API；商业或闭源二次分发需留意 AGPL-3.0 传染性条款。

## 核心特点

- **白盒与黑盒联动**：将源码静态审计与运行时动态渗透验证放进同一条 agent 流水线，减少纯静态扫描的误报与纯黑盒测试的盲区。
- **本地开发团队自检导向**：强调在本地终端与浏览器看板里复核结果，而非只面向专业红队的无人值守攻击平台。

## 和相邻项目的差别

- 对照 [[2026-12-自主渗透测试Agent]] 中走热的红队全自动攻击框架（如 Decepticon）或重量级自托管平台（如 ARTEX）：OpenHack 更偏向开发团队本地自检与 DevSecOps 自动化审计对照。
- 安全边界提醒：与所有开源渗透测试 agent 一样，仅可用于明确获得授权的目标与自有代码库。

品类见 [[indexes/开源项目]]，趋势观察见 [[2026-12-自主渗透测试Agent]]。
