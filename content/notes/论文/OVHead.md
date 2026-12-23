---
title: "OVHead：基于 OV 电路归因的免训练 LLM 重排"
type: 论文笔记
tags:
  - 论文
  - RAG
  - 重排
date: 2026-12-23
updated: 2026-12-23
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.34997
  - https://github.com/yixuantt/OVHead
publish: true
---

# OVHead：基于 OV 电路归因的免训练 LLM 重排

论文 *Looking Is Not Using: Training-Free LLM Reranking via OV-Circuit Attribution*（[arXiv:2612.34997](https://arxiv.org/abs/2612.34997)）指出：现有免训练 LLM 重排大多读取查询-键（QK）注意力分数，但 QK 只说明「模型看了哪里」，容易偏向与查询词面重复的段落；真正参与生成答案的信息是通过输出-值（OV）电路传递的。

## 论文在做什么

作者提出免训练重排框架 **OVHead**：测试时让冻结的 LLM 先生成简短回答，通过对比输入「包含候选段落」与「不含候选段落」时的隐藏状态差值得到答案方向，再计算选定注意力头在各候选段落上的正向 OV 投影，以此衡量每个段落对最终答案的实际贡献并排序。

在三款开源权重 LLM 上对 BEIR 与 BRIGHT-Pro 的评测表明，OVHead 在单轮重排和多轮 [[Agentic搜索]] 中均稳定优于现有免训练基线，且在稠密检索候选集上超过了强监督重排器。

## 主张与边界

- 相比依赖词面匹配或 QK 注意力热力图的做法，OV 电路归因更贴合推理密集型检索「段落是否真的推动了答案形成」的需求。
- 工程边界在于需要访问开源权重模型的内部隐藏状态与注意力头（闭源 API 无法使用），且测试时需生成简短回答并做对比前向，推理开销高于轻量交叉编码器。

## 有没有代码

有开源仓库 [yixuantt/OVHead](https://github.com/yixuantt/OVHead)（MIT 许可证，星标 0，截至 2026-12-23）。

## 可借鉴的点

把机制可解释性（OV 电路归因）直接做成免微调重排信号，思路干净且对推理型、多轮检索场景友好；适合在自托管开源权重 LLM 体系中作为免训练重排基线观察，后续关注其推理开销能否进一步压缩。

相关主题见 [[RAG与检索手段]]、[[Agentic搜索]]、[[indexes/RAG检索]]、[[indexes/论文]]。
