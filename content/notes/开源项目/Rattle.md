---
title: Rattle
type: 项目卡
tags:
  - 开源项目
  - 形式化验证
  - 编程语言
date: 2026-12-19
updated: 2026-12-19
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/anthropics/rattle
  - https://modulovalue.com/blog/bugs-in-a-verified-parser/
  - https://news.ycombinator.com/item?id=50953345
publish: true
repo: https://github.com/anthropics/rattle
license: Apache-2.0
stars: 10919
verdict: Anthropic 开源的类 Rust 依赖类型语言与 AnTT 证明助手（研究预览），值得跟踪 AI 辅助形式化验证方向，但不适合工程采用
---

# Rattle

[Rattle](https://github.com/anthropics/rattle) 是 Anthropic 发布的开源研究预览项目（Apache-2.0 许可，星标 10,919，截至 2026-12-19）：一门类 Rust 语法的依赖类型（dependently-typed）编程语言，配套证明助手 AnTT 用于编写契约（contracts）与形式化证明。

## 开源范围与设计目标

- **研究预览边界**：仓库明确标注「Research preview. Not maintained and not accepting contributions」，且未经安全审计，不可用于生产部署或验证不可信代码。
- **三项核心目标**：
  1. **端到端正确性**：从源码验证一直覆盖到目标处理器上的可执行字节码，默认内存安全并可扩展至大型系统的功能正确性证明。
  2. **快编译**：目标 debug 构建比 Rust 快 10 倍，增量编辑到生成二进制耗时低于 100ms。
  3. **高性能后端**：内置自举且经形式化验证的 O3 后端，目标性能与 LLVM O3 竞争。
- **AI 时代定位**：官方明确将设计目标与模型能力演进绑定，预期随着模型更强，由 AI 协助完成大型复杂系统的机械化证明。

## 社区实测与警示

发布不到 24 小时，开发者 Modestas Valauskas 在 Rattle 的「已验证解析器」中找出 3 处语法边界缺陷（例如在 `match` 分支中将 `#[allow(unreachable_patterns)]` 放在字符字面量前会被错误拒绝，或名为 `spec` 的 supertrait 会破坏 trait 声明）。根因并非证明器失效，而是解析器被证明与可执行语法规约严格一致，但规约本身偏离了作者预期。这提供了一个直观的工程教训：**形式化验证只保证实现符合规约，不保证规约本身覆盖所有语言边界与人体工学**。

入口：[[indexes/开源项目]]、[[indexes/Agent工程]]。
