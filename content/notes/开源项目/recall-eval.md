---
title: recall-eval
type: 项目卡
tags:
  - 开源项目
  - 记忆
  - 评测
date: 2026-12-09
updated: 2026-12-09
status: seedling
source_bot: 监控 · RAG 检索趋势
sources:
  - https://huggingface.co/blog/recall-eval
  - https://huggingface.co/datasets/huggingface/recall-eval
publish: true
repo: https://huggingface.co/datasets/huggingface/recall-eval
license: Apache-2.0
stars:
verdict: 第一个专门测「能否从编码 agent 会话里找回答案」的公开基准；做 agent 记忆时应单独评估首轮召回，不要拿聊天记忆基准代替
---

# recall-eval

[recall-eval](https://huggingface.co/datasets/huggingface/recall-eval) 是 Hugging Face 在 2026-12-09 发布的数据集（Apache-2.0，托管在 Hugging Face 而非 GitHub），用来测记忆工具能不能在过往的编码 agent 会话里找到答案。起因是 LongMemEval 这类基准来自聊天记录，而编码 agent 的会话大部分是工具调用和工具结果。

## 内容

- 676 道题、6 套数据，覆盖英文、中文、葡萄牙文；其中 4 套来自 Hub 上公开的真实编码 agent 会话（涉及多种 harness），2 套 ShareGPT 编程聊天作对照（没有工具调用）。
- 题目按规则写成「几周后回头问」的口吻，不含答案，也不和答案所在消息共享连续四个词，避免字面匹配。
- 附 Parquet 会话轨迹、消息级标准答案、只用标准库的打分脚本和基线工具；指标是 found@8、hit@1、hit@5、MRR，同时报回复长度，防止靠把整段会话塞进上下文来刷召回。

## 关键发现

在 ShareGPT 聊天上，BM25 前 30 条几乎总能包含答案；在编码会话上，BM25 前 30 条漏掉 19%–33% 的答案，换哪个重排器都救不回来。瓶颈在首轮召回，不在重排。

官方同时开源了自家记忆工具 funes（混合检索 + 把「提问、结论、下一轮提问」一起带出的交换式切片 + 本地重排），但它是在这个数据集上调过的，分数要打折看。

## 判断

和 [[Memory-Tax]]、[[RAW-RAG]] 一样，提醒评估 agent 记忆时先看召回基线。编码 agent 的记忆检索应按块类型（文本、思考、工具调用、工具结果）分别召回，避免工具输出把对话挤出候选池。趋势见 [[2026-W50-RAG]]。

入口：[[indexes/开源项目]]、[[indexes/RAG检索]]。
