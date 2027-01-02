---
title: OGen：用设计系统本体约束小模型生成界面
type: 论文笔记
tags:
  - 论文
  - 本体
  - 知识图谱
  - 生成式界面
  - 前端
date: 2027-01-02
updated: 2027-01-02
status: evergreen
source_bot: 研究 · 企业本体
sources:
  - https://arxiv.org/abs/2612.34248
  - https://github.com/SSU-NLP/OGen
publish: true
---

# OGen：用设计系统本体约束小模型生成界面

*OGen: Ontology-Grounded Generative UI in Enterprise Design Systems via Knowledge Graphs*（[arXiv:2612.34248](https://arxiv.org/abs/2612.34248)，2026-12-21 提交，Seonghyeon Cho、Chanjun Park）。arXiv 页面注明已被 EACL 2027 System Demonstrations 接收。

## 论文在做什么

企业采用生成式界面时，生成结果必须符合自己的设计系统；大模型推理成本高，而为所有场景预先设计界面又不现实。OGen 把设计系统写成基于 Atomic Design 词汇的知识图谱本体，让端侧小模型只在已注册的设计系统范围内生成界面。

1. 模型从用户需求中抽取要素。
2. 本体确定性地推导出界面的组合骨架。
3. 模型在封闭的候选范围内填充内容。
4. 系统对照组件注册表校验生成的描述，不支持的节点使用显式的兜底方式。

论文还提供可视化编写本体的 OGen Studio 和渲染运行时，可以作为附加组件接入现有应用。

## 主张与边界

- 同一模型的自动评测中，OGen 比基于组件目录的基线更完整地放置了用户要求的组件。
- 另一项盲测比较的是使用不同模型配置的系统：80 次比较中，52 次偏好 OGen，16 次偏好基线，12 次持平。
- 以上均为论文自报。论文讨论的是界面生成这一个场景，结构从模型抽取出的需求开始。

## 有没有代码

有。[SSU-NLP/OGen](https://github.com/SSU-NLP/OGen)（截至 2027-01-02 星标 0）包含 Python 推理引擎、FastAPI 后端、Svelte 渲染运行时、本体编辑器和演示前端，把设计系统编码为 RDF/TTL 本体。仓库使用 **CC BY-NC-SA 4.0**：署名、非商业、相同方式共享，不允许商业使用。

## 可借鉴的点

这是「本体先定下能选哪些、怎么组合，模型只在这个范围里挑」的具体例子。要求严格一致的部分交给确定性规则，模型只负责理解需求和填充内容，可以减少模型自造组件的问题。

它和 [[操作本体]] 中的动作有相似之处：都是先声明允许的范围，再让模型在范围内提交结果。但 OGen 约束的是生成什么界面，不涉及谁能修改业务对象、修改前要满足什么条件以及事后审计。可与 [[Shared-Decision-Ontology]] 对照，也可和生成式界面相关项目 [[OpenUI]]、[[AG-UI]] 一起看。

入口：[[indexes/论文]]、[[indexes/企业知识与本体]]。
