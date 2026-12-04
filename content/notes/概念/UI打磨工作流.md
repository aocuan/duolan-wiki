---
title: UI 打磨工作流
type: 概念卡
tags:
  - 概念
  - 前端
  - Skills
date: 2026-12-04
updated: 2026-12-04
status: seedling
source_bot: 研究 · 前端设计 Skills
sources:
  - https://aiforui.dev/polish
  - https://x.com/emilkowalski/status/2128512313087201314
  - https://github.com/emilkowalski/skills/pull/58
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

## 和相近做法的差别

- 和 [[前端设计Skills怎么串]] 里「Build Something New」互补：那条线负责从方案到偏好沉淀，这条线负责把已有界面用顺。
- 和 impeccable、审美或反套模板类 skill 也互补：它们管页面长什么样，这套管页面用起来稳不稳、顺不顺手。
- 每一步都要求可验证的证据，和 [[操作后状态校验]]、[[布局偏移排查]] 是同一类原则。

入口：[[indexes/概念]]、[[indexes/Skills]]。
