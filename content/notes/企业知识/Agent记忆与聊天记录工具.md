---
title: Agent 记忆与聊天记录工具
type: 主题综述
tags:
  - 企业知识
  - 记忆
  - 综述
date: 2026-11-17
updated: 2027-01-01
status: evergreen
source_bot: 研究 · 企业知识库
sources:
  - https://arxiv.org/abs/2610.30755
  - https://github.com/mem0ai/mem0
  - https://github.com/getzep/graphiti
  - https://github.com/nowledge-co/nowledge-mem
  - https://github.com/basicmachines-co/basic-memory
  - https://www.doit.com/blog/why-i-unplugged-every-memory-plugin-on-all-our-hermes-bots
publish: true
---

# Agent 记忆与聊天记录工具

「让 agent 记住」和「在一堆聊天记录里找回那一次对话」常被当成同一件事。其实至少有三层，选型时不要混用。

## 先分三层

1. **原始记录检索**：把对话或材料原样存下来，做检索和重排。[[RAW-RAG]] 和 [[Memory-Tax]] 的结果是，这条基线在不少设置里不弱于更复杂的记忆系统。见 [[RAG与检索手段]]。
2. **记忆层**：把对话改写成事实、偏好或带有效期的图谱，再在下一步喂给模型。[[Mem0]] 更薄，偏偏好和关键事实；[[Graphiti]] 更重，偏会随时间变化的实体和关系。托管版会再包一层权限和审计，和开源内核不是同一个交付物。
3. **跨工具的个人上下文管理**：把多个 AI 工具里的线程收拢，便于查找。[[Nowledge-Mem]] 走这条产品路线，但主仓没有标准开源许可证，不能按完全开源来用。[[Basic-Memory]] 则把普通 Markdown 笔记当成跨会话记忆，许可证是 AGPL-3.0。

## 这一层的新项目

- 记忆层又多了几个热门选择：[[Hindsight]] 主打从使用中学习，[[OpenViking]] 把知识、记忆和 Skills 放进同一个可浏览的虚拟文件系统，[[Cognee]] 自动抽取并合并事实，[[Letta]] 是有状态 agent 平台。总图见 [[Agent知识库项目地图]]。
- 编码 agent 的会话归档与经验复用（[[AgentsView]]、[[Beacon]]、[[deja-vu]]、[[claude-mem]]）单独整理在 [[Agent会话归档工具对照]]。

## 怎么选

- 任何记忆产品上线前，先跑原始记录检索这条基线。
- 文档、手册、Wiki 用知识库或解析层，例如 [[RAGFlow]]、[[WeKnora]]、[[Onyx]]，不要塞进记忆图谱。
- 只想记住个人或项目习惯，先看笔记式方案和 [[LLM知识库]]，不必一上来上图数据库。
- 「必须完全开源才能用」时，先核对许可证：没有标准许可证的产品，只适合按专有工具评估。

入口：[[indexes/企业知识与本体]]。

## 2026-12-25 补充：记忆遗忘的粒度风险与隐私代价

- **删除粒度优先于策略**：[[AgentForgetBench]] 实测 [[Graphiti]]、MemMachine 与 [[Mem0]] 发现，单条事实 / 消息 / 分组的删除粒度选择会直接翻转方法排名；编辑多事实条目时需显式约束「只改变化事实」以防连续更新崩溃。
- **清空记忆的隐私反作用**：[[Privacy-Cost-of-Forgetting]] 证明在跨会话可按账号关联的外部服务上，彻底抹除记忆会重置选择一致性状态、反而暴露更多用户可接受选项；隐私清理应删个人数据但保留与用户无关的秘密随机种子。

## 2027-01-01 补充：生产实测里外置记忆插件反而拖后腿

DoiT 的 Zaar Hai 在[一篇实测文章](https://www.doit.com/blog/why-i-unplugged-every-memory-plugin-on-all-our-hermes-bots)（2026-12-30）里，记录了在 19 台 [[Hermes-Agent]] 机器上先后使用 Honcho、[[Hindsight]]、[[Mem0]] 三套外置记忆引擎数月后，全部拔掉、退回 Hermes 自带的 2 KB `MEMORY.md` 加本地 SQLite 会话检索的过程（以下均为作者自报）：

- **日常对话税**：Mem0 仅写入多轮 Slack 线程就约 110 美元 / 千会话，接近原生 Hermes 的 3 倍；在 76% 根本不需要记忆的普通回合里也触发向量检索，回复慢 14 秒（43%）。真正需要记忆时，agent 仍会回到全文检索去核对原线程。
- **冗余**：Hindsight 存的 21,049 条记忆里，99% 本来就在本地 SQLite 会话库中（94% 在前 10 条命中里）。
- **拔掉之后**：在 822 个真实 Slack 线程（1,834 轮人类对话）上做盲测前后对比，SQLite 检索零失败，过时召回从 4 次降到 0，prompt 缓存命中率升 4 个百分点到 89%。
- **概率记忆管不住硬约束**：一条「不要动开发机」的禁令，在之后 77 个无关回合里只被语义召回 2 次（2.6%）；后台整理还把它改写成了陈述句，并行任务照样重建了开发机。作者随后改用确定性的生命周期 hook 强制执行这类禁令。

判断：先把原生会话日志加全文检索当基线（见 [[事件日志即记忆]]），外置记忆层要证明自己在总成本和延迟上划算；硬性约束不要交给概率记忆，要落成确定性检查，思路同 [[左移检查]]。
