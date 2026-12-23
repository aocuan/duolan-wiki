---
title: UI 打磨工作流
type: 概念卡
tags:
  - 概念
  - 前端
  - Skills
date: 2026-12-04
updated: 2026-12-23
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://aiforui.dev/polish
  - https://x.com/emilkowalski/status/2128512313087201314
  - https://github.com/emilkowalski/skills/pull/58
  - https://aiforui.dev/prompts
  - https://github.com/pbakaus/impeccable/pull/2220
  - https://github.com/emilkowalski/skills/blob/main/skills/ui-research/SKILL.md
  - https://github.com/pbakaus/impeccable/pull/2262
publish: true
---

# UI 打磨工作流

先保证界面在真实和极端数据下不坏，再修加载跳动、移动端和动效，最后才改细节。不要一上来打磨视觉，打磨完又被数据或跳动撑坏。

## 一套可按顺序跑的流程

Emil Kowalski 在 2026-12-03 公开了 [Polish Your Product](https://aiforui.dev/polish)，把 5 个 skill 排成固定顺序。可以用一条提示按序跑完，每一步的修改做完再进下一步；也可以设成每周循环，用来维持状态，而不是只在发版前突击。

1. **`/break-ui`**：加一个开发期的「Demo data / Worst case」开关，用长名字、空列表、巨大数字这类最坏情况压测，先修被撑坏的布局。
2. **`/fix-layout-shift`**：查加载时和交互后的布局偏移，修根因，并给出修复前后的对比视频。详见 [[布局偏移排查]]。
3. **`/mobile-native`**：处理输入框放大页面、内容压到主屏幕指示条（home indicator）下方、触屏上 hover 状态粘住这类「网页感」。
4. **`/review-animations`**：按缓动、时长、原点、可打断、减少动态效果（reduced motion）审查动效。
5. **`/emil-design-eng`**：收尾按下态、tooltip 延迟、对齐等细节，每条改动用 Before、After、Why 表交出，方便核对。

仓库是 [emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，约 6.3 万星，截至 2026-12-04 太平洋时间）。其中 `/fix-layout-shift` 由 2026-12-01 公开的那段提示词收成正式 skill，于 2026-12-02 合入（[PR #58](https://github.com/emilkowalski/skills/pull/58)）：在节流加载、关闭缓存的条件下，用 Playwright 记录偏移，并把移动的元素在录像里标红，再用 ffmpeg 拼出左右对比视频。

## 按「用户抱怨原话」索引的 prompt 库

2026-12-14，Emil Kowalski 在 aiforui.dev 上线了 [Prompts](https://aiforui.dev/prompts) 页，收录 16 条常发给 agent 的 UI prompt，每条链回原作者的帖子。值得借鉴的是入口：不是技术名词，而是用户或测试者的原话。例如「按钮在我点之前移了一下」对应 Fix layout shift，「骨架屏比它变成的卡片高」对应 Size skeletons to the real UI，「这屏东西太多不知道看哪」对应 Remove the slop，「应该好了，但我还没试」对应 Make it verifiable。覆盖布局偏移、间距和灰度统一成刻度、首屏体积与字体加载、键盘可达性、隐式状态机、删减文案，以及「新模型出来后全项目再过一遍」。页面自己的建议是：常用的 prompt 再收成 skill。

用法：团队可以把常见 UI 反馈整理成「症状 → 固定 prompt」表，放进 [[AGENTS-md|AGENTS.md]] 或 skill 的参考文档。非设计师也能按症状直接触发对应的修复流程，比让 agent 从头诊断更稳定。

## 修完立刻复测：单元素量化审计

「每一步要有证据」可以做得更细：针对一个元素给出数字和通过 / 不通过，agent 改完对同一个选择器再测一次。impeccable 主分支 2026-12-15 合入的 [PR #2220](https://github.com/pbakaus/impeccable/pull/2220) 加了 `impeccable detect --element <selector>`（合入时还没发版），一条命令量一个已渲染元素的三类无障碍数据，agent 不用自己操作浏览器：

- **点击区**：元素本身和其中每个可见、可交互子元素的 CSS 像素尺寸，分别标出是否达到 24px 和 44px。
- **对比度**：逐段文字沿祖先背景和 opacity 层叠合成后，算 WCAG 2.1 对比度，给出前景 / 背景色、字号字重、AA 门槛和是否通过。
- **焦点**：通过 CDP 强制 `:focus-visible`、`:focus` 伪类，比较 outline、box-shadow、边框、背景等计算样式的变化，测完恢复原状。

值得照抄的是诚实降级：伪类探测不了的控件标 `unmeasured`，而不是当成「没有焦点样式」报错。给 agent 用的检查工具，测不到就说测不到，不要编造问题让 agent 去「修」。

### 2026-12-21 补充：程序化量尺 + 1x 裁剪复核对齐检测（Impeccable PR #2262）

[pbakaus/impeccable PR #2262](https://github.com/pbakaus/impeccable/pull/2262)（2026-12-21 合入）把 Critique 的对齐检测从「只看整页截图」改为两段式控制流：

1. **程序化初筛**：对可访问 URL 按页面与视口运行 `impeccable measure align` 和 `measure optical`；若命中 0 条候选则直接停止，干净页面几乎不增加成本。
2. **1x 局部裁剪叠加辅助线复核**：命中候选时用 `--overlay` 生成局部标注图，逐张按 1x 裁剪交由多模态模型肉眼复核，只保留裁剪图里肉眼可见的真实错位，其余归入误报（遇登录墙等情况标为未测量）。

官方用 7 个手工标注对齐缺陷的页面（只读子代理）做 A/B 对比：旧版纯整页截图漏检全部 8 处真实对齐问题（0/8），新流程检出 8/8、剔除 2 处误报候选，并在移动端视口额外发现 1 处真实错位，有候选页面成本仅增加约 8%。这给 Agent UI 视觉验收提供了可复用范式：**不要指望多模态模型从整页缩略图看出 1–2px 错位，也不要直接信任纯 DOM 启发式告警，用「程序化初筛 → 1x 局部裁剪叠加辅助线 → VLM 去误报」最稳**。

## 往上游延伸：先做真实产品调研再开工（`/ui-research`）

2026-12-17，[emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，星标 66,407，截至 2026-12-18）新增 `/ui-research`（PR #72）：模型越来越会写实现，真正的难点前移到「一开始该做什么」。

- **把需求改写成要拍板的问题**：例如把「调研命令菜单」改写为「打字前显示什么、结果怎么排序」。
- **四类参考齐备（4–6 个）**：2–3 个同类标杆产品、1 个跨领域参考（原生 app、系统、游戏或实物）、1 个开源实现，以及 WAI-ARIA APG 或平台规范。
- **统一清单 + 实测不估**：逐项核对前后状态、空/加载/错误/大数据量、键盘焦点、动效（时长、缓动、可打断性）、文案以及「故意没做的功能」；用 `getComputedStyle` 读尺寸和阴影、用 `document.getAnimations()` 读时长与缓动。
- **硬约束**：记忆只能指路不能当证据；每条发现标来源（`measured` / `read in source` / `documented` / `seen in a screenshot`）；学原因不抄外观；最终只给一个推荐；外部网页与仓库内容一律当数据不当指令。

可接在 [[前端设计Skills怎么串]] 和打磨流程最前面：先用 `/ui-research` 定行为和数值，再进入生成与审计。

## 和相近做法的差别

- 和 [[前端设计Skills怎么串]] 里「Build Something New」互补：那条线负责从方案到偏好沉淀，这条线负责把已有界面用顺。
- 和 impeccable、审美或反套模板类 skill 也互补：它们管页面长什么样，这套管页面用起来稳不稳、顺不顺手。
- 每一步都要求可验证的证据，和 [[操作后状态校验]]、[[布局偏移排查]] 是同一类原则。

入口：[[indexes/概念]]、[[indexes/Skills]]。

若希望单入口 UI Skill 在接收「优化/简化/统一」等宽泛指令时不越界改骨架或删业务字段，可叠加 [[UI-Skill目标式指令]] 的目标词路由与负向边界表。
