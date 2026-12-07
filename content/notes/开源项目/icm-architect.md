---
title: icm-architect
type: 项目卡
tags:
  - 开源项目
  - skills
  - agent工程
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/RinDig/icm-architect
  - https://arxiv.org/abs/2603.16021
publish: true
repo: https://github.com/RinDig/icm-architect
license: MIT
stars: 7513
verdict: 「薄 harness、厚文件」路线的一个具体方法论，可审计、不绑厂商；适合长期多阶段、要交接的工作，对一次性小任务偏重
---

# icm-architect

[icm-architect](https://github.com/RinDig/icm-architect) 是一个遵循开放 Agent Skills（`SKILL.md`）格式的 skill：把一个流程或问题设计成 ICM（Interpretable Context Methodology）工作区，或把已有的文件夹、仓库、笔记库重构成这种结构。许可证 MIT，星标 7,513（截至 2026-12-06，太平洋时间），仓库 2026-10 下旬后没有新推送，2026-12 初因在日榜单日涨星而再次被注意。背后的论文是 [Interpretable Context Methodology: Folder Structure as Agentic Architecture](https://arxiv.org/abs/2603.16021)（arXiv 2603.16021，2026-03）。

## 核心思路

用目录结构代替编排代码：编号文件夹表示顺序，层级表示上下文范围，普通 markdown 文件承载状态，入口文件是 [[AGENTS-md|AGENTS.md]]。单个 agent 在对的时间读对的文件，就能做多 agent 框架的事，人也能直接打开文件夹看到系统状态。

三个基本单元：

- **sequence**：编号步骤，上一步的产物是下一步的输入。
- **shelf**：同形文件的文件夹。
- **catalog**：向下指引的小索引文件。

组合出 Pipeline、Record library、Knowledge bundle、Context map、System map 等形态。每一步结尾设检查点（人、脚本或小模型），最后用「walk test」验证：没有记忆的 agent 只靠文件就能定位、执行并汇报状态。它有 Build 和 Restructure 两种模式，后者先盘点现有文件、提出迁移图，经确认再迁移。

## 判断

- 和 [[薄技能与重框架]] 讨论的方向一致：把流程外化成文件，而不是堆编排代码。论文自己也限定了适用面：顺序式、每步有人审阅的流程，而不是复杂并发系统。
- 优点是不绑定厂商、可审计；代价是对一次性小任务偏重。
- 相关概念：[[Skills]]、[[Harness]]。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
