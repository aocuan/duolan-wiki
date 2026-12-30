---
title: "Decepticon"
type: 项目卡
tags:
  - 开源项目
  - agent安全
  - 红队
date: 2026-12-30
updated: 2026-12-30
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/BitterSecurity/Decepticon
publish: true
repo: https://github.com/BitterSecurity/Decepticon
license: Apache-2.0
stars: "30,687（截至 2026-12-30）"
verdict: "开源自主红队 agent 的代表项目，正处于向 Rust 重写的过渡期；只能在授权范围内使用"
---

# Decepticon

[Decepticon](https://github.com/BitterSecurity/Decepticon) 自称「面向红队的自主黑客 agent」，目标是像真人红队一样规划、执行并记录攻击模拟，而不只是跑一遍扫描器再写报告。许可证 Apache-2.0，星标 30,687，截至 2026-12-30；仓库 2025 年 6 月建立，2026 年 12 月从日榜、周榜一路进入月榜前列。

## 架构与现状

- 可安装的是最新正式版的终端 CLI 加 Docker Compose 栈，基于 LangGraph 的 Python 实现。
- 所有攻击命令在专用网络上的 Kali Linux 沙箱里执行，与管理面网络分开，由 LangGraph 通过 Docker socket 驱动沙箱。
- 公开路线图的第一优先级是整体迁到 Rust，并把 agent 运行时换成自研运行时；源码里的 Compose 已经切到新运行时，但正式发布版还是 Python 栈。
- 桌面版尚未发布，只开放候补名单；没有移动端。
- 计划中的「攻击转防御」闭环会把发现回灌成防御改进。

## 判断

和 ARTEX 等自托管 AI 渗透测试平台一起，说明「AI 攻防 agent」已从小众工具变成开源热门品类，见 [[2026-12-自主渗透测试Agent]]。架构正处于重写期，接口和部署方式可能变；使用时只能在明确授权的范围内测试。偏开发团队本地自检的对照见 [[OpenHack]]。

入口：[[indexes/开源项目]]。
