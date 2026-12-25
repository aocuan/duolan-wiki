---
title: nanolize
type: 项目卡
tags:
  - 开源项目
  - 编码agent
  - 代码精简
  - Skills
date: 2026-12-13
updated: 2026-12-25
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/NVlabs/nanolize
  - https://arxiv.org/abs/2612.10354
  - https://nvlabs.github.io/nanolize/
publish: true
repo: https://github.com/NVlabs/nanolize
license: Apache-2.0
stars: 2594
verdict: 让编码 agent 删代码而不是加代码的少见样本，1.2 版进一步把多轮 Agent 成本拆为「轮数 × 上下文体积」并用硬约束控制文件数、检查轮次与按需加载，适合自建工程 Skill 借鉴
---

# nanolize

[nanolize](https://github.com/NVlabs/nanolize) 是 NVIDIA 研究院（NVlabs）开源的精简代码与工程 Skill 套件：用你已经在用的编码 agent（Claude Code、Codex、Gemini 等），把一个现有仓库重写成「nano」版本，代码变少，同时保留全部或选定的行为。附技术报告 [Nanolize Code with Agents](https://arxiv.org/abs/2612.10354)（arXiv，2026-12-07 提交）。Apache-2.0，星标 2,594，截至 2026-12-25，2026-12-04 建仓。

## 怎么做

- 把「重写」和「验证」分开：先在原仓库上加强测试和基线输出，冻结成行为检查，然后 agent 根据原仓库的行为规格从头重写，重写结果必须通过这些冻结的检查。
- 运行时先在本地页面里勾选要保留的能力；所有工作放在单独目录和分支里，不改原来的检出，不合并、不上传，除非用户要求。
- 论文报告：9 个 Python 仓库（含 Detectron2）平均减少 45.3% 的代码 token，715 项冻结检查全部通过；另 14 个仓库覆盖 C、C++、Rust、Go 等 7 种语言，平均减少 58.8%，603 项检查全过。在 Detectron2 的下游理解任务上，agent 读精简版比读原版少用 36.5% 的 token。重写结果公开在 [github.com/nanolize](https://github.com/nanolize)。

## 2026-12-25 更新（v1.2 Skill 套件）：硬控「轮数 × 上下文体积」

2026-12-24 更新至 1.2 后，套件包含通用的 `nano-coding` skill、`nano-code2video`（含单 agent skill 与多 agent harness）以及存量仓库精简工具 `nanolize`。其对多轮 coding agent 成本结构的拆解值得借鉴：上下文开销的大头往往不是最终代码输出长度，而是 **「轮数 × 上下文体积」**。因此它在 skill 层面直接下硬约束：

- 限制单次任务的产物文件数量；
- 禁止模型顺手生成非必要的 README、CLI 封装或临时调试脚本；
- 将分散的多步检查合并成单次对照，压缩来回轮次；
- 按技术栈按需加载 `references/` 文档，而非启动时全量塞进上下文。

使用时需保留完整目录结构（含 `references/` 与 `assets/`），只单独拷贝 `SKILL.md` 会丢失分栈按需加载与精简效果（另见 [[Skill打包注意事项]]）。

## 开源范围

工具本体、Skill 套件（含 `references/` 与 `assets/`）、插件和 MCP 服务端均在仓库内以 Apache-2.0 开源。

## 判断

主流编码 agent 工作流大多只往仓库里加代码，nanolize 反过来让 agent 删代码，并用冻结的行为检查兜底；1.2 版又把这套克制思路落到了多轮 skill 约束上。这和「规则和 [[Harness]] 越薄越好」的讨论方向一致。它的存量重写可靠性取决于行为检查覆盖了多少：检查没覆盖到的行为，删掉了也不会报错。适合做学习用的精简副本、给 agent 读的轻量版本、大仓库瘦身前探路，以及自建工程流水线 skill 参考；直接替换主干要慎重。

相关：[[规则文件腐烂]]、[[薄技能与重框架]]、[[Skills]]。品类见 [[indexes/开源项目]]、[[indexes/Skills]]。
