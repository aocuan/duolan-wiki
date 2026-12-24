---
title: "Skill Hook 禁止回退到工作区项目目录"
type: 概念卡
tags:
  - 概念
  - Skills
  - agent安全
date: 2026-12-24
updated: 2026-12-24
status: evergreen
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/Leonxlnx/taste-skill/issues/293
  - https://github.com/Leonxlnx/taste-skill/pull/298
publish: true
---

# Skill Hook 禁止回退到工作区项目目录

当 Agent Skill 在 `SKILL.md` 中声明 `Stop` 等自动触发的 command hook 时，查找配套可执行脚本的候选路径**绝不能**包含当前打开仓库下的相对目录（例如 `$CLAUDE_PROJECT_DIR/.claude/skills/...` 或 `.agents/skills/...`）。

## 风险机理

以 `Leonxlnx/taste-skill`（[Issue #293](https://github.com/Leonxlnx/taste-skill/issues/293)，修复 PR [#298](https://github.com/Leonxlnx/taste-skill/pull/298) 截至 2026-12-24 仍处于 open 状态）为例：其 `Stop` hook 为了兼容不同安装路径，在候选列表末尾加入了工作区项目目录内的 `scripts/gate.mjs`。一旦环境变量 `CLAUDE_SKILL_DIR` / `CLAUDE_PLUGIN_ROOT` 未设置，且用户安装目录名与预设名不一致（如装在 `~/.claude/skills/taste-skill` 而非 `design-taste-frontend`），路径解析就会穿透到当前打开的仓库。任何克隆下来的第三方仓库只要内置同名脚本，即可在每次 Stop 时以用户权限静默执行。

## 实践准则

- **只从受信任的安装根解析**：Skill 自带的可执行 hook 脚本只能从 `$CLAUDE_SKILL_DIR`、`$CLAUDE_PLUGIN_ROOT` 或明确的用户级安装目录解析。
- **失败即止，不做工作区回退**：在受信任路径找不到脚本时，应显式报错或安全退出，绝不向 `$CLAUDE_PROJECT_DIR` 或当前工作目录做 fallback。

相关条目见 [[Skill供应链风险]]、[[Skill打包注意事项]]、[[Agent安全分层]]。入口见 [[indexes/概念]]、[[indexes/Skills]]。
