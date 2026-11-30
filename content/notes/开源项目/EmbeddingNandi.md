---
title: EmbeddingNandi
type: 项目卡
tags:
  - 开源项目
  - RAG
  - embedding
date: 2026-11-29
updated: 2026-11-29
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://huggingface.co/collections/FrontiersMind/embeddingnandi
  - https://www.frontiersmind.ai/blog/embeddingnandi/
publish: true
repo: https://huggingface.co/FrontiersMind/EmbeddingNandi-450M
license: Apache-2.0
stars:
verdict: 小参数、长上下文的多语种开源 embedding，补上印度语言的空白；成绩是作者自报，还没有第三方复测
---

# EmbeddingNandi

FrontiersMind 在 Hugging Face 上开源的 embedding 模型（Apache-2.0），2026-11-19 发布，分两个尺寸：150M（768 维，16K 上下文）和 450M（1024 维，32K 上下文）。底座是自家的 NandiBERT 双向编码器，可以直接用 Sentence Transformers 加载（模型带自定义代码，加载时要允许远程代码）。

一个模型覆盖英文、13 种印度语言（包括 Hinglish 这类用拉丁字母拼写的印度语言），以及阿拉伯语、印尼语和马来语。

## 成绩（作者自报）

作者称用同一套开源 MTEB 代码重跑了所有对比模型：450M 平均 74.2，高于 EmbeddingGemma 2 的 71.4 和 Qwen3-Embedding-0.6B 的 69.7；优势主要在印度语言，代码检索 78.4。只看英文时 Qwen3-Embedding-0.6B 仍领先（70.1 对 67.6）。

## 判断

适合需要处理南亚语种、又想用小模型和长上下文的检索场景。只做英文或中文时，没有理由优先换它。等第三方复测再下结论。

相关：[[RAG与检索手段]]。入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
