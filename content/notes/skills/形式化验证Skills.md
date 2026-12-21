---
title: 形式化验证 Skills：把 Lean 4 / TLA+ 接入编码 Agent 工作流
type: 主题综述
tags:
  - skills
  - 形式化验证
  - Agent工程
date: 2026-12-21
updated: 2026-12-21
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/githubnext/pdd-kit
  - https://github.com/facebookresearch/code-proof
  - https://github.com/yusuftayman/porism
publish: true
---

# 形式化验证 Skills：把 Lean 4 / TLA+ 接入编码 Agent 工作流

2026 年 12 月，形式化验证（Lean 4 / TLA+）开始以专用 Agent [[Skills]] 的形式直接接入主流编码工作流，试图补齐传统 `spec -> unit tests` 只能测样例、漏边界条件的短板。

## 结论

对大多数常规业务代码，全量形式化证明仍是高成本仪式；但**轻量自动建模找反例**以及**把形式化规则落回 CI 单测**已经具备工程可用性，尤其适合状态机、计费与权限边界、并发协议等高风险模块。

## 两条务实路线

- **证明驱动开发（PDD）**：GitHub Next 推出 [githubnext/pdd-kit](https://github.com/githubnext/pdd-kit)（MIT，443★，截至 2026-12-21），让编码 agent 把自然语言规格转成逻辑规则、生成证明并接进 CI，防止后续改动破坏不变量。
- **分层找 Bug 与边界诚实**：Meta FAIR 开源 [facebookresearch/code-proof](https://github.com/facebookresearch/code-proof)（519★，截至 2026-12-21），按投入拆成三档——`breeze`（几分钟自动建模找 bug 并在真实代码上复现反例）、`flight`（跨函数/协议级）和 `cert`（C 语言 CompCert 级证明），并强制报告写明「证明覆盖范围与未检查项」，避免把局部证明夸大为绝对安全。社区项目 [yusuftayman/porism](https://github.com/yusuftayman/porism)（MIT，33★，截至 2026-12-21）则把 TLA+/Lean 模型规则直接钉回现有测试套件。

## 和现有验证体系的关系

这与 [[2026-12-AI形式化证明]] 和 [[操作后状态校验]] 指向同一原则：不能只信模型口头声称「已通过」，必须由独立 checker 产出机器可检验的结果，并显式标明检查边界与未覆盖部分。

入口见 [[indexes/Skills]]、[[indexes/Agent工程]]。
