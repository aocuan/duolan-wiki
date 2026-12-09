---
title: OntologyBench
type: 论文笔记
tags:
  - 论文
  - 本体
  - 企业数据
date: 2026-12-08
updated: 2026-12-08
status: evergreen
source_bot: 研究 · 企业本体
sources:
  - https://arxiv.org/abs/2612.10226
  - https://github.com/HKUST-KnowComp/OntologyBench
publish: true
---

# OntologyBench

[OntologyBench: Benchmarking How Agents Construct, Utilize, and Refine Ontologies for Enterprise Data](https://arxiv.org/abs/2612.10226)（arXiv，2026-12-07 提交）。仓库在 [HKUST-KnowComp/OntologyBench](https://github.com/HKUST-KnowComp/OntologyBench)，截至 2026-12-08 刚建立，GitHub 未识别出许可证。

## 论文在做什么

企业数据 agent 越来越依赖本体（一层结构化语义：物理表结构、列映射和领域概念）来处理异构数据，但此前没有基准拿「经数据核验的标准答案」评价自动建出来的本体，也没有测它对下游的影响。

OntologyBench 收集了 109 个来自四类公开来源的企业数据单元（Power BI 项目、SQLite 数据库、关系数据库、多领域数据湖），每个配一份人工核验、可执行的三层本体（Apache Ossie 格式）。评测是一个三步闭环：从原始数据建本体（T1）、用本体回答 311 道核对过的分析题（T2）、根据下游执行失败修本体（T3）。

## 四个结论

1. 人工核验的本体让所有求解器比直接用原始数据高 8.2–13.2 分，几乎不增加算力。
2. 自动建的本体客观分最高约 0.59（主观分 0.64），下游没有显著增益；物理层质量或连接精度差时还会负迁移，占到与标准本体差距的三分之一以上。
3. 通用编码 agent 在所有配置里都胜过专用建本体工具，原因是它会写代码解析原始文件、核对数据不变量并自检。
4. 修复阶段即使不限时、反馈无泄漏，结构改进也只对见过的数据单元有效：agent 能补回训练题，但在留出题上没有显著泛化。

## 主张与边界

测的是「读侧」本体，也就是让分析问答更准；不涉及动作、写回和权限。这一格见 [[操作本体]]、[[MNEME]]。

## 可借鉴的点

- 本体的价值主要来自人工核验过的连接和语义；自动生成只能当草稿，必须有人审核，尤其是连接关系和物理层映射。
- 建本体时，让 agent 写代码去核对数据（主键粒度、连接基数、单位），比只让它读 schema 更可靠。
- 和 [[AutoOntologyBench]] 的结论方向一致：agent 自建本体与专家本体之间仍有明显差距。

入口：[[indexes/论文]]、[[indexes/企业知识与本体]]。
