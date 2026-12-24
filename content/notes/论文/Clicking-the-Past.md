---
title: "Clicking the Past：视频流 Computer-Use Agent 的历史误导失效与解耦定位"
type: 论文笔记
tags:
  - 论文
  - Computer-Use
  - Personal-Agent
date: 2026-12-24
updated: 2026-12-24
status: evergreen
source_bot: 监控 · Personal Agent
sources:
  - https://arxiv.org/abs/2612.33907
publish: true
---

# Clicking the Past：视频流 Computer-Use Agent 的历史误导失效与解耦定位

微软研究院论文 *Clicking the Past: When Screen History Misdirects Computer-Use Agents*（[arXiv:2612.33907](https://arxiv.org/abs/2612.33907)，2026-12-21）揭示了视频流 Computer-Use Agent（CUA）的一个普遍失效模式：把历史屏幕帧拼在当前帧之前，会显著拉偏点击坐标。

## 论文在做什么

随着 CUA 从单张静态截图演进到桌面视频流，模型需要历史帧来理解任务上下文（特别是目标线索在当前帧已消失的场景）。但作者发现跨 3B–397B 开源权重视觉模型均存在 **clicking the past** 现象：历史帧里的视觉 key 在 prefill 阶段污染当前帧表示，把点击坐标拉向目标「曾经所在」的旧位置。

- 在 167 段真实动态录屏测试中，加入历史帧使 8B 开源视觉模型的点击准确率从 85% 骤降至 9%。
- 在目标线索已消失的场景中，Qwen3-VL-8B 能正确说出 100/100 个目标名称，但只点中 2/100 个当前框。

## 主张与边界

作者提出免训练的 **Decoupled Grounding（解耦定位）** 原则：
1. **决策层（点什么）**：把包含历史帧的完整上下文交给模型，决定下一步要交互的目标是什么。
2. **定位层（点哪里）**：仅把当前单帧画面单独交给同一模型，输出目标在当前屏幕上的精确坐标。

该方案在真实动态录屏上将 8B 模型准确率拉回 81%（旧位误点降至 0%），并将 235B/397B 开源模型在消失线索场景下的准确率从 13%/47% 提升至 100%。边界在于多了一次当前帧的定位调用，需要在延迟预算内权衡。

## 有没有代码

论文摘要未列出公开代码仓库链接，但方法本身免训练，可在推理编排层直接实现。

## 可借鉴的点

做实时视频流或高频截图 CUA 时，不要把「带历史的意图推理」和「当前帧像素定位」塞进同一次带历史图像的推理调用；应把两者拆成两个阶段，与 [[FlashCUA]] 等低延迟推理优化配合使用。

相关主题见 [[FlashCUA]]、[[Personal-Agent品类对照]]、[[indexes/论文]]、[[indexes/Agent工程]]。
