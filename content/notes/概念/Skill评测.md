---
title: Skill 评测
aliases:
  - skill eval
type: 概念卡
tags:
  - 概念
  - Skills
  - 评测
date: 2026-12-10
updated: 2026-12-18
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/emilkowalski/skills/pull/63
  - https://github.com/emilkowalski/skills/pull/64
  - https://github.com/emilkowalski/skills/pull/65
  - https://claude.dev/blog/unhobbling-agent-harnesses/
  - https://arxiv.org/abs/2612.02506
  - https://github.com/relai-ai/agent-eval-loop
publish: true
---

# Skill 评测

给 [[Skills]] 做评测，目的不是给 skill 打总分，而是回答一个问题：**这一段说明还在改变 agent 的行为吗？** 新模型需要的约束越来越少，skill 里很多段落可能已经不起作用，没有评测就不知道哪些可以删、改写之后是变好还是变坏。

## 定义

一个可复用的样本是 [emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，约 6.5 万星，截至 2026-12-10，太平洋时间）在 2026-12 合入的三个 PR，起因是 Anthropic 的《Unhobbling agent harnesses》：

1. **prompt-audit**（[#63](https://github.com/emilkowalski/skills/pull/63)）：去掉大写强调和硬性的 MUST / NEVER，改成「指令 + 理由」；强制的子 agent 分工改成可选。领域规则、具体数值、顺序确实重要的步骤和 Never Ship 清单保留不动。
2. **修自动加载的坑**（[#64](https://github.com/emilkowalski/skills/pull/64)）：很多 skill 开头写着「首次调用时只回一句问候」。agent 在任务中途自动加载 skill 时也可能套用这条，回一句问候就停下。改成只在用户不带请求、单独调用时生效。
3. **加评测**（[#65](https://github.com/emilkowalski/skills/pull/65)），五类：
   - `lint`：静态检查，每个 PR 都在 CI 里跑；
   - `triggers`：该加载的 skill 有没有加载，63 条提示，其中包括不该加载任何 skill 的近似问法；
   - `behavior`：同一任务开、关 skill 各跑一次，看差别；
   - `taste`：对渲染结果盲投；
   - `compare`：新旧 skill 在同一批用例上对比，旁边列出 skill 体积的变化。

首轮结果（#63 合入前，每个用例跑一次）：60 条触发提示里 59 条加载对了 skill；关掉 skill 时，agent 只在给 ⌘K 面板加动画、给下拉菜单用 `ease-in` 这类任务上出错，按钮按下、弹窗、toast 等已经做对。作者据此判断后面这几块 skill 可以写短。

## 用真实 PR 跑开关对照：MergeReady-Bench 与 agent-eval-loop

2026-12，RELAI 发布了 [[MergeReady-Bench]] 与配套开源工具 [relai-ai/agent-eval-loop](https://github.com/relai-ai/agent-eval-loop)（Apache-2.0），把仓库的历史合并 PR 转成可执行评测集，按 solved / merge-ready / trustworthy 三档检验 skill 开关对照。实测 6 个头部通用编程 skill 时，18/24 组合表现不如裸跑且更贵，再次印证「先在自己仓库跑 eval 再决定留不留」。挖掘该写哪些仓库专属规则的另一端工具见 [[agent-trace-analyzer]]。

## 和相近概念的差别

- 和 skill 的 lint、格式校验不同：lint 只查写法，behavior 对照才回答「有没有用」。
- 和团队层面的升级门槛互补：[[Skills团队治理]] 里，skill 升到更高一层要先过评测；这里讲的是评测本身怎么搭。
- 和「删规则」的动机相同，见 [[规则文件腐烂]]。

挑或写 skill 时，看它有没有 behavior 对照和近似问法的触发测试，比看星标数更靠谱。相关：[[前端设计Skills怎么串]]。入口：[[indexes/Skills]]、[[indexes/概念]]。
