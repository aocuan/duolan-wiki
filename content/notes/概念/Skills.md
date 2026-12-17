---
title: Skills
type: 概念卡
tags:
  - 概念
  - Skills
date: 2026-11-17
updated: 2026-12-16
status: evergreen
source_bot: 研究 · Agentic 工程实践
sources:
  - https://agentskills.io/home
  - https://github.com/agentskills/agentskills
  - https://developer.chrome.com/blog/skills-in-gemini-in-chrome
publish: true
---

# Skills

Skills 是给 agent 用的、按需加载的专项说明。典型形态是一个目录，里面有 `SKILL.md`，需要时还可以附带脚本和参考资料。

## 定义

上下文窗口有限，不能把整本方法论一次塞进 [[AGENTS-md|AGENTS.md]]。Skills 的设计就是：**用到再加载**。修测试有一套，做前端有一套，写设计评审又有一套。

开放标准由 Agent Skills 规范描述，见 [agentskills.io](https://agentskills.io/home) 和规范仓库 [agentskills/agentskills](https://github.com/agentskills/agentskills)（Apache-2.0）。Claude Code、Cursor、Codex 等都可以识别同一类文件。

好的 skill 通常很薄：把「怎么干」写成可执行的步骤和硬约束，能交给 lint 或测试的，就不要让模型每次再猜。

## 宿主扩到浏览器：Gemini in Chrome

Chrome 157 起逐步放量，Gemini in Chrome 支持 `SKILL.md` 规范，可以导入其他工具里写好的 skill 文件夹（[Chrome 开发者博客](https://developer.chrome.com/blog/skills-in-gemini-in-chrome)）。skill 结合当前页面和用户共享的标签页做上下文，可以自动触发，也可以用 `/` 命令手动调用。官方示例是把一串已关闭 issue 按团队模板写成 release notes。

和编码 agent 里的 skill 相比，浏览器宿主只支持规范的一个子集：

- frontmatter 只认 `name`、`description`、`metadata`，`license` 等其他字段导入时会被删掉；
- **不支持脚本**：带 `.js`、`.py` 等可执行文件的 skill 传不上去，只能有说明和参考文件（md、html、pdf、csv、txt 等）；
- 最多同时启用 100 个 skill；
- 按三段加载：每次请求只看所有 skill 的 name 和 description，判断合适才读整份 `SKILL.md`，说明里要求时才打开参考文件。

判断：`SKILL.md` 已经从编码 agent 扩到浏览器助手，成了跨宿主的事实标准。想让一个 skill 换宿主也能用：description 写成「什么时候用」的触发条件；把对宿主的假设（文件系统、shell、页面上下文）写进说明；能不靠脚本就不靠脚本，靠脚本的部分单独放、注明只在有 shell 的宿主上可用。打包细节见 [[Skill打包注意事项]]。

## 和相近概念的差别

- 和长提示词：skill 是可安装、可版本管理、可在多个仓库复用的工件，不是聊天里的一段话。
- 和 [[Harness]]：harness 是工位本身（规则、工具、沙箱、钩子）；Skills 是放在工位上、按任务取用的说明书。
- 和重型规格框架：用 Skills 组合工作流，和装一套替你管全程的方法库，是两条路。取舍见 [[薄技能与重框架]]。
- 和会自我演化的 skill 系统：[[WikiSkill]] 这类论文还在探索「从执行轨迹里积累 wiki，再回写 skill」，比手工维护的 `SKILL.md` 更重，不必一上来就上。

前端设计方向的具体串法见 [[前端设计Skills怎么串]]。相关入口：[[indexes/Skills]]。
