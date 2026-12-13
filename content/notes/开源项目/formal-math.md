---
title: formal-math
type: 项目卡
tags:
  - 开源项目
  - 形式化验证
  - AI科研
date: 2026-12-05
updated: 2026-12-12
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/anthropics/formal-math
  - https://palomar-registry.org/
publish: true
repo: https://github.com/anthropics/formal-math
license: Apache-2.0
stars: 2043
verdict: 「AI 参与产出研究结论 + Lean 4 机器校验」的公开样本；机器校验不等于数学界认可，几条重大结论在独立审查前不要当作已确认
---

# formal-math

[formal-math](https://github.com/anthropics/formal-math) 是 Anthropic 公开的一组 Lean 4 形式化项目。许可证 Apache-2.0，星标 2043，截至 2026-12-05（太平洋时间）；2026 年 12 月初进入 GitHub 周榜。

## 怎么组织

- 每个子目录是独立的 Lake 工程，固定自己的 Lean 和 Mathlib 版本。
- 按 [Palomar](https://palomar-registry.org/) 形式化注册库的投稿模板组织：`Challenge` 模块只写主定理陈述（只依赖 Mathlib），`Solution` 模块给出证明，另带 comparator 配置。
- CI 只校验改动过的子项目；通过条件是在固定工具链上 `lake build` 成功、陈述文件之外没有 `sorry`，并通过 Palomar 的验收检查（comparator 加独立内核复核）。

## 里面有什么

- 对已发表论文的形式化：黎曼 zeta 函数超过三分之二的零点是单零点且在临界线上（Alpöge–Furman）；3SUM 与 APSP 的新上界（Alman–Vassilevska Williams）。
- 署名 Claude 的论文及其形式化，仓库陈述的结论包括：反驳指数时间假设（ETH）、VP ≠ VNP、可分复 Hilbert 空间上不变子空间问题的否定答案。
- `lattices/`：四篇格密码理论论文的主定理，见 [[Galactic-Lattice]]。这个目录暂未提交 Palomar，CI 只在手动运行时校验。

## 判断

- 价值在于「结论附带可机器检查的证明」这一发布方式：审稿人可以把注意力集中在陈述是否忠实于原问题，而不是逐行查证明。
- 局限也在这里：机器校验只保证 Lean 里写下的陈述被证明，陈述和定义是否真的对应原问题、有没有漏洞，仍需数学界审查。ETH、VP ≠ VNP 这类结论若成立影响极大，在独立审查和 Palomar 收录之前不要当作已确认。

同期 OpenAI 也公开了带 Lean 证明的数学手稿，第三方用两套内核复验通过，见 [[2026-12-AI形式化证明]]。

入口：[[indexes/开源项目]]。
