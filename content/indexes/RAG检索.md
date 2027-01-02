---
title: 索引 · RAG 与检索
tags:
  - index
date: 2026-11-17
updated: 2027-01-02
publish: true
---

检索增强、记忆基线、agentic search，以及和企业知识库的交界。

## 概念与综述

- [[决策模型检索]]
- [[事件日志即记忆]]
- [[RAG与检索手段]]
- [[WeMM-Embedding]]：全模态开放权重 embedding（项目卡）
- [[Agentic搜索]]
- [[MUVERA均值中心化]]
- [[记忆夜间和解]]

## 论文

- [[DecisionRAG]]
- [[RAW-RAG]]
- [[Memory-Tax]]
- [[Harness-Engineering]]
- [[Context-as-Infrastructure]]
- [[Search-When-Needed]]
- [[ScholarCatalyst]]
- [[Decision-Models-as-Rerankers]]
- [[HeadMem]]
- [[MExAS]]
- [[Instinct-Reranker]]
- [[Illusion-of-Test-Time-Reasoning]]
- [[LIRK-Bench]]
- [[ParetoPush]]
- [[RDR]]
- [[MemCtrl]]
- [[BlitzRank-PP]]
- [[RELEVER]]
- [[EnterpriseSaga]]
- [[Losing-Track-of-Sources]]
- [[Count-Bytes-Not-Vectors]]
- [[ImpliRead]]
- [[J2List]]
- [[IMPRINT]]
- [[Monotonic-Retrieval-Paradox]]
- [[Racine]]

## 相邻

- [[企业知识库开源选型]]
- [[Agent记忆与聊天记录工具]]
- [[LightRAG]]
- [[PageIndex]]
- [[Knolo]]
- [[EmbeddingNandi]]
- [[EmbeddingGemma-Biomed]]
- [[Shimmer]]
- [[SPECTER3]]
- [[recall-eval]]
- [[tuskanny]]
- [[Clipstral]]
- [[OpenEmbed]]
- [[Nemotron-3.5-Retriever]]
- [[DR-Tulu2]]
- [[文档解析工具对照]]
- [[Agent知识库项目地图]]
- [[Harness]]

按期补充写在 [[notes/趋势/index|趋势]]，例如 [[2026-W46-RAG]]、[[2026-W47-RAG]]、[[2026-W48-RAG]]、[[2026-W49-RAG]]、[[2026-W50-RAG]]。回到 [[indexes/index|索引]]。
- [[SpannerCG]]
- [[2026-W51-RAG]]
- [[Constella]]
- [[FISA]]
- [[Hidden-Positives-MegaCode]]
- [[OVHead]]
- [[JevRerank]]
- [[PocketGraph]]：按需即时建图的轻量 GraphRAG
- [[Supernova]]：百亿级多类型向量精确真值生成与评测工具链（含 FineWeb-10B）
- [[Zector]]：零依赖 Zig 嵌入式向量搜索引擎，FWHT 正交旋转 + 缓存行对齐 PQ4 FastScan
- [[AgentForgetBench]]：Agent 记忆删除粒度基准与 Graphiti/MemMachine/Mem0 审计
- [[What-Did-You-Retrieve]]：共享向量索引页的缓存侧信道泄露 ANN 检索路由
- [[2026-W52-RAG]]
- [[GraphRAG三元组副索引]]：把 LLM 抽出的三元组作为文本搜索引擎的第二索引，不上图数据库也能拿到 GraphRAG 式收益
- [[MAG]]：一个 4B 模型按层深分别做检索、过滤、重排与搜索规划；重排时带上当前子查询
- [[MemAP]]：把 agent 记忆交给可执行程序，用来约束动作、给动作打分，而不是放进上下文供参考
- [[多跳RAG基准审计]]：多跳 RAG 常用的五个问答基准大多已测不出检索改进
- [[Remnant]]：把删除请求后的残留拆成副本、血缘、推断三类，留存记录可推断出被删事实
- [[Auth2State]]：评测记忆是否被允许保留、保留多久，默认写入比显式授权决定更不合规
- [[离线结构化抽取企业分析]]：统计类问题不靠检索文本拼数字，改用离线结构化抽取和精确计算
- [[ProvGauge]]：评测记忆层要按总 token 口径与朴素检索同场比较，并人工核对裁判和标准答案
- [[Retrieval-Layers]]：检索内化进模型的开源样本，4B 规模上首 token 延迟降 3 倍以上（作者自报）
- [[TitleBridge]]：规范标题文档库用 2.6 ms 精确标题提及拿到两跳检索收益，引入图数据库前的轻量解法
- [[MEMFORGET]]：五场景选择性遗忘基准，表明单纯删记录或调检索预算无法防止间接泄露与偏好残留
- [[ADORE]]：检索结果与 LLM 相关性打分驱动 BM25 多轮闭环查询扩展，验证纯词法检索上限
- [[MemGist]]：潜在表示与按需原文回查互补的模型原生混合记忆架构
- [[MemOrch]]：召回之后的记忆利用层，降低过度个性化和安全失败
- [[Piika-V-SPLADE]]：agentic 搜索 + 轻量稀疏倒排索引从文本延伸到页面图像
- [[Agent记忆与聊天记录工具]]：补充 Hermes 生产实测，外置记忆插件不如原生会话日志 + 全文检索
- [[MnemBound]]：多租户记忆跨边界检索时，模型会把真实碎片拼成不存在的事件
