---
title: MemCtrl：用户能不能控制 agent 的记忆
type: 论文笔记
tags:
  - 论文
  - 记忆
  - 隐私
date: 2026-12-14
updated: 2027-01-01
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2612.16892
publish: true
---

# MemCtrl：用户能不能控制 agent 的记忆

[MemCtrl: Do users have control over their agent's memory?](https://arxiv.org/abs/2612.16892)（Yao Tong、Jie Zhang、Avital Shafran、Florian Tramèr、Reza Shokri，arXiv，2026-12-10 提交，2026-12-30 更新 v2）。

## 论文在做什么

以往的记忆研究默认「容量允许就都记住」。作者从真实的用户与 ChatGPT 对话里发现，用户会明确要求删掉或别管某些信息，称之为记忆控制指令（Memory Control Instructions），并据此做了评测「可控性」的基准 MemCtrl，分三类：

- **Incognito**：刚说的别存；
- **Forget**：删掉已经存的；
- **Withhold**：暂时别用已经存的。

## 主张与边界

测了六个记忆系统和两个线上聊天产品（ChatGPT、Claude）：没有一个能可靠遵守全部三类指令；效用高的系统总是可控性低；ChatGPT 和 Claude 在受控场景里平均仍有 39.4%–64.7% 会说出被限制的信息。作者把违规定位到不同层的失败模式，归纳出两条设计准则（摘要未展开细节）。

## 可借鉴的点

agent 记忆的评测正在从「记得多准」扩展到「能不能按用户要求不记、删掉、暂时不用」。做记忆层时，要把写入过滤、删除和检索时屏蔽当一等功能来测，而不只测召回。和 [[ForgetMeNot]]（商用 agent 存了什么、删不删得掉）一起看；记忆该落在日志还是缓存层，见 [[事件日志即记忆]]，产品选型见 [[Agent记忆与聊天记录工具]]。


2027-01-01 补充：和 [[MEMFORGET]]（选择性遗忘）、[[MemOrch]]（召回后的克制使用）合起来看，个人 agent 记忆的门槛正从「记得更多」转向「按作用域隔离、可审计、能真正擦除」，这决定了长期在线的个人助手能不能承载敏感数据。

入口：[[indexes/论文]]、[[indexes/RAG检索]]。
