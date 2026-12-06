---
title: Anthropic 格密码论文：理论上的拟多项式量子算法，不是对 ML-KEM 的实际攻破
type: 论文笔记
tags:
  - 论文
  - 安全
  - 密码学
date: 2026-11-30
updated: 2026-12-05
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/anthropics/formal-math/tree/main/lattices
  - https://cirg.org/statements/1/
  - https://news.ycombinator.com/item?id=50707834
  - https://incidenture.com/2026/anthropic-lattice-paper-ml-kem-ml-dsa/
  - https://www.anthropic.com/news/joint-statement-cryptography
publish: true
---

# Anthropic 格密码论文：理论上的拟多项式量子算法，不是对 ML-KEM 的实际攻破

2026-11-30，Anthropic 发布了四篇格密码理论论文，附 Lean 4 形式化，放在 [anthropics/formal-math](https://github.com/anthropics/formal-math/tree/main/lattices) 的 `lattices/` 目录（Apache-2.0）。主论文是 *Galactic quasi-polynomial quantum algorithms for integral and module lattices*。据公开报道，这些结果是用 Claude 模型参与发现的。

## 论文在做什么

给出几类格问题的拟多项式时间**量子**算法。和密码最相关的一条：在 2 的幂次分圆环上、秩为多对数级的模格上，近似求解 SVP、SIVP、CVP，并能解随机的搜索版 Module-LWE 实例。NIST 的后量子标准 ML-KEM 和 ML-DSA 正是建立在这类模格结构上。RSA、椭圆曲线和无结构的格不在攻击范围内。

## 主张与边界

- 论文自己把算法称为 galactic：复杂度只在渐近意义上更好，对 ML-KEM 和 ML-DSA 的实际参数集不可行，而且需要大规模量子计算机。
- 密码学事件评审组 CIRG 的初步评估：攻击对当前 NIST 标准所需的计算量远超已知攻击，意义是渐近的，即如果按某种方式放大参数，量子安全性的增长会比原先以为的慢得多。CIRG 同时指出，Anthropic 没有找到对主流格密码的经典攻击改进，对无结构格的量子攻击也没有改进。
- CIRG 的建议：继续向后量子密码迁移，不要因此推迟；在应用能承受的范围内选最高安全等级；鼓励混合方案和便于替换的密码敏捷设计；建议标准机构加快标准化更多不同数学基础的公钥方案。
- 论文发布前，社区里流传过「RSA 被破」等说法，与正式论文不符。以论文和密码学界的复核为准。

## 可借鉴的点

- 这是前沿模型参与产出原创密码学理论结果的标志性案例：安全研究正从「AI 帮忙找漏洞」走向「AI 参与理论突破」，并配有机器可检查的形式化证明。
- 工程上的实际动作不变：继续后量子迁移，优先混合方案和可替换设计。后续要看攻击是否被改进到威胁实际参数，以及标准机构的表态。
- 发布过程本身也值得记：先私下给密码学者评审，再和独立评估一起公开。

## 后续（2026-12-05）

Anthropic 与 OpenAI 发联合声明，称在测试未发布模型时发现了部分现行公钥密码在数学层面的弱点，并明确说明这些弱点与这批格密码论文无关、不影响 NIST 后量子标准。不要把两件事混为一谈，见 [[2026-12-AI密码分析与后量子迁移]]。整个形式化仓库见 [[formal-math]]。

入口：[[indexes/论文]]。
