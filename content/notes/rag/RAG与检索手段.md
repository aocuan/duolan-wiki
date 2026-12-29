---
title: RAG 与检索手段趋势
type: 主题综述
tags:
  - RAG
  - 检索
  - 综述
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 监控 · RAG 检索趋势
sources:
  - https://arxiv.org/abs/2610.35868
  - https://arxiv.org/abs/2610.30755
  - https://arxiv.org/abs/2610.34073
  - https://arxiv.org/abs/2609.00006
  - https://huggingface.co/blog/multi-vector-encoder
  - https://arxiv.org/abs/2611.36485
  - https://arxiv.org/abs/2611.37839
  - https://arxiv.org/abs/2611.35302
  - https://arxiv.org/abs/2611.41869
  - https://arxiv.org/abs/2611.41395
  - https://mistral.ai/news/mistral-multimodal-embed/
  - https://huggingface.co/minishlab/shimmer
  - https://github.com/weaviate/weaviate/releases/tag/v1.40.0
  - https://arxiv.org/abs/2612.13986
  - https://x.com/i/status/2131470432423280710
  - https://arxiv.org/abs/2612.14034
  - https://github.com/tusKANNy/tuskanny
  - https://github.com/Tencent/WeMM-Embedding
  - https://arxiv.org/abs/2612.18472
  - https://arxiv.org/abs/2612.16892
  - https://arxiv.org/abs/2612.19826
  - https://jina.ai/news/jina-embeddings-v5-1-omni-stronger-image-audio-and-video-embeddings-at-the-same-size/
  - https://arxiv.org/abs/2612.31221
  - https://arxiv.org/abs/2612.40372
publish: true
---

# RAG 与检索手段趋势

观察窗口大约是 2026 年 8 月到 11 月上旬，主要来自公开论文、博客和 X 上的高互动讨论。这不是全量统计，而是对当时讨论中心的归纳。

## 结论

RAG 没有消失，但「切块 → 向量 → top-k」已经不是讨论中心。更值得盯的是五件事：决策模型进入检索链路；朴素检索作为 agent 记忆的强基线重新被强调；检索变成 agent 自己调用的工具；代码场景以 grep 打底、再用结构补位；多向量和重排序走向主流。

「RAG 已死」和「长上下文可以完全取代检索」这两句，热度都在下降。更常见的分法是：长上下文当工作记忆，检索当控制面。通用 GraphRAG 叙事也在变冷，代码图谱这类有结构的用法除外。

## 趋势一：决策模型进入检索链路

[[决策模型检索|决策模型]]（decision model）这里取窄义：基于 transformer，但不生成长文本，只回答选择、打分、是或否，并给出校准过的概率，延迟往往在百毫秒级。2026 年 9 月 TypeSafe AI 发布 Jev 之后，这个品类开始被单独讨论。

它在检索里的用法包括：路由、重排、过滤，甚至沿着目录从主题走到段落。较激进的做法是 [[DecisionRAG]]（[论文](https://arxiv.org/abs/2610.35868)，Retriever-Free Retrieval）：不做传统的第一阶段检索器，让决策模型在文档结构里导航。论文报告在 Natural Questions 上 Hit@1 高于「稠密检索 + 8B 重排」的设定，单次大约 0.7 到 1.8 秒。这些数字来自论文，第三方复现仍少；Jev 本身是托管接口。更稳妥的试验顺序是先把它放在「重排和过滤」这一步，而不是整条链路替换。

## 趋势二：朴素检索作为记忆基线

过去一年出现过不少把对话改写成事实条目的 agent 记忆层。2026 年 10 月的 [[RAW-RAG]]（[论文](https://arxiv.org/abs/2610.30755)）和 [[Memory-Tax]]（[论文](https://arxiv.org/abs/2610.34073)） 给出一个反向结果：直接对原始记录做检索再重排，多数设置里不弱于更复杂的记忆系统，建造索引也更便宜。一个常见解释是，改写会丢掉或扭曲事实之间的关联。

实用含义很直接：给 agent 加记忆层之前，先跑「原始材料 + 检索 + 重排」这条基线。agent 记忆本质上仍是检索问题。这也和 [[企业知识库开源选型]]、[[Agent记忆与聊天记录工具]] 里「先分清问答层和记忆层」是同一件事。

## 趋势三：检索变成 agent 的工具

固定 top-k 流水线在讨论里确实在退场，换成 agent 自己决定搜什么、搜几次、要不要换关键词。竞争转到三处：给 agent 用的搜索接口和排行（例如 Artificial Analysis 的 Search Index）、用强化学习训练的搜索 agent，以及不用向量、靠目录树加推理走动的「无向量」检索（PageIndex 一类）。后者更适合结构清楚的长文档，例如年报、合同、手册，也是 DecisionRAG 的前身思路。

一个工程上的提醒：模型推理越来越便宜时，搜索费用可能反而成为 agent 任务里显眼的一项。

## 趋势四：代码检索是 grep 打底、结构补位

[[Harness-Engineering]]（[论文](https://arxiv.org/abs/2609.00006)）对多个编码 agent 的源码做了剖析，观察到代码搜索普遍以 ripgrep、glob、tree-sitter 和 Markdown 上下文文件为主，而不是先上向量库。社区补的方向主要是：把代码库做成可查询的结构图，或在 grep 之外加一层语义判断。

结论可以记成：grep 是地板，不是天花板。代码已经自带路径、符号和引用关系，「结构 + grep」通常比「纯向量」更受欢迎；语义检索更适合「知道行为、不知道在哪」的情况。这和 [[Harness]]、[[AGENTS-md|AGENTS.md]] 的工程实践是一致的。

## 趋势五：多向量与重排序

单向量装不下一段文本的全部细节，这个限制被反复提起。ColBERT 式的后期交互（每个词一个向量，查询时再交互）因此回到主流视野。[Sentence Transformers 关于多向量模型的说明](https://huggingface.co/blog/multi-vector-encoder) 把它降到了更容易用的位置，后续工作则在压缩存储和计算。另一侧，重排序器和视觉文档检索（直接对页面图像检索、减少对 OCR 的依赖）也在更新。

生产里常见的组合仍是：稠密加词法混合召回，再用多向量或重排序做精排。

## 补充：评测要拆环节，judge 分数别直接当训练信号

2026 年 11 月底的三篇论文，都指向「拆开看检索、重排、压缩各环节，并审计 judge」：

- [Scrutinizing the Scrutinizer](https://arxiv.org/abs/2611.36485)：用无参考 judge 打分标准的廉价代理去训练 RAG 生成器，模型会学会大段照抄上下文来刷分。在 PubMedQA 上按独立标准答案核对，这样训出来的策略准确率平均 0.21，基线 0.51，而无参考 judge 会把照抄的输出评为高度忠实。常见的格式惩罚反而可能加重照抄。作者的建议是：judge 分数指导训练之前先审计。
- [A Single Pass Captures the Gain of Document Assessment](https://arxiv.org/abs/2611.37839)：检索器和生成器固定时，对候选文档做一次相关性判断，就拿到了文档评估的大部分收益；重复判断、额外角色、答案投票只是多花调用，没有稳定加分。收益主要来自「哪些文档进上下文」，预算越紧越明显。
- [UniCoRn](https://arxiv.org/abs/2611.35302)：把重排和上下文压缩放在一起评的三层基准，分为受控单元测试、17 个数据集 5 种语言的集成测试，以及搜索 agent 里的系统测试。

便宜的重排选择见 [[Decision-Models-as-Rerankers]]。

## 补充：2026-12 初的三条新证据

- **穷举式检索是 agentic search 的盲区。** [[MExAS]] 测「把相关文档找全」，最好的搜索 agent 只有约 64% F1，还常常不承认结果不全。评测 agentic search 要单独看召回完整性。
- **检索可以放进模型自己的注意力里。** [[HeadMem]] 只存模型自带检索头的压缩 key，内存约为完整 KV cache 的 1/290，还能和 BM25、稠密检索融合。它是长上下文和外挂 RAG 之间的中间路线，但只适用于能拿到注意力的自部署模型。
- **多模态 embedding 有了小尺寸的开放权重选项。** [[Clipstral]]（1.24B，Apache-2.0）把图片、短视频和多语言文本放进同一个向量空间，适合媒体库检索；成绩是厂商自报。

## 补充：2026-W49 的几条

- **重排器带上决策能力。** [[Instinct-Reranker]] 让小型重排器输出稳定、可设阈值的相关概率，既排序也决定「留不留」。
- **推理式检索的收益可能被高估。** [[Illusion-of-Test-Time-Reasoning]]：多模态检索里 embedding 中心化就能抹掉大部分收益，简短文本描述比推理轨迹更好更便宜。评估时先放便宜基线。
- **事件日志当记忆。** [[事件日志即记忆]]：保留不可变日志、查询时用全文检索和 SQL，作者自跑的对比里胜过抽取式记忆系统（待独立复测）。
- **开放的检索模型。** [[Nemotron-3.5-Retriever]]、[[OpenEmbed]]；小模型 deep research 见 [[DR-Tulu2]]。整周判断见 [[2026-W49-RAG]]。

## 补充：静态稀疏模型开始挑战 BM25

[[Shimmer]]（MIT，约 76k 参数、851KB）是基于静态 embedding 的稀疏检索模型，查询时不跑模型、不依赖语料统计，作者自报在 BEIR、RTEB、MTEB 英文检索和 MIRACL-en 上小幅超过 BM25。混合检索里那一路「便宜的词法召回」多了一个可替换的候选；数字待第三方复现，单个数据集上仍有输给 BM25 的情况。

## 补充：多向量检索进入主流向量库和嵌入式库

- Weaviate 1.40（[发布说明](https://github.com/weaviate/weaviate/releases/tag/v1.40.0)，2026-10-07）里，磁盘向量索引 HFresh 加入了 MUVERA 支持（把多向量压成定长向量做召回，再精排），并加入 4-bit 旋转量化（RQ4）和 Search REST API。说明后期交互的多向量检索正在从「效果好但太贵」变成主流向量库的标准能力，关键手段是 MUVERA 这类定长编码加磁盘索引。
- [[tuskanny]]（MIT，2026-12 刚发布）把稠密、学习型稀疏、多向量三种 Rust 检索库包成一个 Python 包，支持「一种表示召回、另一种表示重打分」的两阶段组合，适合做实验或自己拼管线。
- **落地开始暴露工程坑（2026-W50）**：[[LIRK-Bench]] 发现不同库的 MaxSim 实现在归一化、截断、padding 上并不一致，还查出输出无效分数的缺陷；在候选分数挤得很近的小模型上，int4 量化最多损失约 21% 的 nDCG@10。[[MUVERA均值中心化]] 说明新一代 ColBERT 类模型高度各向异性，会让 MUVERA 的 SimHash 分桶塌缩、粗召回接近随机，减去语料均值能救回来，但对 colbertv2.0 反而有害。结论：换模型或换 kernel 时先做正确性和召回对照，再比速度。

## 补充：搜索 agent 学「何时停」

[[ParetoPush]] 发现，沿同一条搜索路径，模型对正确答案的置信度常在中途见顶再下降；只惩罚最可靠停点之后的调用，就能让 agent 用更少调用拿到更高准确率。和 [[Search-When-Needed]]、[[MExAS]] 一起看：检索轮数不是越多越好，「何时检索、何时停」正在变成可训练的目标。

## 补充：开放权重多模态 embedding 加入音频和音视频

[[WeMM-Embedding]] 的 Omni 系列（2026-12-08，0.9B 到 35B-A3B）把文本、图像、文档截图、音频和带原声的视频编码进同一个向量空间，延续 2026 年底开放权重多模态 embedding 扎堆发布的势头（另见 [[Clipstral]]、[[OpenEmbed]]）。分数是自报，文本分项不突出，纯文本检索仍应先看专门模型。

## 补充：多跳检索下沉到检索器，记忆评测加上「可控性」

- [[RDR]]（UKP Lab，代码和 RDR-8B 已开源）让一个带指令的稠密编码器根据「目标 + 已看到的证据」直接产出下一步查询向量，反复查索引长成检索树，同一个编码器统一单跳细化和多跳追链，作者自报在四个多跳基准上都超过现有编码器和多跳检索器。「下一步搜什么」不一定要交给大模型改写，可以下沉到检索器本身。
- [[MemCtrl]] 用真实对话里的「别存、删掉、暂时别用」三类指令测记忆系统：六个记忆系统和 ChatGPT、Claude 都做不到可靠遵守，效用越高可控性越低。记忆检索的评测不能只看召回，还要看能不能按用户要求不召回。

## 补充：关系证据检索上 late interaction 明显领先

[[RELEVER]]（EACL 2027）专测「找明确陈述了某个实体关系的段落」：18 个检索器里最好的是 2021 年的 ColBERTv2，第二名也是 late interaction 模型；RTEB 排第一的 dense 模型只排第 11，通用榜单预测不了这类任务。需要「证据确实断言了某件事」的场景，优先试多向量，并用自家任务的小样本验证，不要只看榜单选模型。

## 补充：2026-12-17 三条节点（决策模型双线突破、端侧垂直多模态、12 亿 token 企业基准）

- **决策模型双线突破**：Salesforce Agentforce 的 Koa Decisions (Preview) 在 AA Decision Index v2.1 以 81 分登顶；同日上海 AI Lab（InternLM）以 Apache-2.0 开源 0.8B–27B 全尺寸 Sage-Decision-1.5。详见 [[决策模型检索]]。
- **端侧离线垂直多模态 embedding**：Google DeepMind 发布 [[EmbeddingGemma-Biomed]]，将医学影像、临床文本与单细胞基因表达压进 768 维统一空间，LiteRT-LM 版小于 200 MB，适合医院内网离线 RAG。
- **企业演化知识消歧基准**：[[EnterpriseSaga]] 构造 12.13 亿 token、跨 12 系统、18 个月的仿真企业库，发现多跳推理与全局信息综合存在系统排名反转，且背景噪音扩大会持续拉低全库检索表现。

## 值得读的公开材料

- [[DecisionRAG]]（[arXiv](https://arxiv.org/abs/2610.35868)）
- [[RAW-RAG]]（[arXiv](https://arxiv.org/abs/2610.30755)）
- [[Memory-Tax]]（[arXiv](https://arxiv.org/abs/2610.34073)）
- [[Harness-Engineering]]（[arXiv](https://arxiv.org/abs/2609.00006)）
- [FLINT](https://arxiv.org/abs/2610.27273)
- [Multi-Vector Embedding Models with Sentence Transformers](https://huggingface.co/blog/multi-vector-encoder)
- [How Jev can help improve the efficiency of RAG pipelines](https://www.thoughtworks.com/en-us/insights/blog/generative-ai/how-jev-can-help-improve-the-efficiency-of-rag-pipelines)（Thoughtworks）
- [jev-reranker](https://huggingface.co/blog/hotchpotch/introducing-jev-reranker)

概念拆解见 [[Agentic搜索]]；相关论文笔记见 [[Context-as-Infrastructure]]、[[Search-When-Needed]]。按周补充见 [[2026-W46-RAG]]、[[2026-W47-RAG]]。

后续的按期补充，适合写进 `notes/趋势/`，不要覆盖这篇的主判断，除非大方向已经变了。相关入口：[[indexes/RAG检索]]。

## 2026-12 进展：统一多模态嵌入、按需 GraphRAG 与百亿级评测基线

- **同尺寸多模态嵌入升级（jina-embeddings-v5.1-omni）**：Jina AI 发布 `jina-embeddings-v5.1-omni-nano`（0.95B）与 `small`（1.56B）（[博客](https://jina.ai/news/jina-embeddings-v5-1-omni-stronger-image-audio-and-video-embeddings-at-the-same-size/)、[arXiv:2612.31221](https://arxiv.org/abs/2612.31221)），将文本、图像、视觉文档、视频与音频映射到同一向量空间，合并任务适配器后保持与 v5-omni 完全一致的架构与参数规模，支持 Matryoshka 截断与低比特量化。通过在视觉/音频编码器引入 LoRA 并采用文档选择性自蒸馏防遗忘，在 MTEB Multilingual v2、MIEB、MAEB、MVEB 与 MMEB-V3 五项基准均分较 v5-omni 提升 +5.3（nano）与 +3.3（small），视频检索增幅最大，同时保住多语言文本与视觉文档检索水平。
- **按需即时建图**：[[PocketGraph]]（arXiv:2612.31845）提出免离线全量建图的 Just-in-Time GraphRAG，按查询热点增量建图并复用子图，关系存储量减少至少 71%。
- **百亿级混合检索评测基线**：Qdrant Labs 开源 [[Supernova]] 与 FineWeb-10B 基准，补齐百亿级稠密/稀疏/多向量与带过滤检索的精确真值计算工具链。

## 2026-12-25 补充：嵌入式 Zig 向量引擎、记忆遗忘粒度与测试时 RLM 检索

- **零依赖嵌入式本地检索引擎**：[[Zector]]（Zig，Apache-2.0）通过 2 轮 FWHT 正交旋转 + 缓存行对齐 4-bit PQ4 FastScan + 两阶段重排，面向本地 RAG 与工作区记忆提供进程内高吞吐检索备选。
- **记忆更新与遗忘粒度**：[[AgentForgetBench]] 审计 [[Graphiti]]、MemMachine、[[Mem0]] 后指出，删除粒度对有效记忆误伤与目标清除的影响大于删除策略本身，且提前摘要压缩存在不可逆检索损失。
- **测试时生成检索算法**：Hatchery 探索用递归语言模型（RLM）在有状态 REPL 中现场编写检索脚本查询原始日志，详情并入 [[事件日志即记忆]]。

## 2026-12-29 补充：统计类问题先离线结构化，再精确计算

[[离线结构化抽取企业分析]]（arXiv:2612.40372）面对对话记录加业务元数据的企业数据，离线用 LLM 按 schema 抽取结构化字段，查询时由数据引擎计算统计量，LLM 只负责叙述。作者还说明，论文没有评估离线抽取本身的准确性。聚合类问题适合走这样的单独路径，同时要另外检查抽取质量。
