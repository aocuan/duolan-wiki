---
title: Harness
type: 概念卡
tags:
  - 概念
  - Agent工程
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 研究 · Agentic 工程实践
sources:
  - https://claude.com/blog/the-ai-native-sdlc-playbook
  - https://github.com/microsoft/FreeHand
  - https://www.langchain.com/blog/the-agent-development-lifecycle
  - https://arxiv.org/abs/2612.13801
  - https://github.com/MiniMax-AI/minimax-code
  - https://claude.dev/blog/unhobbling-agent-harnesses/
  - https://www.perplexity.ai/hub/blog/intelligence-architecture
  - https://github.com/google-research/harness2
  - https://techcrunch.com/2026/12/21/earendil-releases-pi-roam-an-open-source-agentic-operating-system/
  - https://github.com/alibaba/open-code-review
  - https://github.com/QwenLM/qwen-code/pull/18314
  - https://github.com/QwenLM/qwen-code/pull/18351
  - https://github.com/QwenLM/qwen-code/blob/main/packages/harness/README.md
publish: true
---

# Harness

Agent 不是「一个更聪明的模型」。模型只是脑子；让它能连续干活的，是套在外面的 **harness（套件）**。

## 定义

可以把 harness 想成给实习生配好的工位，通常包括：

- **规则文件**：例如 [[AGENTS-md|AGENTS.md]] 或 `CLAUDE.md`，说明这个项目用什么技术、测试怎么跑、什么绝对不能做。
- **工具**：读文件、跑命令、查网页、改代码。没有工具，模型只能空谈。
- **沙箱**：允许它跑代码，但跑坏了不要伤到真实环境。
- **Hooks（钩子）**：用确定性的规则拦危险动作，例如禁止提交密钥、禁止直接推到生产，而不是再求模型「请注意安全」。
- **按需加载的说明**：也就是 [[Skills]]。上下文有限，不能把整本方法论一次塞进去。

Agent 出错，多数时候不是模型笨，而是套件没配好：缺工具、规则含糊，或没有围栏。

## 和相近概念的差别

- 和「提示词技巧」不同：harness 是可检查的工程配置，不是把一句话写得更花。
- 和重型流程框架不同：先把上述薄层做好，再考虑要不要上规格驱动的整套仪式。取舍见 [[薄技能与重框架]]。
- 和「把 agent 当产品来运」也不同。LangChain 谈的 ADLC 主语是面向用户的 agent 应用；这里的 harness 主语是「编码 agent 在一个代码仓库里怎么干活」。对照见 [[AI-native-SDLC]]。

## 越薄越好？

2026-12 微软开源的 [[FreeHand]] 给出一份对照：只给前沿模型一个 bash 工具、约 200 词说明、自管上下文和成本计量器，作者自测在 11 组设置里都胜过各家官方 harness；换成弱模型则官方 harness 更好。可以把 harness 里的预设流程看成按模型强弱配的脚手架，而不是越多越好。另一种方向是把「每一轮用哪个模型」交给外部策略，见 [[逐轮模型路由]]。

## 同一个模型，换 harness 账单差近三倍

2026-12-08 MiniMax 发布 [[MiniMax-Code|MiniMax Code]] 技术报告（[arXiv 2612.13801](https://arxiv.org/abs/2612.13801)，代码 [MiniMax-AI/minimax-code](https://github.com/MiniMax-AI/minimax-code)，MIT）：用同一个模型检查点跑 8 个主流编码 harness、230 道题，前六名得分只差 1.31 个百分点（Claude Code 58.18%，MiniMax Code 57.59%，差距不显著），但每题 token 消耗相差近三倍；MiniMax Code 比 Claude Code 少用 57.1% 的原始 token。全部是厂商自己的测试环境，单次运行。

判断：分数接近时，harness 层比拼的是单任务 token 和成本。三种可借鉴的做法：模型路由（便宜模型起草、强模型兜底，见 [[逐轮模型路由]]）、跨模型评审、精简上下文和工具（见上文 FreeHand）。对 skills 流水线来说，review 这一环可能被 harness 内置的跨模型评审吸收，「每步都要人工仪式」的重型流程性价比在下降，见 [[薄技能与重框架]]。

## 旧补丁会变成成本

Anthropic 2026-12-08 的《[Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses/)》列了一批为老模型加、在新模型上只加成本的结构：验证仪式、每一步都评审、强制分派子 agent、写死步骤顺序、IMPORTANT / MUST 这类加重语气。规则文件里同样的问题见 [[规则文件腐烂]]，skill 层面怎么用评测找出没用的段落见 [[Skill评测]]。

## 把 Harness 当计算机体系结构来做：RISC 原语、前缀缓存与异步压缩

2026-12，Perplexity Frontier Research 总结通用 agent harness 的系统工程设计（[The emerging computer architecture of intelligence](https://www.perplexity.ai/hub/blog/intelligence-architecture)），将模型类比为按上下文生成小程序交给 Code Mode 执行的编译器，工具与环境状态对应指令集和存储层次。三条可复用结论（数字为厂商博文自报）：

- **RISC 回归**：工具集保持精简、可组合的基础原语，而不是堆砌庞大而脆弱的高层工具列表。
- **上下文即缓存层次**：保持前缀稳定以拉高 Prefix Cache 命中率（博文自报 Claude / GPT 分别从 90.9% / 89.3% 提到 94.8% / 93.8%），并用异步上下文压缩（async compaction）替代同步压缩，将单次阻塞时间从 39 秒压到 2.2 秒。缓存策略另见 [[Prompt缓存TTL]]。
- **模型无关 harness**：上下文与工作记忆留在 harness 层，任务中途可切换不同厂商模型或做异构 actor-critic 协作。

- **可自动演化的 Harness**：[[Harness2|Harness²]]（Google Research）开始把 harness 本身做成可递归优化的对象，分为任务级（Propose–Probe–Compose 对比轨迹）和跨任务级（持久化改进层）两层演化。

相关入口：[[indexes/Agent工程]]。

## 2026-12-23 补充：极简自扩展内核与确定性前置流水线

- **Coding Harness 独立成赛道**：Earendil 获 2,500 万美元种子轮并发布 [[Pi]] 生态的开源 agentic OS「Pi Roam」alpha，主张「极简内核 + 按需自扩展（tight core, you make it your own）」——不预设重型内置模式或依赖第三方 skill 市场，缺小工具时让模型现场编写并加载，减少黑盒与供应链暴露面。团队因此需要重新区分「必须沉淀为共享规约的标准 Skill」与「让 agent 按需现写的小工具」。
- **确定性前置分工**：[[OpenCodeReview]]（Apache-2.0）在代码审查场景给出了另一条典型设计：先用静态规则做确定性拦截与派发，再把跨文件语义审查交给 LLM Agent，避免用非确定性推理替代静态检查。

## 2026-12-29 补充：Qwen Code 把内核与产品层分开

[QwenLM/qwen-code](https://github.com/QwenLM/qwen-code) 在 2026 年 11 月下旬导入了从上游同步的共享 Harness 内核，并在其上新增一个 CLI 产品包 `@qwen-code/qwen-code-next`。按 [PR #18351](https://github.com/QwenLM/qwen-code/pull/18351) 的说明，内核提供 agent 循环、终端界面、无界面模式和 [[ACP]] 等入口；新产品包不改内核，只设置开源产品自己的默认配置，并与原有 CLI 并存。这是「共享内核 + 薄产品层」的一个例子。
