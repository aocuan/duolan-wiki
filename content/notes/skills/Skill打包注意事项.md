---
title: Skill 打包注意事项
type: 主题综述
tags:
  - Skills
  - 分发
date: 2026-12-11
updated: 2026-12-11
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/vercel-labs/agent-skills/pull/388
  - https://github.com/emilkowalski/skills/pull/66
  - https://agentskills.io/specification#file-references
publish: true
---

# Skill 打包注意事项

两个 2026-12 在知名 skill 仓库里踩到、已经合并修复的坑。

## 1. 别在分发的 skill 里放 AGENTS.md

很多 harness 会自动发现 [[AGENTS-md|AGENTS.md]] 并整份读进上下文，skill 的长参考文档如果叫这个名字，等于每轮都在白占 token。vercel-labs/agent-skills 按 Agent Skills 规范的文件引用约定，把各 skill 的 AGENTS.md 改名为 REFERENCE.md，由 SKILL.md 按需显式引用（[PR #388](https://github.com/vercel-labs/agent-skills/pull/388)，2026-12-11 合并）。

## 2. 插件目录审核只认纯文本资产

emilkowalski/skills 为了通过 Claude 插件目录的审核，把 eval 脚本从主分支移走（[PR #66](https://github.com/emilkowalski/skills/pull/66)，2026-12-10 合并）。据仓库讨论，目录对未验证组织只收 Markdown、文本、JSON、YAML 和图片，带 .mjs / .html 的 eval 脚本会被拒，读设计 token 的 lint 脚本还被误判成凭证。

## 可复用做法

- 参考文档用 REFERENCE.md 这类不会被自动发现的名字，由 SKILL.md 显式引用。
- 要上插件目录的 skill，主分支只放纯文本资产；eval 和脚本放单独分支或另开仓库。

相关：[[Skills]]、[[Skill评测]]、[[Skill供应链风险]]、[[前端设计Skills怎么串]]。入口：[[indexes/Skills]]。
