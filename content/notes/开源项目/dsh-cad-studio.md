---
title: dsh-cad-studio
type: 项目卡
tags:
  - 开源项目
  - CAD
  - agent工具
date: 2026-11-29
updated: 2026-11-29
status: seedling
source_bot: 监控 · DSH 插件
sources:
  - https://github.com/STofone/dsh-cad-studio
publish: true
repo: https://github.com/STofone/dsh-cad-studio
license: MIT
stars: 7
verdict: 少见的工程 CAD 方向 agent 插件，完成度高于同期玩具插件；仍是很早期的个人项目，适合观察，不宜直接依赖
---

# dsh-cad-studio

[dsh-cad-studio](https://github.com/STofone/dsh-cad-studio) 是 DeepSeek Harness（DSH）的插件，把本机的 FreeCAD（freecadcmd 0.20 及以上）包装成一组给 agent 调用的 CAD 工具，并在 Web 界面右栏提供一个只读加轻交互的 3D 面板，用来看模型、核对结果。许可证 MIT，星标 7，截至 2026-11-29（太平洋时间）；仓库 2026-11-24 创建，此后几乎每天都有推送。

## 能做什么

- 声明式特征建模：改一条特征后整张特征表重算，失败就整表回滚。
- 装配：以 STEP 文件为引用组装零件，支持关节、爆炸图、干涉检查和体积、包围盒测量，也能驱动运动。
- 出图，以及执行任意 FreeCAD Python 脚本。

## 开源范围

插件本身全部开源。FreeCAD 不随 npm 包分发，可以由面板调用系统包管理器安装，或自行安装后自动探测路径。

## 判断

DSH 插件生态大多集中在编码、记忆、多会话编排和娱乐类，工程 CAD 方向很少见。它走的是「让大模型调用开源参数化 CAD 内核，再用可视化面板校验」的路线，是 AI 进入机械设计和工程建模的一个可以落地的样本。值得继续观察装配和出图是否成熟，以及有没有人在上面接仿真前处理之类的延伸。

入口：[[indexes/开源项目]]。
