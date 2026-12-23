---
title: UI Skill 的目标式指令与防越界停止条件
type: 概念卡
tags:
  - 概念
  - Skills
  - 前端设计
date: 2026-12-23
updated: 2026-12-23
status: evergreen
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/oil-oil/oil-ui/releases/tag/v0.38.0
  - https://github.com/oil-oil/oil-ui/blob/main/references/goal-directives.md
publish: true
---

# UI Skill 的目标式指令与防越界停止条件

Agent 收到「帮我优化/简化这个页面」等宽泛 UI 指令时，常见失控点是顺手重写布局骨架、删掉业务字段或跨页面乱改。用「单入口目标词 + 负向边界表 + 明确停止条件」把宽泛动词收束成可执行契约，是前端设计 Skill 控制波及面的有效做法。

## 定义

以 [oil-oil/oil-ui](https://github.com/oil-oil/oil-ui)（MIT，星标 4,795，截至 2026-12-23）在 v0.38.0 新增的 `references/goal-directives.md` 为例，单入口 UI skill 将常见请求收束为 7 个单词目标指令（`优化/improve`、`简化/simplify`、`设计感/craft`、`换风格/explore`、`统一/unify`、`手机端/mobile`、`评审/review`），核心在于三层约束：

- **写死「不能动什么」与「何时停」**：`简化` 禁删业务功能与数据（只能后移、收起或弱化）；`手机端` 禁动桌面端样式；`评审` 只读不改；`换风格` 给出 3 个首屏对比页后强制停等用户选择。
- **高波及操作分两轮**：`统一`（跨页 token 与组件治理）首轮只交冲突清单与标准建议、禁止改文件，等确认后第二轮再一次性落代码，避免选错标准污染全站。
- **可截图验收的微契约**：动手前先列 3–5 条能在截图上直接对照的改动点（禁写「提升层次感」类空话），改后按同视口同状态拼前后对比图（`--stitch` / `--crop`）；同一处改两次仍不满意则转 `换风格`，而非继续死磕局部细节。

## 和相近概念的差别

- 对照把控制层拆成多个独立子命令的做法（如 Impeccable）：「单入口 + 目标词路由 + 负向边界表」降低用户的命令记忆成本，同时保留同样严格的操作护栏。
- 对照 [[UI打磨工作流]] 与 [[操作后状态校验]]：打磨工作流侧重端到端的调研、自检与回归顺序，目标式指令侧重把用户的自然语言意图翻译成「允许改动范围 + 停止条件」，两者可叠加使用。

相关综述见 [[前端设计Skills怎么串]]，入口见 [[indexes/概念]]、[[indexes/Skills]]。
