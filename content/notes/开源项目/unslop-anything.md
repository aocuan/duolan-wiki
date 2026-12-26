---
title: "unslop-anything"
type: 项目卡
tags:
  - 开源项目
  - Skills
  - 前端
  - UI审查
date: 2026-12-26
updated: 2026-12-26
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/erkamyaman/unslop-anything
  - https://github.com/erkamyaman/unslop-anything/blob/main/skills/unslop-anything/SKILL.md
publish: true
repo: https://github.com/erkamyaman/unslop-anything
license: MIT
stars: "5,249（截至 2026-12-26）"
verdict: 跨 Web 与移动端的 UI/UX 静态扫雷 + 诊断修复 Skill，适合作为已有产品迭代前后的自动质检层
---

# unslop-anything

[erkamyaman/unslop-anything](https://github.com/erkamyaman/unslop-anything)（JavaScript + Rust/JS 扫描器，MIT 许可，星标 5,249，截至 2026-12-26）是一个面向编码 Agent 的全栈 UI/UX 审查与去「AI 味」修复 Skill，覆盖 Web（React / Next.js / Vue / Svelte / Tailwind 等）以及移动端原生与跨端框架（SwiftUI / UIKit / Jetpack Compose / React Native / Flutter 等）。

## 核心机制与开源范围

- **先体验崩坏、后视觉套路**：把问题优先级明确排在「慢列表、乱跳按钮、任务中弹窗、布局抖动、敷衍报错」等真实交互硬伤之前，其次才是紫色渐变等视觉模板，同时警惕「替换紫渐变之后的新一代精致模板味」（slop 漂移）。
- **静态检测器 + 六命令闭环**：内置确定性代码扫描器，配合六个 Skill 命令形成闭环：`review`（评分诊断）、`treat`（诊断并验证修复）、`style`（切换 `material-you` / `ios-native` / `monochrome` / `editorial` 四套现成体系）、`scan`（纯代码快扫）、`chart`（维护项目级上下文）与 `follow-up`（前后对比复审）。
- **开源范围**：Skill 定义与静态扫描器以 MIT 协议完整开源。

## 和相邻项目的差别

- 对照 `impeccable` 与 `oil-ui`（见 [[前端设计Skills怎么串]]、[[UI-Skill目标式指令]]）：在基础设计 Skill 普及之后，`unslop-anything` 与 `impeccable` 同属「审查与控制层」，差异在于 `unslop-anything` 覆盖了移动端原生/跨端框架，并用确定性静态规则先做代码扫雷，更适合已有产品或多端仓库在迭代前后跑自动质检。

入口：[[indexes/开源项目]]、[[indexes/Skills]]、[[前端设计Skills怎么串]]。
