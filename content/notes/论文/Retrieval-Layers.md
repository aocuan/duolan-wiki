---
title: "Retrieval Layers：把检索做成模型内部可训练的稀疏注意力层"
type: 论文笔记
tags:
  - 论文
  - RAG
  - 长上下文
date: 2026-12-30
updated: 2026-12-30
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.44477
  - https://github.com/rohunagrawal/retrieval-layers
publish: true
---

# Retrieval Layers：把检索做成模型内部可训练的稀疏注意力层

*Retrieval Layers: Fast End-to-End Retrieval with Sparse Attention*（[arXiv:2612.44477](https://arxiv.org/abs/2612.44477)，2026-12-28）认为，常规 RAG 是套在模型外面的脚手架：查找环节无法端到端训练，把检索到的大段文本 prefill 进上下文也会拖慢后续生成。

## 论文在做什么

在 LLM 里插入一层可学习的稀疏交叉注意力：外部文本离线编码成潜空间里的 key/value 条目，生成时只取最相关的 top-k 条目做交叉注意力，而不是把原文塞进上下文。检索环节因此可以端到端训练，文档增删只需增删对应条目。

作者在 Qwen3-4B 上插入一层并用自建的 SFT 和 RL 数据后训练，得到 ReLay-LM。论文报告：

- 多跳 QA 上准确率高于普通 RAG 和后训练过的 RAG，单次查询首 token 延迟降低 3 倍以上；
- 长对话回忆表现好；
- 大海捞针检索扩展到 3,200 万 token。

## 有没有代码

论文称代码、数据和权重全部公开，仓库为 [rohunagrawal/retrieval-layers](https://github.com/rohunagrawal/retrieval-layers)（截至 2026-12-30 星标 6，仓库未声明许可证）。

## 可借鉴的点

这是「检索内化进模型」路线的一个完整开源样本，和长上下文还是 RAG 的争论直接相关。目前只在 4B 规模和学术基准上验证，离替代生产 RAG 还远；落地前要看更大规模的复现，以及何时检索、文档更新后是否需要重训编码器。检索方法的全景见 [[RAG与检索手段]]。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
