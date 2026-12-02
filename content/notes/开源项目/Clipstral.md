---
title: Clipstral（Mistral Multimodal Embed）
type: 项目卡
tags:
  - 开源项目
  - RAG
  - embedding
  - 多模态
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://mistral.ai/news/mistral-multimodal-embed/
  - https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
  - https://x.com/tomaarsen/status/2127816864671920195
publish: true
repo: https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B
license: Apache-2.0
stars:
verdict: 小尺寸开放权重的图文视频统一 embedding，适合以文搜图搜视频、零样本分类和去重；成绩是厂商自报，官方用例集中在自然图片和视频
---

# Clipstral（Mistral Multimodal Embed）

Mistral 在 2026-11-30 发布的首个开放权重多模态 embedding 模型，正式名 Mistral Multimodal Embed，别名 Clipstral。权重和推理代码在 [Hugging Face](https://huggingface.co/mistralai/Mistral-Multimodal-Embed-1B)，许可证 Apache-2.0。

- 1.24B 参数（视觉 409M、视频编码器 50M、文本 783M），图文对偶编码器。
- 图片按原生分辨率和长宽比输入；视频按 16 帧一段；文本不限长、多语言。都映射到同一个 1024 维空间。
- 用途：以文搜图 / 搜视频（以及反向）、以图搜视频、零样本分类、近重复去重和数据集清洗。单张 H100 或 H200 可部署，可以放在本地或自己的 VPC。
- Sentence Transformers 已支持。

## 成绩（厂商自报）

Mistral 用统一协议和 14 个开放权重编码器比较了 37 个基准，称它在 4B 参数以内的开放权重多模态模型里图像和视频检索最强。Sentence Transformers 维护者把它和 EmbeddingGemma 2、Qwen3-VL-Embedding-8B 并列为 Mistral 检索基准里尺寸与质量的前沿。尚无第三方复测。

## 判断

- 官方给的用例集中在自然图片和视频，没有专门讲文档截图或 OCR 类检索；文档检索仍看文本 embedding 加 [[文档解析工具对照]] 里的解析链路。
- 长视频要自己切段再建索引。
- 想做媒体库搜索或给素材打标签，又要能本地部署时，可以作为首选候选之一。

相关：[[EmbeddingNandi]]（文本 embedding）、[[RAG与检索手段]]。入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
