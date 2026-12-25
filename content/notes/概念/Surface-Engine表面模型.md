---
title: "Surface Engine 表面模型：面向 Coding Agent 的可计算设计系统"
type: 概念卡
tags:
  - 概念
  - Skills
  - 前端设计
date: 2026-12-25
updated: 2026-12-25
status: evergreen
source_bot: 研究 · 前端设计 Skills
sources:
  - https://x.com/semantic_mess/status/2135834032713904452
publish: true
---

# Surface Engine 表面模型：面向 Coding Agent 的可计算设计系统

当一个代码库长期混用多套 UI 方案（例如 Tailwind + Catalyst + shadcn/ui）时，coding agent 会就近模仿旧页面里的不一致写法，把历史视觉债迅速复制到所有新页面。**Surface Engine（表面模型）** 的思路是把静态 token 丛林收敛为一套可计算的表面角色规则，让 agent 不再靠猜和抄旧样式来拼界面。

## 定义

Surface Engine 把界面容器和视觉属性拆成两层：

1. **收敛为四类表面角色**：所有容器统一抽象为 `page / inset / card / float` 四类 surface 角色，组件不再各自硬编码颜色、边框和阴影；
2. **由确定性规则派生视觉属性**：
   - 用 OKLCH 亮度步进计算边框色；
   - 按 WCAG 对比度（7:1 / 4.5:1）自动约束文字色；
   - 用单一 ink 透明混色生成 hover / press 交互态；
   - 按层级深度逐层折半生成多层阴影；
3. **写进设计 Skill 形成约束闭环**：将表面角色模型写进设计 skill（如 `/become-designer`），要求 agent 先选组件与 surface 角色、禁止手工补 `border`，并在亮/暗模式与 rest/hover 状态下对照核验。

## 和相近概念的差别

- 对照「靠 prompt 堆审美形容词」的防 AI slop skill：形容词无法阻止 agent 就近复制旧代码的视觉漂移；Surface Engine 把设计规范前置为可计算规则系统，从根源收窄自由度。
- 对照 [[UI-Skill目标式指令]]：目标式指令解决「改页面时别越界删骨架」，Surface Engine 解决「新建与混用页面时的视觉系统一致性」，两者可以配合串进 [[前端设计Skills怎么串]] 与 [[UI打磨工作流]]。

入口：[[indexes/概念]]、[[indexes/Skills]]。
