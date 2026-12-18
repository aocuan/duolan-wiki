---
title: EmbeddingGemma for Biomedicine
type: 项目卡
tags:
  - 开源项目
  - RAG
  - 多模态
date: 2026-12-18
updated: 2026-12-18
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://blog.google/innovation-and-ai/technology/health/embeddinggemma-biomed/
  - https://huggingface.co/google/embeddinggemma-biomed
publish: true
repo: https://huggingface.co/google/embeddinggemma-biomed
license: Health AI Developer Foundations Terms of Use
stars:
verdict: 端侧可离线的生物医学多模态统一 embedding，代表「端侧离线 + 跨模态统一空间 + MRL 压缩」的垂直行业 RAG 形态
---

# EmbeddingGemma for Biomedicine

[EmbeddingGemma for Biomedicine](https://huggingface.co/google/embeddinggemma-biomed) 是 Google DeepMind 于 2026-12-17 发布的开放权重生物医学多模态 embedding 模型，基于 EmbeddingGemma 2 的端侧多模态架构，将医学影像（胸片、乳腺 X 光、病理切片等）、临床文本和单细胞基因表达映射到同一个 768 维向量空间。

## 开源范围与许可

权重在 Hugging Face 公开，但**不是** MIT 或 Apache-2.0，而是遵循 **Health AI Developer Foundations Terms of Use**；用于生产或二次分发前须单独核对条款边界。

## 关键设计

- **模块化与端侧离线**：可按需加载 270M（纯文本）或 440M（图文）编码器，LiteRT-LM 压缩版小于 200 MB，适合在医院内网或终端完全离线运行检索与 RAG。
- **长上下文与维度截断**：支持 8,192 token 上下文和 Matryoshka 表示学习（MRL，768→512/256 维），Sentence Transformers 已直接支持。
- **评测表现（官方自报）**：在 33 个生物医学主基准中 32 个领先，26/27 个影像与临床文本任务超过参数量近两倍的 MedSigLIP，6 个单细胞线性探测基准全部领先 scFoundation/Geneformer；搭配 MedGemma 2 在合成纵向病历问答上用 top-5 检索达到 95.0% 准确率（金标上限 97.4%）。以上均为官方报告，仍待独立复测。

## 和相邻项目的差别

- 对照 [[Clipstral]]、[[WeMM-Embedding]]、[[OpenEmbed]]：那些面向通用多模态检索；EmbeddingGemma for Biomedicine 针对强隐私、强专业术语的医疗场景，把体积压到端侧离线可用。
- 对照 [[SPECTER3]]：SPECTER3 偏学术论文与专利文本检索，这里把影像、临床记录和单细胞数据放进同一空间。

检索趋势见 [[RAG与检索手段]]。入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
