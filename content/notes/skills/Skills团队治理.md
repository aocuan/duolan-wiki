---
title: Skills 团队治理
type: 主题综述
tags:
  - Skills
  - 治理
date: 2026-12-10
updated: 2026-12-10
status: evergreen
source_bot: 研究 · 工程 Skills
sources:
  - https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/
publish: true
---

# Skills 团队治理：谁能发、默认开哪些、凭什么升级

skills 到了团队规模，核心问题就从「怎么写」变成「谁能发布、默认开哪些、凭什么升级」。目前公开规模最大的样本是 Uber 工程博客 2026-11-23 的《[How Uber Evals 1 Million Agent Skill Invocations a Month](https://www.uber.com/us/en/blog/optimizing-ubers-agent-skills/)》。

## 结论

默认开启的集合要小，并靠评测把关；其余 skill 分层发布，越往上要求越高。这和「只保留真正改变结果的约束」是同一个思路，见 [[规则文件腐烂]]。

## 要点

- **规模**：Uber 的共享 skill 市场从 2025 年 10 月的 1 个增长到一年后的 5,000 多个，agent 一个月内调用 skill 超过 100 万次，覆盖 Claude Code、OpenCode、Codex 和内部 agent。
- **统一放在一个 Git 仓库**：版本控制天然给每个 skill 一个负责人、一次评审和一份历史。
- **三层**：
  - 领域层：任何团队都能开自己的领域，自己指定评审人，一位同事批准并通过 CI 就能发布，不用等中心团队。
  - 核心层：用得广的 skill 升到这里，由团队维护和测试，平台团队审每一次改动。
  - 全员默认开启层：约 100 个通用 skill，新员工第一次用就有，覆盖 PR、代码评审、工具接入、数据分析和聊天。
- **升级要过评测**：skill 想往上升一层，先跑评测系统，并通过质量和有用性检查。
- **按需加载控制成本**：始终加载的只有名称和描述（约 100 token）；正文在 skill 运行时才加载，控制在 500 行以内；脚本和参考文件只在用到的那一步读取。

## 怎么借鉴

- 想在团队里推 skills，可以直接照搬「领域 / 核心 / 默认开启」三层，再配合固定版本、审查脚本权限等供应链做法，见 [[Skill供应链风险]]。
- 升级门槛用评测而不是主观评审，评测怎么搭见 [[Skill评测]]。

相关：[[Skills]]、[[薄技能与重框架]]。入口：[[indexes/Skills]]。
