---
title: WeMM-Embedding
type: 项目卡
tags:
  - 开源项目
  - embedding
  - 多模态
date: 2026-12-10
updated: 2026-12-10
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://github.com/Tencent/WeMM-Embedding
  - https://arxiv.org/abs/2612.15097
publish: true
repo: https://github.com/Tencent/WeMM-Embedding
license: Apache-2.0（README 标注；GitHub 识别为 NOASSERTION）
stars: 1919
verdict: 把文本、图像、文档截图、音频和带原声的视频放进同一个向量空间的开放权重 embedding 家族；音视频联合编码是亮点，文本检索并不突出，分数均为自报
---

# WeMM-Embedding

[WeMM-Embedding](https://github.com/Tencent/WeMM-Embedding) 是腾讯微信视觉团队的多模态 embedding 模型家族。2026-12-08 发布的 **WeMM-Embedding-Omni** 有 0.9B、3B、5B、9B、35B-A3B 五个尺寸（35B-A3B 是 MoE，每个 token 约激活 3B 参数），全部支持 Matryoshka 维度裁剪；0.9B 另有 GGUF 版。README 标注 Apache License 2.0（GitHub 的许可证识别显示为 NOASSERTION），星标 1,919（截至 2026-12-10，太平洋时间）。技术报告见 [arXiv 2612.15097](https://arxiv.org/abs/2612.15097)。

## 开源范围

- 权重在 Hugging Face，仓库里有推理示例、服务化部署和 MMEB-v3 评测脚本。
- 能把文本、图像、文档截图、单独音频和带原声的视频编码到同一个向量空间，也接受多种模态交错的输入；视频可以只编码画面、只编码音轨或两者一起。

## 自报成绩

- MMEB-v3（190 项任务的平均分）：0.9B 为 58.1，35B-A3B 为 65.4。
- MVEB（带音轨的视频）：0.9B 为 63.2，35B-A3B 为 71.3。
- 分项里文本只有 45.6（0.9B）到 54.8（35B-A3B），明显低于图像和文档截图。
- 复现脚本里的视频按每段 64 帧取样，而官方评测配置默认 8 帧，比较时要注意口径。

## 判断

延续 2026 年底开放权重多模态 embedding 扎堆发布的趋势；特别之处在于把音频和带原声的视频做进同一个模型。分数都是自报，选型前应在自己的语料上复测；纯文本检索仍应先看专门的文本模型。

## 和相邻项目的差别

- 对照 [[Clipstral]]、[[OpenEmbed]]：同为图文视频统一 embedding；WeMM-Embedding-Omni 多了音频和音视频联合编码。
- 对照 [[Nemotron-3.5-Retriever]]：后者偏多语言文本和文档图像检索，并配重排模型。

综述见 [[RAG与检索手段]]。入口：[[indexes/开源项目]]。
