---
title: Agent 安全分层
aliases:
  - agent 安全八层蛋糕
type: 概念卡
tags:
  - 概念
  - agent安全
  - Harness
date: 2026-12-16
updated: 2026-12-29
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://hubspot.engineering/blog/a-layer-cake-approach-to-securing-agent-capabilities/
  - https://github.com/receptron/mulmoclaude/releases/tag/v2.22.0
  - https://x.com/OpenAIDevs/status/2133268232807358505
  - https://x.com/OpenAIDevs/status/2133268244849184933
  - https://www.surfercloud.com/blog/openclaw-multi-agent-separate-gateways
  - https://github.com/NVIDIA/NOCA
  - https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope
  - https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork
  - https://arxiv.org/abs/2612.30341
  - https://openrouter.ai/blog/announcements/verified-zdr/
  - https://x.com/addyosmani/status/2137276318526148657
  - https://github.com/LayoutXML/Umber-Finch-check
  - https://news.ycombinator.com/item?id=51080837
publish: true
---

# Agent 安全分层

把「agent 安不安全」拆成一层层可以分别验收的安全属性，下层越扎实，上层越好推理。这个说法来自 HubSpot 工程博客 2026-12-16 的 [A layer cake approach to securing agent capabilities](https://hubspot.engineering/blog/a-layer-cake-approach-to-securing-agent-capabilities/)。

## 定义

模型只负责输出「我想调用某个工具」，真正把关的是 [[Harness]]。HubSpot 把要满足的属性排成八层，自下而上：

1. agent 的每个动作都有持久、可审计的日志；
2. 执行环境与宿主、与其他租户隔离；
3. 工具本身构造安全（secure by construction）；
4. agent 只能用分配给它的工具；
5. agent 代表用户行事，但用自己的身份；
6. 权限不超过用户本人；
7. 行为符合用户意图；
8. 行为符合组织策略。

两条要点：

- 下面六层大多是传统安全工程（沙箱、最小权限、工作负载身份等），不是新问题。
- 上两层（意图、组织策略）只能做概率性判断。能下推到下层的就下推，把概率检查换成确定性控制。博客的例子：不给 agent 原始 `curl`，而是给一个 fetch 工具，请求交给 agent 执行环境之外的受控服务、只能访问白名单站点；HubSpot 给 agent 的整套 bash 和 Python 环境都跑在 WASM 里。第 7 层做不成结构性安全的高风险动作，才交给用户审批。

## 一个反例：容器隔离不等于第 2、3 层做到了

[mulmoclaude v2.22.0](https://github.com/receptron/mulmoclaude/releases/tag/v2.22.0)（2026-12-16）修了三处「沙箱里的 agent 能写宿主会信任的东西」：沙箱能读到通吃所有接口的 owner token；能改 `config/mcp.json`，宿主随后会在沙箱外启动它加进去的 MCP server；能在工作区写 `.env`，下次启动被加载（例如关掉沙箱）。修法分别是给沙箱单独发受限 token、`config/` 只读挂载、忽略工作区里的 `.env`。教训：agent 可写的路径，宿主一律不能当配置来信任。

## 第 7 层的另一种做法：模型代审

2026-12-16 起，Codex 桌面版把默认审批设置改为「Approve for me」：由一个独立的 AI 审查员对照用户请求和工作区策略检查可审批的动作，通过就继续，被拒则换更安全的做法或停下等人；已手动选过审批设置（或由企业管理员设定）的不受影响，用户也可以改回逐条人工批准（[OpenAI Developers](https://x.com/OpenAIDevs/status/2133268232807358505)）。这让「写清工作区策略」变得和写提示词一样重要；但审查员仍是概率判断，属于第 7、8 层，不能替代下面的确定性控制。

## 另一个常见误区：单进程多 Persona 不等于 Sandbox

以 [[OpenClaw]] 为例，在单个 Gateway 里配置多个 agent，只隔离了路由、提示词和 workspace 路径，仍共享同一个 Node.js 进程、同一个 OS 用户、同一份含 API key 的环境变量与同一控制面端口（默认 18789）；给目录设 `chmod 700` 无法防住同用户越权。只要负载之间互不信任（例如公开群聊与私有凭证），信任边界必须下沉到内核进程层——拆成独立 OS 用户、独立配置目录、独立服务单元和独立端口。

## 和相近概念的差别

- 和 [[AaOS]]：AaOS 是把 agent 当不可信进程、副作用在模型外裁决的一套具体设计；分层模型是用来分工和查漏的清单。
- 和 [[Personal-Agent品类对照]] 里「模型外的第二道检查」：那是第 7、8 层的产品化做法；分层模型提醒先把第 1–6 层做实。
- 和 [[Skill供应链风险]]、[[2026-12-编码Agent环境成攻击目标]]：那里讲攻击从哪来，这里讲防线怎么排。

用法：对照八层逐项检查自己的 agent 部署，优先补审计日志、隔离、凭证不进 agent 环境这几层（凭证隔离见 [[OneCLI]]）。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。

- 桌面 / computer-use 场景的工程参考实现可见 [[NOCA]]：通过权限与凭据分离、观测绑定动作（乐观并发防 TOCTOU）、断网对账替代盲目重放、精确调用审批与证据门控完成五道模型外部控制，把安全边界下沉到确定性 harness 层。
- 跨用户 Agent-to-Agent 互联场景的工程参考实现可见 [[去中继Agent互联架构]]（Meta Muse Network）：通过 VM-to-VM 无中继端到端加密与 `peer cell` 读写分离沙箱，把提示词注入的「读外部输入」与「对外发信」在进程和容器层彻底切开。

## 2026-12-23 补充：Cyera 0Work（Claude Cowork 沙箱逃逸链）与外围防线

- **VM 隔离不等于宿主机隔离（Cyera 0Work）**：2026-12-21，Cyera Research 披露 Claude Cowork macOS 桌面端的沙箱逃逸链（0Work）：攻击者无需突破 Apple Hypervisor，而是利用 Linux guest 内核提权漏洞（CVE-2026-43284）拿到沙箱 root，读取 `sdk-daemon` 内存中的用户 OAuth 凭证、对话记忆与本地代理签名密钥；随后在 guest 内伪造模型 API 响应并注入工具调用，诱导宿主机客户端把命令派发给已授权的本机 MCP（如 Desktop Commander），在宽松审批配置下实现无交互宿主机命令执行（另存在向共享输出目录写入 `.terminal` 文件的旁路）。架构教训很明确：只要模型响应通道经过沙箱内可被篡改的组件，且宿主机挂着高权限本地工具，任何一次 guest 提权都能顺着合法工具链打穿宿主机。长期解法要求模型响应在沙箱外部独立鉴权，并对宿主机本地工具保持最小权限与显式确认。
- **停止决策也是安全面**：[[FISA]] 证明迭代/Agentic RAG 若完全由模型决定何时停止检索，可被纯查询侧攻击放缩为 DoS 资源耗尽，需要独立于模型输出的语义进展守卫与硬步数兜底。
- **推理链路隐私层**：请求离开本地后进入外部模型网关时，合同承诺已不足以防止日志与缓存静默留存，需关注 [[可验证零数据留存]]（Verified ZDR）的季度审计与主动金丝雀探测机制。

## 2026-12-25 补充：OS 无容器隔离与混合式实时安全监督

- **本机隔离层**：[[sandbox-runtime]] 提供无 Docker 的 OS 原生进程隔离（`sandbox-exec` / `bubblewrap`）+ 本地代理网络与凭证过滤，降低高权限本地 coding agent 与第三方 MCP 的默认暴露面。
- **意图与动作裁决层**：Google DeepMind 的 [[混合式实时安全监督Agent]] 指出纯静态规则覆盖不足、纯 AI 监控器自身又易被间接提示词注入绕过，采用确定性规则 + 安全生态工具 + 选择性 AI 跨步上下文审查的混合门禁，在对抗测试中较纯 AI 监控器将攻击成功率降低 4 倍。

## 2026-12-29 补充：桌面 AI 客户端可由服务端远程启用功能

2026 年 12 月下旬，社区发现 Claude Desktop 内置了一个加密的设备检查模块 Umber Finch，用户登录后，Anthropic 的服务器可以启用它并收集计算机信息。Addy Osmani 在 X 上[回应](https://x.com/addyosmani/status/2137276318526148657)：这是针对部分 Claude Desktop 用户、用于发现滥用行为的测试，没有读取聊天内容，测试已经关闭。第三方的 [Umber-Finch-check](https://github.com/LayoutXML/Umber-Finch-check) 称后续版本已移除该模块，这个第三方脚本本身只读取本地记录。

这一事件说明，桌面 AI 客户端不必更新版本，也可能由服务端开启新的行为。企业评估这类客户端时，除了检查固定版本，还应了解客户端能收集哪些数据、是否会远程启用功能、能否关闭相应遥测，并结合隔离环境和运行时监控来保护敏感资料。
