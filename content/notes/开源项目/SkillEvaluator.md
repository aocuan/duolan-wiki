---
title: SkillEvaluator
type: 项目卡
tags:
  - 开源项目
  - Skills
  - 评测
  - 安全
date: 2027-01-02
updated: 2027-01-02
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/NVIDIA/SkillEvaluator
  - https://github.com/NVIDIA/SkillEvaluator/releases/tag/v1.5.0
  - https://docs.nvidia.com/skills/skillevaluator/
publish: true
repo: https://github.com/NVIDIA/SkillEvaluator
license: Apache-2.0
stars: 5978
verdict: NVIDIA 开源的分层 skill 与插件评测框架，静态验证、语义去重和实际运行对照可接入 CI；适合做 skill 准入检查，目前仍标为 Experimental
---

# SkillEvaluator

[SkillEvaluator](https://github.com/NVIDIA/SkillEvaluator) 是 NVIDIA 开源的 Python 分层评测框架，用来检查 AI agent 的 skill 和插件，并比较安装某个 skill 前后 agent 的任务结果。它是 NVIDIA Verified Skills 流程的一部分。许可证 Apache-2.0，星标 5,978（截至 2027-01-02），当时最新正式版为 v1.5.0。

## 开源范围

仓库公开 CLI 和评测框架，附带 GitHub 和 GitLab 的 CI 模板。三层可以单独运行：

- **Tier 1：静态验证**。检查格式、质量、版本、个人信息、许可证和脚本，并做安全与代码完整性扫描（SkillSpector、Gitleaks、Bandit，可选 Semgrep）。Harness Check 不需要 API key，也不用实际运行 agent，就能检查不同 agent 能否正确加载这个 skill。
- **Tier 2：去重**。用嵌入和对话模型检查 skill 内部或 skill 之间的指导是否重复、重叠。
- **Tier 3：实际运行评测**。在沙箱里运行受支持的 agent（默认 Docker），比较有无该 skill 时的效果。可以自动生成评测用例，但 README 说明自动生成的起步用例覆盖面有限，需要人工审阅。

合并运行时，Tier 1 和 Tier 2 默认会阻断流程，Tier 3 需要显式开启才会阻断。扫描器无法运行时，结果记为 INCOMPLETE 并返回非零退出码。

## 和相邻项目的差别

- 对照 [[Skill评测]]：Skill评测讨论的是如何判断一个 skill 的触发和内容是否还有用；SkillEvaluator 把这类对照实验和静态检查、安全扫描打包成命令行和 CI。
- 对照 [[左移检查]]：Tier 1 适合做成合并前的机械门禁；只通过静态质量检查，并不能证明 skill 安全或对 agent 有帮助。
- skill 作为供应链制品的风险背景见 [[Skill供应链风险]]。

## 判断

适合维护团队 skill 库、或在引入第三方 skill 前做准入检查的团队：先用低成本的静态检查拦住格式和安全问题，再用实际运行评测判断效果。它的出现说明 skill 正在从随手写的提示词变成需要测试和审查的软件制品。README 标注支持级别为 Experimental，由社区尽力维护，没有 SLA；第 2、3 层的模型调用和托管沙箱可能产生费用。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
