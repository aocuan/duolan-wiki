---
title: Continuous User Memory 模态贡献量化
type: 论文笔记
tags:
  - 论文
  - PersonalAgent
  - 记忆
date: 2026-12-21
updated: 2026-12-21
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2612.29118
publish: true
---

# Continuous User Memory 模态贡献量化

论文 *Quantifying Modality Contribution in Continuous User Memory*（MacPaw AI&Research，[arXiv:2612.29118](https://arxiv.org/abs/2612.29118)，2026-12-17）系统评估了桌面个人 Agent 在持续采集用户活动、构建长期记忆时，不同观测模态与命题合并策略的实际贡献与成本权衡。

## 论文在做什么

评估四种桌面观测模态（屏幕像素 Screen、OCR 文本、无障碍树 Accessibility Tree / AX、交互元数据）各自及两两组合在持续用户记忆构建中的效果，并对比四种命题合并策略（区分重复信息、状态更新与周期性行为，同时控制记忆体积膨胀）。

## 主张与边界

- **单模态表现**：屏幕像素（Screen）与 OCR 文本的准确率与稳定性最高；任意两两组合均可进一步提升效果。
- **性价比最优点**：综合准确率与计算/存储成本，**无障碍树（AX）+ 交互元数据**提供了最佳的精度—效率权衡。
- **两层互补**：模态选择决定「能采集到什么知识」，命题合并策略决定「哪些知识能长期有效留存」。

## 有没有代码

论文摘要未注明开源代码仓库。

## 可借鉴的点

构建本机常驻记忆系统（如桌面历史回溯类能力）时，不必默认走高成本的全量高频截屏 + 视觉模型解析；在 macOS / Windows 上优先利用系统辅助功能树与交互事件流，按需辅以 OCR 或截屏，是更可持续的端侧工程路线。

相关条目见 [[Personal-Agent品类对照]]、[[Agent记忆与聊天记录工具]]、[[indexes/论文]]。
