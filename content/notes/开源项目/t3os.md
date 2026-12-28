---
title: "t3os"
type: 项目卡
tags:
  - 开源项目
  - Agent电脑
date: 2026-12-28
updated: 2026-12-28
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/pingdotgg/t3os
  - https://github.com/pingdotgg/t3os/blob/main/docs/why.md
  - https://github.com/pingdotgg/t3os/blob/main/docs/security.md
  - https://x.com/theo/status/2136536844557033622
publish: true
repo: https://github.com/pingdotgg/t3os
license: MIT
stars: "1,649（截至 2026-12-28）"
verdict: “机器本身就是沙箱”的 agent 专用系统镜像，早期 alpha；隔离靠整台机器与主力电脑分开，代价是机器上的 agent 权限很大
---

# t3os

[pingdotgg/t3os](https://github.com/pingdotgg/t3os)（MIT，星标 1,649，截至 2026-12-28）是一套基于 Ubuntu 26.04 的系统镜像和安装脚本，装在闲置电脑上，专门给 agent 使用。README 自称早期 alpha（0.0.8），并写明它“只是 Ubuntu 上的一堆改造”，不是新的 Linux 发行版。安装会清空目标电脑的磁盘。

## 开源范围

- 仓库是 MIT 许可的脚本；安装时从 Ubuntu、GitHub 等处下载软件包，Claude Code、Codex 等工具从各自厂商下载。
- 安装可以由编码 agent 按剧本完成，也可以手动完成。装好后通过 T3 Code 远程下指令，可选 Tailscale 从外网访问。
- 每个 agent 会话按需获得一块独立屏幕，各有自己的鼠标和键盘，多个 agent 做 computer use 时不会互相抢屏幕。
- 遥测只有一次可退出的“安装完成”上报。

## 设计取向

作者的取向和常见做法相反：不内置沙箱，也不靠 skills、全局文件或自定义工具去约束 agent，而是提供 agent 最熟悉的 Ubuntu 环境，`sudo` 不需要密码。项目文档把这概括为 “The machine is the sandbox”：边界画在整台电脑外面，而不是每条命令外面，前提是不把私人资料放在这台电脑上。安全文档也列出了代价：agent 能读写机器上的所有文件和其他 agent 的登录信息，磁盘不加密，没有快照和回滚。

作者称自己在多台机器上使用后，机器引起的 agent 报错比在 Mac 上少约 70%（作者自述，未经独立验证）。

## 和相邻项目的差别

- 对照 [[sandbox-runtime]]、[[microsandbox]]：这些项目在一台机器内部隔离 agent 的进程或容器；t3os 不做内部隔离，而是把一台专用机器整体交给 agent。
- 对照 [[agent-infra-sandbox]]：后者把浏览器、终端和桌面装进容器；t3os 直接改造一台真实电脑。

## 判断

它代表“agent 电脑”的一种思路：与其把 agent 关进沙箱，不如给它一台可以随便折腾的专用机器。适合有闲置电脑、愿意把 agent 的工作和其他资料彻底分开的人。相关分层见 [[Agent电脑与沙箱层]]。

品类见 [[indexes/品类]]、[[indexes/开源项目]]。
