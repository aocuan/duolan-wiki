---
title: 索引 · Agent 工程
tags:
  - index
date: 2026-11-17
updated: 2027-01-02
publish: true
---

编码 agent 在工程里怎么落地。先读概念，再读综述，需要时再下到具体技能取舍。

## 概念

- [[Harness]]：模型外面那套工位
- [[AGENTS-md|AGENTS.md]]：给 agent 的仓库入职手册
- [[Skills]]：按需加载的专项说明
- [[ACP]]：控制面和编码 agent 之间的插头
- [[Harness-Engineering]]：编码 agent 源码里的构成
- [[Task-Framing]]：任务表述本身就是评测变量
- [[逐轮模型路由]]：每一轮按需选工作流、模型和推理强度，并保住 prompt 缓存
- [[隐藏的Agent指令]]：网页里只写给 agent 看的隐藏文字，按不可信输入处理
- [[审查回放评测]]：用历史 bug PR 回放测 AI 代码审查的召回和噪音，审查规则要在自家 bug 上证明有用
- [[Agent安全分层]]：审计、隔离、安全工具、身份、权限、意图、组织策略八层，能下推的概率检查换成确定性控制
- [[去中继Agent互联架构]]：跨用户 Agent-to-Agent 互联的无中继端到端加密与读写分离沙箱

## 综述

- [[AI-native-SDLC]]：几份「AI-native SDLC」材料主语不同
- [[薄技能与重框架]]：薄技能包和规格框架怎么选
- [[长时间运行Agent的可靠性]]：调度持久、可重放、完成可核对
- [[操作后状态校验]]：agent 操作界面时一步没变化就判失败
- [[Prompt缓存TTL]]：人一停顿，缓存过期就成了隐性成本
- [[Flowsh]]：按数据流决定 shell 命令要不要审批
- [[FreeHand]]：前沿模型配极简 harness，作者自测胜过官方 harness
- [[规则文件腐烂]]：规则只增不删、过期了还压过代码，以及怎么治
- [[MiniMax-Code]]：厂商开源的完整编码 harness，主打省 token
- [[AaOS]]：把 agent 当不可信进程，副作用在模型外裁决
- [[2026-12-编码Agent环境成攻击目标]]：蠕虫投毒 agent 配置、暴露的 dev server 被用来偷 AI 编码工具凭证
- [[无编排多Agent自愈闭环]]：Block 在公开频道用三角色 agent 不写编排代码跑通修 Bug 闭环
- [[OpenCode]]：v2.6.0 放弃 Electron 转向 Rust + Rune 原生架构，多层 Subagent 与对齐厂商的自动压缩
- [[MergeReady-Bench]]：实测 6 大顶流编程 skill 多数让 agent 更差且更贵，先跑 eval 再留
- [[agent-trace-analyzer]]：用轨迹模型从本地编码会话日志反推规则与 skill
- [[Rattle]]：Anthropic 开源的类 Rust 依赖类型语言与 AnTT 证明助手（研究预览），形式化验证只保实现符合规约
- [[2026-12-模型护栏误杀与单任务API成本]]：Opus 5.5 生物安全误杀与 Fable 5.2 单任务成本脱节，推动按任务计费评估与跨厂商回退

相邻主题：[[indexes/Skills]]、[[indexes/开源项目]]。回到 [[indexes/index|索引]]。
- [[Harness2|Harness²]]：递归式 Agent Harness 优化框架
- [[NOCA]]：Computer-Use Agent 五道外部确定性安全防线
- [[形式化验证Skills]]：把 Lean 4 / TLA+ 接入编码 Agent 工作流
- [[jcode]]：Rust 编写的多编码 Agent 并行运行底座
- [[OpenCodeReview]]：确定性静态规则流水线 + LLM Agent 混合代码审查架构
- [[Code-Mode代码化工具调用]]：用懒加载 search() 与进程内代码执行替代前置全量 tool schema
- [[Clicking-the-Past]]：视频流 Computer-Use Agent 的 Decoupled Grounding 解耦定位原则
- [[reverse-api-engineer]]：将网页操作录制 HAR 自动沉淀为强类型 API 客户端
- [[sandbox-runtime]]：无容器 OS 级进程与本地 MCP 沙箱（sandbox-exec / bubblewrap）
- [[Monty]]：Rust 亚毫秒级默认零权限 Python 沙箱
- [[nanolize]]：从文件数、检查轮次与按需加载控制多轮编码 Agent 成本的 Skill 套件
- [[Rune]]：内置无头渲染与交互自检能力的 Rust 跨平台 GPU UI 框架
- [[混合式实时安全监督Agent]]：确定性规则 + 选择性 AI 跨步上下文审查的运行时安全监督门禁
- [[纯Bash工具面与Coding-Agent收敛]]：前沿编码模型仅用沙箱 Bash 工具即可打平通过率并减少 20%–59% 输入 token 的实测与 Harness 收敛原则
- [[DSH-Go]]：跨手机与桌面六端遥控并编排多台机器 Coding Agent 的统一客户端
- [[oMLX]]：带 SSD 持久化 KV Cache 的 Apple Silicon 本地长上下文 Agent 推理底座
- [[future-agi]]：LLM / Agent 追踪、评测、仿真、网关与护栏一体化平台
- [[2026-12-开放权重模型]]：补充笔记本级开放权重模型约 11 个月追平前沿（Epoch AI）
- [[左移检查]]：把 agent 犯过的错前移成类型、lint 或 CI 检查，而不是写进规则文件
- [[2026-12-Ansible-Galaxy供应链事件]]：官方注册表被入侵时，只锁定版本不够，还要核对历史哈希或签名
- [[Lusor]]：agent 操作真实手机 App 的运行层
- [[无人值守Agent权限边界]]：无凭证隔离容器、宿主机外执行器和资金上限，控制常驻 agent 的爆炸半径
- [[左移检查]]：补充 2026 年末“轻 skill + 机械门禁”的收敛趋势
- [[Solo-or-Spawn]]：CI 修复任务实测显示编码 Agent 自主派发 subagent 未必更快更省，盲目并行易付协调税
- [[RSIBench]]：评测 agent 自我改进 harness 的收益能否泛化到留出任务
- [[DeerFlow]]：字节跳动开源的长任务 agent 运行框架，子 agent、记忆、沙箱一体（MIT）
- [[Hatchet]]：为长任务和 AI agent 提供排队、重试与持久化工作流（MIT）
