---
title: Content Mappers（TypeScript 原生编译器插件协议）
type: 概念卡
tags:
  - 概念
  - TypeScript
  - 前端工程
date: 2026-12-21
updated: 2026-12-21
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://colinhacks.com/essays/typescript-content-mappers
publish: true
---

# Content Mappers（TypeScript 原生编译器插件协议）

TypeScript 7.1 在基于 Go 的新编译器中引入的原生一方插件机制，用于在类型检查阶段把非 TypeScript 文件映射为虚拟 TypeScript 代码及其源码位置映射（span mappings）。

## 定义

开发者在 `tsconfig.json` 中注册外部插件后，`tsc` 与编辑器语言服务均通过 stdio 上的 JSON-RPC 与插件通信。这样在 `.ts` 中直接导入 `.vue`、`.sql`、`.toml`、CSS Modules、GraphQL 等文件时，无需自定义包装编译器即可原生获得 hover、跳转定义和重命名能力。

边界很明确：Content Mappers **只负责类型检查与语言服务**，不取代打包器；运行期产物仍配合 Vite、webpack、Next.js 等打包插件或 Node `--import` loader。

## 和以往做法的差别

过去十年，Vue（`vue-tsc`）、Svelte（`svelte-check`）、Astro 等框架不得不通过内存 monkey-patch 或维护独立语言服务来绕过 `tsc` 限制。Content Mappers 将非标准文件支持下沉为编译器标准协议，显著降低前端框架与 DSL 工具链（如类型安全 SQL 导入）接入 TypeScript 生态的维护门槛。

入口见 [[indexes/概念]]。
