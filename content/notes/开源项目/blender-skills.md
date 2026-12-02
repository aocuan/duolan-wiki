---
title: blender-skills
type: 项目卡
tags:
  - 开源项目
  - Skills
  - 3D
date: 2026-12-01
updated: 2026-12-01
status: seedling
source_bot: 研究 · 工程 Skills
sources:
  - https://github.com/EL4CTEO/blender-skills
  - https://x.com/OpenAIDevs/status/2127908766104621540
publish: true
repo: https://github.com/EL4CTEO/blender-skills
license: MIT
stars: 4102
verdict: 「领域工作流打包成一组 skill」的典型样本，带真实 Blender 回归测试；社区个人项目，不是 Blender 官方，装之前钉版本、读脚本
---

# blender-skills

[EL4CTEO/blender-skills](https://github.com/EL4CTEO/blender-skills) 是社区个人作者做的 Blender 技能包，不是 Blender 官方出品。28 个 skill 通过 bpy 脚本驱动 Blender，覆盖建模、UV、PBR 材质与烘焙、绑骨、动画、环境、导出、渲染和最后的资产质检。可装进 Claude Code、Codex、OpenCode、Gemini CLI、Copilot、Cursor。

许可证 MIT，星标 4,102，截至 2026-12-01（太平洋时间）；当天发布 v1.3.5，补上了 Codex 的 marketplace 安装。需要 Blender 5.2 LTS 或更新（作者在 5.3 上验证）。接了 Blender MCP 时 agent 在已打开的 Blender 里干活，不接就在后台拉起 Blender。

## 开源范围

skill 和脚本全部在仓库里，在本机 Blender 里执行，不依赖云端服务。开发目录带 79 个无界面的 Blender 回归测试和 skill 规格、token 预算检查；仓库还放了同模型、同提示词、装与不装 skill 的效果对比页。

## 为什么值得关注

skill 不再只规范「怎么写代码」，开始封装专业软件的整条生产线。同一天 OpenAI 也在推 Codex 的 SVG & 3D Design 插件，3D 和设计正在成为 skill 的一个垂直方向。

## 用之前

第三方 skill 包等于引入一段会执行的脚本。2026-11 下旬还出现过大规模伪装成 skill 的恶意仓库（见 [[Skill供应链风险]]）。安装前钉死 tag 或 commit，先读一遍脚本。

## 和相邻项目的差别

- 对照 [[dsh-openfoam-workbench]]：同样是把专业软件工作流交给 agent，那个是带工具层和测试的 harness 插件。
- 通用 skill 的取舍见 [[Skills]]、[[薄技能与重框架]]。

入口：[[indexes/开源项目]]、[[indexes/Skills]]。
