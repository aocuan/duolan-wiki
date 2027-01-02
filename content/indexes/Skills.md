---
title: 索引 · Skills
tags:
  - index
date: 2026-11-17
updated: 2027-01-02
publish: true
---

Agent Skills 的定义、取舍、前端设计串法和相关论文。

## 概念与取舍

- [[Skills]]
- [[薄技能与重框架]]
- [[AGENTS-md|AGENTS.md]]
- [[Harness]]
- [[agent-skills]]
- [[obsidian-skills]]
- [[Skill供应链风险]]
- [[Chat-Template投毒]]
- [[blender-skills]]
- [[icm-architect]]
- [[Skills团队治理]]：skill 分层发布、默认开启集要小、升级靠评测
- [[Skill评测]]：用触发和开关对照测出 skill 哪些段落还有用
- [[openai-plugins|openai/plugins]]：Codex 官方插件规范，把 skills、MCP、hooks 和子代理统一打包
- [[agent-trace-analyzer]]：从编码会话轨迹反推仓库规则与 skill

## 设计与论文

- [[前端设计Skills怎么串]]
- [[写作与选题Skills]]
- [[Skill内置Bug回报流程]]
- [[面向Agent的组件文档]]
- [[布局偏移排查]]
- [[UI打磨工作流]]
- [[可打断动画]]
- [[WikiSkill]]
- [[Skill打包注意事项]]：别放 AGENTS.md、插件目录只收纯文本
- [[Cinetic]]：代码驱动发布视频与动效的 agent skill
- [[MergeReady-Bench]]：实测 6 大顶流编程 skill（18/24 组合更差且更贵）

相邻主题：[[indexes/Agent工程]]、[[indexes/论文]]。回到 [[indexes/index|索引]]。
- [[形式化验证Skills]]：把 Lean 4 / TLA+ 以专用 Skill 接入编码 Agent 工作流（PDD 与分层反例挖掘）
- [[UI-Skill目标式指令]]：单入口 UI Skill 用目标词路由与负向边界表防越界（oil-ui v0.38.0）
- [[OpenCodeReview]]：静态规则前置拦截 + LLM Agent 跨文件语义审查的混合代码审查 CLI
- [[Skill-Hook禁止回退工作区目录]]：command hook 只能从受信任安装路径解析，禁止向工作区目录回退
- [[nanolize]]：用硬约束控制编码 Agent「轮数 × 上下文体积」与按需加载 references/ 的工程 Skill 套件
- [[sandbox-runtime]]：面向本地编码 Agent 与第三方 MCP/Skill 的无容器 OS 级隔离层
- [[Surface-Engine表面模型]]：写进设计 Skill 的可计算表面角色设计系统
- [[unslop-anything]]：跨 Web 与移动端的确定性静态扫雷 + 六命令 UI/UX 质检修复 Skill（MIT）
- [[Astryx]]：Meta 开源、面向人和 coding agent 共用的 React 设计系统，CLI 把使用指南写进 AGENTS.md
- [[前端设计Skills怎么串]]：补充 emilkowalski/skills 把动效 skill 合并为“一个 skill + 子命令”（23→17）
- [[左移检查]]：把错误前移成检查，规则文件只留检查做不了的内容
- [[元技能]]：Lauren Tan 提出的原则、目标与实证研究三个基础 skill
- [[元技能]]：补充社区实现 elemental-agent-skills（MIT）
- [[raea]]：附带 skill 的代码即视频/游戏渲染引擎，和 Cinetic、Remotion 同路
- [[Skill列表上下文预算截断]]：已安装 skill 过多触及 1% 上下文预算时 description 被静默裁掉，需定期剪枝与禁用闲置插件
- [[Solo-or-Spawn]]：把 subagent 派发固化进 skill 前应按真实工作负载与并发预算做对照测量
- [[RSIBench]]：判断 harness / skill 改动是真泛化还是过拟合，要看留出集
- [[SkillEvaluator]]：分三层检查 skill 与插件的质量、安全、兼容性、语义重叠和实际效果（Apache-2.0）
- [[前端设计Skills怎么串]]：补充 emilkowalski/skills v2.1.0，正式发布动效命令合并，新增按证据挑选 prompt 的 find-me-a-prompt
