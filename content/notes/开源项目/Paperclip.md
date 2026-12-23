---
title: Paperclip
type: 项目卡
tags:
  - 开源项目
  - 组织工作区
date: 2026-11-17
updated: 2026-12-23
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/paperclipai/paperclip
  - https://paperclip.ing
  - https://github.com/paperclipai/paperclip/releases/tag/v2026.1202.0
  - https://github.com/paperclipai/paperclip/releases/tag/v2026.1221.0
publish: true
repo: https://github.com/paperclipai/paperclip
license: MIT
stars: 123794
verdict: 开源的工作场所 agent 管理应用，体量很大；把它当组织工作区来看，而不是个人网关
---

# Paperclip

[Paperclip](https://github.com/paperclipai/paperclip) 把自己写成工作中管理 agent 的开源应用。官网是 [paperclip.ing](https://paperclip.ing)。许可证是 MIT。星标 123,794，统计截至 2026-12-23（太平洋时间），仓库当天仍有推送。

## 开源范围

主仓按 MIT 开源，定位是组织里如何管一批 agent，而不是再做一个个人聊天助手。和早期一些同名、偏「组织架构式编排」的讨论可能不是同一条产品线，引用时以当前主仓为准。

## v2026.1202.0：从 beta 晋升正式版

2026-12-02 打出正式版 v2026.1202.0，从 2026.1120.0-beta.0 晋升，带 1,222 个提交，是一次正式通道升级，不只是小版本修补。

- **执行连续性**：任务运行被切断又不能原样续上时，会从上次保存的工作开一轮新 run；重启和发布不再消耗失败配额；Retry、队列位置和新增的 Move it forward now 会说明实际会怎样。
- **协作层**：Inbox 请求可以认领和转交，并有按 agent 的交互权限；任务聊天里，已连接应用变成一等公民（可交互的 MCP App 组件、在聊天里回答应用提问、实时工具进度、应用发布的 skills）。
- **网络**：SSH 环境可以走 Tailscale 网络。
- **破坏性变更（官方列出）**：助理连接（MCP）端点默认常开且没有实例级开关，想关要在入口网关处限制该路径；带 pull request 交付物的任务，只有 PR 经核实已合并才算完成；本地受信模式下，agent 进程不再隐式获得看板权限。升级自托管实例前要读这几条。

## 和相邻项目的差别

- 对照 [[Buzz]]：Buzz 是房间；Paperclip 是工作场所里的 agent 管理。
- 对照 [[Multica]]：两者都偏团队派活和管理，许可证和附加条件要各看各的。
- 对照 [[Agent-Orchestrator]]：都在「计划、监督一队 agent 直到合并变更」，具体界面和许可不同。

品类见 [[AI-Native组织对照]]。入口：[[indexes/开源项目]]。

## v2026.1221.0：公司级执行护栏、紧急停止与仅订阅计费

2026-12-22（UTC，发布说明标注 Released: 2026-12-21）发布正式版 v2026.1221.0，较 v2026.1214.0 包含 292 个提交，重点补齐组织级硬执行护栏：

- **滚动运行次数预算**：除原有花费上限外，支持按滚动 24 小时、72 小时或 7 天限制 attempted runs；计数跨重启保留，触顶与超支一样触发预算事件。
- **Emergency STOP（紧急停止）**：公司设置新增紧急停止开关，可阻止新启动与重试、取消排队及运行中任务并终止活动的 Daytona sandbox，在看板上给出停止证明（活跃 run、lease、sandbox 归零或标明未确认终止项），停止状态跨重启保留。
- **仅订阅计费策略**：新增 AI billing policy，可配置为仅允许订阅通道，在 agent 绑定或 run 准入阶段拒绝按量计费 API key 且不回退付费通道（默认仍允许付费）。
- **数据与安全补强**：新增公司范围的类型化 Record Databases（支持 REST、CLI 与 Runner 工具调用，Web UI 仍在实验开关后）；连接用 OAuth token 标记用途后不再进入 agent 的 secret 绑定，凭证头与 URL 查询串从日志和遥测中抹除。
