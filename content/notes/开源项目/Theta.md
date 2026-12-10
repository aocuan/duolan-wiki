---
title: Theta
type: 项目卡
tags:
  - 开源项目
  - 模型
  - 权重空间学习
date: 2026-12-09
updated: 2026-12-09
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://weightspacelabs.ai/theta/
  - https://github.com/weightspacelabs/theta
  - https://huggingface.co/collections/weightspacelabs/theta
  - https://news.ycombinator.com/item?id=50823377
publish: true
repo: https://github.com/weightspacelabs/theta
license: MIT
stars: 490
verdict: 「把模型权重当数据」的第一个基础模型级尝试，重建精度还不够用，但对模型检索、谱系追踪和快速适配有长期价值，值得跟
---

# Theta

[Theta](https://weightspacelabs.ai/theta/) 是 Weight Space Labs 与圣加仑大学在 2026-12-08 发布的模型。它的训练数据不是文本或图像，而是神经网络的权重本身：从 320 多万个 Hugging Face 开放权重模型里筛出 5 万个，约 1,700 亿个权重 token，训练出 3B 参数的编码器-解码器。它能把任意网络编码成紧凑的潜在向量，再解码回能用的权重。

## 为什么值得关注

- **潜空间可微、平滑。** 官方类比 Stable Diffusion 不直接改像素、而是在自编码器潜空间里移动；Theta 给神经网络提供了这样的潜空间，可以在单卡上用梯度几秒内「移动」一个模型来适配任务。
- **模型嵌入。** 相关模型在潜空间里聚在一起，可用于模型库检索和溯源。
- **对照路线。** 另一种做法是让大模型把权重当文本读、靠推理去改（文中称 Weight Space Programming），每个模型要花大量 token，且每次编辑都是离散的猜测。

## 开源范围

200M、1B、3B 三个尺寸的权重放在 [Hugging Face](https://huggingface.co/collections/weightspacelabs/theta)（模型卡标注 MIT），示例代码在 [GitHub](https://github.com/weightspacelabs/theta)（MIT，490 星，截至 2026-12-09，太平洋时间）。

## 判断

还在很早期，官方自己报告的重建精度有明显损失，离「直接编辑生产模型」还远。可以先当作模型库检索和谱系分析的新工具看待。HN 首发讨论热度较高。

入口：[[indexes/开源项目]]。
