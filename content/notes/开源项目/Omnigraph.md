---
title: Omnigraph
type: 项目卡
tags:
  - 开源项目
  - 本体
  - 图数据库
  - agent记忆
date: 2026-12-13
updated: 2026-12-13
status: seedling
source_bot: 研究 · 企业本体
sources:
  - https://github.com/ModernRelay/omnigraph
publish: true
repo: https://github.com/ModernRelay/omnigraph
license: MIT
stars: 3488
verdict: 把「模式约束、改动走分支提案、每次写入都过策略」放进数据库层的参照实现；管的是写入是否合法，不管业务动作的语义
---

# Omnigraph

[Omnigraph](https://github.com/ModernRelay/omnigraph) 是用 Rust 写的开源图数据库，数据放在对象存储上（本地磁盘或 S3 兼容存储），格式是开放、带版本的 [Lance](https://github.com/lance-format/lance)。它瞄准的场景是：多个长时间运行的 agent 共用同一个带类型的「世界模型」，持续检索和更新上下文。MIT 许可，星标 3,488，截至 2026-12-13（太平洋时间）。

## 和本体最相关的三点

- **写入时强制类型**：用 `.pg` 模式文件声明节点类型、边类型、键和约束，引擎在每次写入时检查。
- **分支提案**：agent 不直接写主线，而是按 agent 或按任务开分支，提交可审阅的修改，再做三方合并；整张图可以回到任意历史时点。
- **策略管到每一次变更**：服务端用 Cedar 策略检查每一次变更，可按图或全局配置，并记录审计。

另外它把图遍历、向量 ANN、全文检索和倒数排名融合（RRF）放在同一个运行时里查询；附带给编码 agent 用的 skill 和桌面端 Studio（可视化查看一个分支改了什么）。

## 开源范围

数据库引擎在仓库里，MIT 许可。

## 和相邻项目的差别

- 对照 [[操作本体]] 里的 Action：Omnigraph 管「这次写入合不合法、谁有权写」，不管「这是哪一种业务动作」。动作的业务语义、参数校验和副作用仍要在上层定义，见 [[动作回写与副作用]]。
- 分支提案适合模式变更和批量修改；日常单条业务动作，用带名字的动作接口更清楚。
- 和 [[MNEME]]（agent 写回本体前先暂存、查冲突、再晋升）思路相近，只是 Omnigraph 把暂存做成了数据库原生的分支。
- 选型地图见 [[本体与语义层工具对照]]、[[本体主键]]。

品类见 [[indexes/开源项目]]。
