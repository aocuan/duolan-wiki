---
title: QM
type: 项目卡
tags:
  - 开源项目
  - 团队agent
  - harness
date: 2026-12-04
updated: 2026-12-04
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/yc-software/qm
  - https://labs.ycombinator.com/qm/
publish: true
repo: https://github.com/yc-software/qm
license: MIT
stars: 16285
verdict: 按团队而不是个人助理设计的开源 agent harness，隔离优先、按人和房间划分作用域；值得长期跟它的权限模型和多作用域记忆设计
---

# QM

[QM](https://github.com/yc-software/qm) 是 yc-software 开源的「多人 agent harness」，入口在 Slack 和网页，部署在自己的云上，用自己的模型和密钥。许可证 MIT，星标 16285，截至 2026-12-04（太平洋时间）；2026 年 12 月初首次上 GitHub 周榜。

## 设计要点

- **先隔离，再协作**：每个人有自己隔离的工作区，同时可以在频道、群聊和项目里和同一个 agent 协作。
- **按作用域划分**：每个人、每个房间各有独立的记忆、文件、密钥视图、权限、定时任务、小应用和持久沙箱。
- **常驻运行**：每个 agent 有自己的电脑和记忆，按定时任务和 webhook 在人不在时继续干活。
- **管理与共享**：管理员设组织级的安全和共享策略、限定可用模型；skill 归属于某个作用域，可以授权共享，经管理员批准后推广到全组织，也能从 git 仓库导入 skill 包。
- 底层用 [[Pi]] 接多家模型，部署不绑定单一厂商。

## 开源范围

整套服务开源，可以自己部署（官方也列了几家云平台的一键部署入口）；全托管版本由第三方提供，不是这个仓库本身。

## 和相邻项目的差别

- 对照 [[Buzz]]、[[Cumora]]：它们是人和 agent 同处的团队房间，QM 更强调每个人的私有作用域和权限边界，不是「所有人挤进同一个 Session」。
- 对照 [[Omnigent]]：Omnigent 重在会话分享和共驾，QM 重在团队级的部署、权限和后台任务。
- 个人桌面方向的同期样本见 [[OpenWorker]]。

品类见 [[AI-Native组织对照]]。入口：[[indexes/开源项目]]。
