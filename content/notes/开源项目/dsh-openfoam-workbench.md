---
title: dsh-openfoam-workbench
type: 项目卡
tags:
  - 开源项目
  - CFD
  - agent工具
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 监控 · DSH 插件
sources:
  - https://github.com/yakovlev-i-a/dsh-openfoam-workbench
  - https://awesome-dsh-plugin.com/p/yakovlev-i-a/dsh-openfoam-workbench/
publish: true
repo: https://github.com/yakovlev-i-a/dsh-openfoam-workbench
license: Apache-2.0
stars: 2
verdict: 少见的、工程质量扎实的开源 CFD agent 插件；「薄常驻提示 + 按需 skill + 工具强制规范」的结构值得借鉴；1.0 之前接口仍会变
---

# dsh-openfoam-workbench

[dsh-openfoam-workbench](https://github.com/yakovlev-i-a/dsh-openfoam-workbench) 是 DeepSeek Harness（DSH）的原生插件，给 agent 一整套操作开源 CFD 软件 OpenFOAM 的工作面。许可证 Apache-2.0，星标 2，截至 2026-12-01（太平洋时间）；仓库 2026-11-23 创建，此后一周内提交超过 100 次，发版频繁。

## 能做什么

按 README（v0.9.59）：58 个工具，加十几个按需加载的 skill，覆盖算例搭建与检查、网格、求解器开发、多区域共轭传热（CHT）、可持续的后台长任务、离屏渲染（ParaView）、论文复现和经验库。

- 在 OpenFOAM 14（openfoam.org 分支）和 v2606（ESI/OpenCFD 分支）上用黄金算例验证，ParaView 6.2 渲染；仓库带 394 个测试。
- 有 release 包，一行命令安装，也可以钉到具体 tag 或 commit；已收录进 awesome-dsh-plugin 目录。
- 会改物理设置的工具默认先给预览，改库和函数要审批，每次改动带编号可撤销。
- 1.0 之前，工具和磁盘约定可能在小版本之间变化。

## 值得借鉴的设计

常驻提示（`CORE.md`）很薄，流程性知识放进按需加载的 skill，约定由工具强制执行，而不是指望模型记住。这是把专业工程软件接给 agent 的一种可复用结构，也符合 [[薄技能与重框架]] 里「规范能写成检查就写成检查」的思路。

## 和相邻项目的差别

- 对照 [[dsh-cad-studio]]：同属 DSH 插件里少见的工程软件方向，一个接参数化 CAD（FreeCAD），一个接 CFD 求解与后处理。
- 对照 [[blender-skills]]：都是把一条专业软件工作流拆成工具加 skill；Blender 那套是纯 skill 包，这个是带工具和测试的插件。

入口：[[indexes/开源项目]]。
