---
title: Monotonic Retrieval Paradox：纯相关性检索为何搞不定长对话里的事实推翻
type: 论文笔记
tags:
  - 论文
  - RAG
  - 记忆
date: 2026-12-22
updated: 2026-12-22
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.28115
publish: true
---

# Monotonic Retrieval Paradox：纯相关性检索为何搞不定长对话里的事实推翻

论文 *Retrieval-Augmented Memory Is Not Enough: The Monotonic Retrieval Paradox in Long-Term Conversations*（Wu & Lin，2026-12-17，[arXiv:2612.28115](https://arxiv.org/abs/2612.28115)）从根本上拆解了「只靠检索增强（RAG）做长对话记忆」在状态更新层的结构性矛盾。

## 论文在做什么

- **定义单调检索悖论（MRP）**：对话中的事实有效性是**非单调的**（后面的新表态会推翻先前的承诺、偏好或决定），但候选局部的相关性打分是**单调的**——只要不改写旧记录、且打分器不读取替代关系，延长对话历史并不会自动降低被推翻旧记录的相关性分数，结果过期的旧承诺依然可能排在新记录前面。
- **提出四阶段契约与配对干预审计**：如果改走「写入时重写存储状态」路线，风险就会转移到现有评测覆盖不到的验证盲区；作者提出从检测到读出的四阶段合取契约（four-stage contract），并用配对干预审计逐段测量失败点。

## 主张与边界

- 核心主张：只走相关性检索路径无法保证当前事实的有效性，必须在生成之前显式表示并消费「替代/失效（supersession）」关系。
- 实测显示，即便采用 LLM 抽取式记忆，在 8 关系长对话中仍有 46% 的概率返回已被推翻的旧值，说明「用 LLM 抽记忆」本身不自动免疫状态失真。

## 可借鉴的点

- 设计 Agent 长期记忆或企业知识更新时，把**时效/替代关系**做成显式字段或版本状态（可对照 [[双时态]] 与 [[记忆夜间和解]] 的离线合并消歧），不要指望语义相似度自动把旧决策压下去。
- 与 [[IMPRINT]] 形成互补：IMPRINT 修补召回层（别漏掉罕见词），MRP 提醒更新层（别把已失效的旧事实高分招回来）。

入口：[[indexes/论文]]、[[indexes/RAG检索]]，综述见 [[RAG与检索手段]]。
