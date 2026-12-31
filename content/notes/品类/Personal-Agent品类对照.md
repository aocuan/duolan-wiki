---
title: Personal Agent 品类对照
type: 主题综述
tags:
  - 开源项目
  - 综述
date: 2026-11-17
updated: 2026-12-31
status: evergreen
source_bot: 研究 · 开源 Agent 项目
sources:
  - https://openai.com/index/introducing-gpt-live-1-2/
  - https://github.com/openclaw/openclaw
  - https://github.com/felinics/Memoh
  - https://github.com/LodyAI/Lody
  - https://github.com/block/buzz
  - https://finance.yahoo.com/technology/ai/articles/metas-ai-agent-muse-hit-194500856.html
  - https://www.emarketer.com/content/agentic-volume-jumped-36--on-black-friday--fraud-liability-still-unresolved
  - https://github.com/elie222/rakazo/releases/tag/v0.19.0
  - https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/
  - https://github.com/kortix-ai/CompanyOS/releases/tag/v0.18.0
  - https://github.com/walidboulanouar/freefall
  - https://www.nbd.com.cn/articles/2026-12-15/4679168.html
  - https://github.com/onecli/onecli/releases/tag/v3.0.0
  - https://thenextweb.com/news/interoperable-context-letter-ai-agent-memories-private
  - https://arxiv.org/abs/2612.07857
  - https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace
  - https://docs.openclaw.ai/releases/2026.12.6
  - https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/
  - https://claude.com/changelog/claude-duet-out-of-research-preview
  - https://siliconangle.com/2026/12/10/anthropics-claude-duet-ai-agent-for-work-leaves-research-preview-and-drops-its-waitlist/
  - https://openai.com/index/meet-skydive/
  - https://mbjinx.github.io/blog/pa-world/en/
  - https://about.fb.com/news/2026/12/muse-network-connect-your-muses-and-get-more-done-together/
  - https://muse.ai/blog/how-we-built-muse-network
  - https://cmu-l3.github.io/blog/2026/flashcua/
  - https://github.com/mdiri-ai/SoduWork/blob/main/LICENSE
  - https://www.cyera.com/research/0work-sandbox-to-host-escape-chain-in-claude-cowork
  - https://x.com/FishWoWaterA/status/2137549427598627253
  - https://github.com/lusor-ai/lusor
  - https://github.com/sherwinvishesh/bungee
  - https://www.revos.ai/blog/hermes-agent-vs-openclaw
publish: true
---

# Personal Agent 品类对照

开源「个人 agent」看起来都像聊天助手，其实经常不是一类产品。先把品类钉死，再谈能不能自托管、开了哪一层，比较才有意义。

## 结论

至少要分成五层。一个仓库通常只把其中一层做深，README 却可能把相邻能力写得很满。

| 品类 | 它真正做的事 | 例子 |
|---|---|---|
| 个人助手 / 网关 | 自己跑一个入口，把助手接到聊天渠道、文件和工具上 | [[OpenClaw]]、[[Hermes-Agent]]、[[nanobot]]、[[NanoClaw]]、[[Octop]] |
| Agent 电脑 / 工作台 | 给每个 agent 一台带桌面、浏览器和文件的隔离环境 | [[Memoh]]、[[Rakazo]]、[[OpenMausBot]]、[[OpenBot]]、[[Maka]]、[[Goose]]、[[OpenHands]] |
| 会话控制面 | 调度已经在跑的编码 CLI，共享会话、差异和权限 | [[Lody]]、[[Paseo]]、[[Herdr]]、[[t3code]]、[[Omnigent]] |
| 团队房间 | 人和 agent 作为成员待在同一套频道或房间里 | [[Buzz]] |
| 看板 / 派活 | 建任务、分给某个 agent、看进度、等人来评审；自己通常不写代码 | [[Multica]]、[[Agent-Orchestrator]]、[[Paperclip]] |

还有一层常常被混进来：**沙箱或云开发环境**。它解决的是「给人和 agent 一台可回收的运行环境」，不是聊天产品，也不是个人助手。不要和上面五类放进同一张竞品表。

## 怎么判断开源范围

口诀就一条：宣传里把团队、手机、同步写得很满时，去看仓库里有没有对应的服务端。没有，云就是产品；服务端都在、只缺托管运维，才是可自托管路线。

对照见各项目卡：[[Lody]] 属于前者，[[Memoh]]、[[OpenClaw]]、[[Buzz]]、[[Rakazo]] 更接近后者，但各自开的不是同一层。组织级的多人协作另见 [[AI-Native组织对照]]，电脑和沙箱另见 [[Agent电脑与沙箱层]]。

## 不要混用的几个词

- **个人 agent**：一直在线、能用工具把事办完的助手。和「你问我答」的聊天机器人不同。
- **Agent 电脑**：给 agent 用的隔离环境，关了笔记本电脑它仍可继续跑。不是人去远程桌面写代码的开发机。
- **共享会话**：多个人进入同一个 agent 对话交替下指令。这和「一个团队里每人各有一个助手」不是一回事。
- **自托管**：能在自己的机器上跑起来，不等于官方把可拿去当商品卖的多租户云也开了源。

相关项目卡见上表。
还有两类不要和上面的开源项目卡混着比。一是源码可见但不是 OSI 开源的产品，例如 Agor（BUSL-1.1），可以看形态，不能按开源内核来用。二是形态很像带桌面的个人 agent、但对话或云层仍依赖闭源服务的模板，开源对照时应把这一层写清楚，再去看 [[Rakazo]]、[[OpenMausBot]]、[[Memoh]] 这类能自托管的底座。

2026 年 11 月出现的 [[nod]] 也属于「个人助手 + 自带电脑」这一形态，可以和 [[OpenMausBot]] 对照看。

2026 年 12 月初，闭源大厂的个人 agent 明显在把执行环境从使用者本机搬到厂商云端（Claude 关闭 Dispatch 转向云端 Cowork，Codex Cloud 加入浏览器和桌面控制），详见 [[Agent电脑与沙箱层]]。开源侧 [[Rakazo]] 0.17.0 则在补团队共享和可编程入口。

## 代购场景：能力之外，还要商家放行

2026 年黑五是个人 agent 代购的第一次大规模真实检验。据 Stripe 首席经济学家的数据（[eMarketer 转述](https://www.emarketer.com/content/agentic-volume-jumped-36--on-black-friday--fraud-liability-still-unresolved)），经 Stripe Link 的 agent 交易额比上一个峰值高 36%，agent 花费周环比几乎翻倍；同一篇报道也指出，欺诈责任该由谁承担仍未解决。

另一面，Reuters 用 Meta 的 Muse 做了 200 美元节日购物实测（[报道](https://finance.yahoo.com/technology/ai/articles/metas-ai-agent-muse-hit-194500856.html)）：下单阶段 11 次走不通；包括 Amazon 在内的几家零售商不让外部 agent 扫描网站，Amazon 还说已要求 Meta 把自己排除在外，理由是 Muse 似乎会获取并保存用户凭证、抓取账户数据。顺利下单的多是和 Muse 建了官方连接器的合作商家；也有零售商只提供自家的购物助手，以便自己掌握用户数据。

判断：个人 agent 购物正从「模拟人点网页」转向「商家授权的连接器或协议」。拿不拿得到商家放行、支付责任怎么安排，比模型或浏览器操控能力更决定体验；只靠浏览器代登录的开源或自部署 agent，在电商场景里会越来越吃亏。浏览器这一层见 [[Agent电脑与沙箱层]]。

## 登录网站：凭证留在密码管理器，不进模型

2026 年 12 月第一周，几家产品不约而同改了「agent 怎么以用户身份登录网站」：

- [[Rakazo]] 0.19（开源，Apache-2.0）：bot 的网站登录可以留在使用者自己的密码管理器里，旁边配一个小网关，由专门的登录 bot 在正确站点代填，密码不经过模型；默认关闭，需运营者显式开启。
- OpenAI 的 dots（闭源云服务，[官方说明](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt/)）：经用户批准，在 agent 的云端电脑上填入 1Password 或 ChatGPT 密码管理器里保存的登录；购物结账走 ChatGPT Wallet，由用户逐笔批准，官方称钱包不向外暴露真实卡号。
- Kortix CompanyOS v0.18：Browser accounts，agent 先在可见浏览器里登录一次，之后在后台无头复用该登录；该项目许可证在 GitHub 上显示为「NOASSERTION」，按源码可见而非 OSI 开源看待。
- [[OneCLI]] 3.0：不在登录层，而是在 API 密钥层，把密钥放进保险库，由网关代为附上，按条目设审批。

判断：凭证管理正在从「交给 agent 保管」转向「由密码管理器、钱包或保险库代填，模型看不到明文」。评估自部署方案时，「凭证会不会进入模型上下文或日志」应列为一项检查。这和上一节商家放行是同一方向：决定体验的是授权通道，不是浏览器操控能力。

## 可迁移的上下文：文档和 skill 能带走，记忆不一定

2026-12-07，OpenAI、微软、英伟达和 Notion 发布「interoperable context」联合信（[TNW 报道](https://thenextweb.com/news/interoperable-context-letter-ai-agent-memories-private)），承诺使用并扩展 MCP、[[AGENTS-md|AGENTS.md]]、Agent Skills、Agent Plugins 等标准，让知识库、可复用的 skill 和指令、agent 之间交接的文件能在不同 agent 之间迁移，没有标准的地方一起制定。但信里写明，对话历史、记忆、个性化和其他内部状态可以留在各家 agent 内部。MCP 的发起方 Anthropic 不在这四家里。

判断：用户换 agent 能带走文档和 skill，不一定能带走 agent 学到的关于自己的东西，锁定点正从「工具接入」转向「记忆与个人上下文」。对开源和自部署方案，记忆可导出、格式开放会成为更明确的差异点。

记忆本身也有权限问题：[[Learned-Behavior-Ambient-Authority]] 显示，自进化 agent 学到的经验如果不按授权上下文限定，会把数据泄露给不该看的人，修法是在检索层按来源标签过滤。共享给多人或多个场景的 agent，记忆要先分区再谈迁移。

## 按身份分层：个人 agent 用本人身份，团队 agent 拿独立账号

2026-12-09 Google 在 Workspace 里推出 Gemini agent 和 minis（[官方博客](https://workspace.google.com/blog/product-announcements/introducing-the-gemini-agent-and-minis-in-google-workspace)），明确采用「双 agent 模型」：

- **个人 agent 和个人 mini** 用你本人的 Workspace 身份，有持久记忆，只能用你授权的工具和文件，对外发东西必须先经你批准。
- **团队 mini** 是「同事型」agent，有自己的已验证账号、专用子域邮箱、Drive、日历和云电脑；新建时对你的私有数据零权限，像新同事入职一样逐个分享文件夹、转发邮件、拉进群。企业版里创建团队 mini 默认关闭，由管理员按组开启。

判断：继 dots 给 agent 专属邮箱之后，「给 agent 独立身份 + 默认零权限 + 外发审批」正在成为大厂标配，权限边界从「提示词里约束」变成「账号体系里约束」。开源侧多数仍让 agent 借用主人身份，这是值得跟的差距。另一条防线在记忆层：[[OpenClaw]] 2026.12.6 给来自网络等不可信来源之后的长期记忆写入打标记，人工改过才重新进入上下文。

## 模型外的第二道检查：闭源个人 agent 的安全标配

2026-12-10 前后，大厂个人 agent 的安全设计趋同：

- Meta Muse 在韩国上线（[Meta 新闻稿](https://about.fb.com/ko/news/2026/12/meta-muse-launch-in-korea/)）：每个用户的 Muse 在云端专用虚拟机 Muse Secure VM 里运行；同一台机器上另有一个与 Muse 系统级隔离的安全 agent，核对 Muse 的动作和外发数据是否在用户授权范围内。登录凭证放在单独的存储里，Muse 看不到密码和支付信息；发邮件等敏感操作先给用户看内容、批准后再执行。
- Claude Duet 结束研究预览（[官方更新](https://claude.com/changelog/claude-duet-out-of-research-preview)、[SiliconANGLE 报道](https://siliconangle.com/2026/12/10/anthropics-claude-duet-ai-agent-for-work-leaves-research-preview-and-drops-its-waitlist/)）：用一个独立分类器检查重要动作是否符合用户的要求；用户可以看着它的云端浏览器，随时接管再交回；可用 1Password 保存的登录（部分国家）；邮件、日历、文档类工作开工前询问的频率降低约三分之一，付款、删除等高风险动作仍需批准。

判断：每人一台独立云电脑、凭证与模型隔离、模型之外再加一道检查、人可以围观和接管，正在成为闭源产品的标配。开源自托管项目若想对标，至少要补齐「凭证不进模型」（见上文和 [[OneCLI]]）与「模型外的策略检查」两层；后者的系统化做法可参考 [[AaOS]]。编码 agent 一侧，Codex 桌面版 2026-12-16 起默认由独立 AI 审查员代批动作；这些「模型外检查」放在安全分层里的位置，见 [[Agent安全分层]]。


## Computer use 从截图循环转向实时视频流

2026-12-14，OpenAI 在 ChatGPT macOS 桌面端推出 [Skydive](https://openai.com/index/meet-skydive/)：不再走「截图 → 思考 → 操作 → 再截图」的回合制循环，而是把整个桌面的实时视频流和语音（音频 token）持续送给模型，用户还在说话时它就开始执行第一步；用户动鼠标即可随时接管，发消息、永久删除文件这类动作前会停下来等确认。

- 官方数据：在 OSWorld 2.1 上，和旧版 ChatGPT computer use 用同一模型时准确率相近，单任务耗时从约 11 分钟降到约 2 分钟。说明当前桌面操作的主要瓶颈是延迟，而不是准确率。
- 安全栈也改成实时：动作执行前做检查，可拦截；官方称不保存屏幕画面、视频和麦克风音频，只在安全检查标记时保留文字记录、屏幕内容的文字摘要和动作记录。
- 同日 DeepSeek 发布开放权重（MIT）的 V4.1-Flash-1214，主打 computer use 和并行工具调用，开源自部署的个人 agent 也有了可用的桌面操作底座，但仍是回合制，见 [[2026-12-开放权重模型]]。

判断：个人 agent 的 computer use 竞争从「能不能做成」转到「多快、多便宜、能不能边看边改」，开源侧短期难复制实时流式推理栈（这一判断次日即需修正，见下节）。训练侧的对应问题是世界会变：工具调用分高的模型，在会中途变故的模拟世界里照样漏报和过度打扰，见 [[PA-World]]。
### 修正：开源本机替代一天就出来了

Skydive 发布后约一天，GitHub 上出现一批自称开源替代的本机应用，最快的是 [[Freefall]]（MIT，截至 2026-12-15 太平洋时间 8,888 星）和 opensky（MIT，1,083 星）。它们不自研实时推理栈，而是接现成的实时模型（OpenAI Realtime、Gemini Live），再把「规划」和「这一步做完没、危险吗」这类有界判断拆给大模型和快速[[决策模型检索|决策模型]]，每条命令过一道本机安全门。

判断修正：开源侧复制的门槛比预想低，靠的是现成实时模型加快慢分工；但速度和可靠性能否达到官方水平，还没有独立评测。

## 手机系统级「替你点」受阻，转回应用层

2026-12-14 22 时，豆包手机助手下线系统级智能体（识别屏幕、模拟点击、跨应用自动操作），涉及努比亚 M153 与 NaviX Ultra 两款机型；豆包 App、语音助手等基础功能不受影响（[每日经济新闻实测报道](https://www.nbd.com.cn/articles/2026-12-15/4679168.html)）。报道 12-15 复测：跨应用自动操作已失效，只能打开 App、应用内要用户自己操作；屏幕问答仍可用。

背景：上线后微信、淘宝、支付宝等头部应用相继触发风控；NaviX Ultra 推出屏幕自动化操作声明协议（SAEP）把是否允许 AI 操作交给第三方开发者，30 天公示期结束后超过 150 款主流应用明确拒绝。字节随后把路径从操作系统层转到应用层：办公场景由「豆包工作」承载，公测中的 AI 助理「小豆」在用户授权的单一入口里承接部分生活服务。

判断：手机上「替用户操作第三方 App」的个人 agent，主要障碍不是模型能力，而是第三方 App 不接纳加上安全顾虑。和桌面端 Skydive、Freefall 的路线形成对照：桌面上屏幕操作还走得通，手机上短期更可行的是官方 API、连接器或应用内入口。

入口：[[indexes/开源项目]]。

## 2026-12-18 补充：Markdown 为底 + Chief/Inbox 验收的自托管形态

除 [[OpenClaw]] 这类「多聊天渠道统一网关」外，早期开源项目 [[AnywhereAI]]（Apache-2.0）走的是另一条个人工作台形态：外部消息经 Chief 路由给本机或 SSH 远端的编码 agent，交付物统一回到 Inbox 验收，日程/待办/项目/笔记全部以纯 Markdown 为唯一数据源，数据库只做搜索索引。

## 2026-12-19 补充：全双工实时音视频模型下放到 API（GPT-Live-1.2）

2026-12-18，OpenAI 发布 [GPT-Live-1.2](https://openai.com/index/introducing-gpt-live-1-2/)，把原有的全双工音频架构扩展到原生全双工实时视频，使模型能同时「听、说、看」并支持自然打断与实时反馈。ChatGPT Plus/Pro/Business/Enterprise 已默认切换（iOS/Android 支持实时摄像头与屏幕共享，并接入 Codex 语音），Free/Go 默认切换为 GPT-Live-1.2 Quip；OpenAI API 同步开放全双工视频能力，并新增含中文普通话在内的 10 种 API 语音（总数达 40 种）。全双工音视频 API 正式开放后，实时屏幕辅导、硬件排障及桌面/移动端多模态个人代理的集成门槛将进一步下降。

## 2026-12-21 补充：从单人云端电脑迈向 Agent-to-Agent 互联（Meta Muse Network）

2026-12-21，Meta 发布 Muse Network，让不同用户的个人助手直接协同排期、传递信息与共享协作空间（Shared Spaces）。虽然 Muse 本身闭源托管、不可自部署，但其公开的工程架构为跨用户 Agent 通信提供了清晰的防提示词注入范本：每用户独立 VM 间建立无中继的 Noise 端到端加密通道，外部消息在独立的 `peer cell` 容器中处理且读取者无权直接外发，所有出站消息须以草稿形式经独立守护进程按关系共享规则审查放行。详细架构拆解见 [[去中继Agent互联架构]]。

## 2026-12-23 补充：实时 Computer-Use 降延迟、桌面沙箱逃逸与定向排他许可证

- **开源 VLM 百毫秒级实时操控**：CMU 开源的 [[FlashCUA]]（定制 vLLM fork + Mac 客户端）不重新训练模型，在单张 B300 上跑 Qwen4-35B-A3B 将截屏到动作延迟压到 ~100ms（Aim Trainer 每目标 219ms，约 Skydive 的 2 倍速，OSWorld-50 为 75.8%），证伪了「LLM 天生太慢做不了实时 computer-use」的直觉；不过依赖高端 GPU 且尚未挂标准开源许可证。
- **桌面 Agent 沙箱边界警示**：Cyera 披露的 Claude Cowork macOS 逃逸链（0Work，经 CVE-2026-43284 窃取 `sdk-daemon` 代理签名密钥伪造模型响应，借合法本机 MCP 执行宿主机命令）表明，把代码放进 VM 并不能自动保护挂有高权限本地工具的宿主机，细节见 [[Agent安全分层]]。
- **面向特定厂商的定向排他许可证出现**：本地 agent 工作台 [SoduWork](https://github.com/mdiri-ai/SoduWork)（星标 10,434，截至 2026-12-23）于 2026-12-21 将许可证从标准 MIT 改为自定义非 OSI 协议 `MIT + NO CLAUDE License (MITNC-1.0)`（`LicenseRef-MITNC-1.0`），明确将 Anthropic, PBC 及其关联方列为 Excluded Party，禁止其使用、分发或用于 TDM/模型训练，并要求衍生品继续传递限制。个人 agent 赛道二次开发与企业选型需额外核查许可证兼容性。

## 2026-12-25 补充：语音桌面 CUA 交互安全范式与混合式安全监督

- **桌面 CUA 接管交互范式**：H Company 开源的 macOS 语音/文字桌面应用 [[Hover]]（客户端 MIT，支持本地 483MB 免费 STT）示范了三项清晰的本机安全交互边界：人动键鼠立即让权暂停（松手 2 秒重截屏续跑）、不可逆/对外操作硬停确认无倒计时放行、点击前二次视觉位移比对防误点。
- **运行时混合安全监督**：Google DeepMind 公开的 [[混合式实时安全监督Agent]] 把确定性安全规则与选择性 AI 跨步推理结合，在动作执行前分流放行/阻断/人工确认，可作为 Personal Agent 权限与防提示词注入的参考架构。

## 2026-12-29 补充：个人 agent 的记忆进化不能照搬编码 agent

@FishWoWaterA 的长文《Agent RSI 02：Memory 进化与 Skill 工作流》指出，编码 agent 的后台记忆整理（见 [[记忆夜间和解]]）不能直接搬到个人助手，差别有四点：

1. **反馈信号**：编码有编译、测试和 CI 这些客观结果；个人助手只有模糊、延迟的隐式反馈，没有回复也不代表满意。可以用采纳率、用户改稿的编辑距离和重复纠正次数作为弱信号，多次观察到一致结果或经用户低打扰确认后再固化记忆。
2. **作用域**：代码仓库天然形成边界；个人的工作和生活交织，需要按场景和角色划分记忆，并标注哪些只给本人看、哪些可用于对外沟通。
3. **时间**：个人偏好会悄悄变化。长期稳定的事实和短期状态要分开，短期状态设置过期时间；偏好冲突时标记旧记忆失效，而不是直接覆盖，见 [[双时态]]。
4. **Skill 形态**：个人 skill 多是软性工作流，重点是何时主动出手、如何避免打扰，以及能否用一两句话调整风格。对外发消息、修改日程和花钱，必须在 skill 中固定确认步骤。

作者的结论是：编码 agent 追求准确和自动化，个人 agent 的难点在于克制，即决定该记什么、该忘什么，以及哪些事绝不能替用户决定。

同期可对照的两个早期项目：[[Bungee]] 在桌面操作前记录状态以便撤销；[[Lusor]] 让 agent 操作真实手机和云端手机上的 App。

## OpenClaw 与 Hermes Agent 的信任边界与选型分水岭（2026-12）

基于 2026 年 12 月底的公开架构对照（[RevOS 评估](https://www.revos.ai/blog/hermes-agent-vs-openclaw)与双方文档），[[OpenClaw]] 与 [[Hermes-Agent]] 的开源标准版都默认面向「高信任环境」，在多租户与宿主机隔离上存在共同边界：

- **默认执行环境**：两者默认都在宿主机直接执行工具和命令（均支持额外配置 Docker / 沙箱）。其中 OpenClaw 默认不拦截高危工具，Hermes 默认由 AI 审查器决定放行、拦截或询问。
- **权限与租户模型**：OpenClaw 将单个 Gateway 作为一个信任域，支持按角色限制会话与动作，适合互信小团队在聊天工具里共用；Hermes Agent 明确面向单租户技术所有者，同一频道内不提供按人细粒度权限。
- **企业化分叉**：OpenClaw Enterprise 走开源路线（pre-1.0），Hermes Business / Enterprise 为商业闭源产品。

选型判断：个人技术用户自建助理优先 [[Hermes-Agent]]，互信小团队共用优先 [[OpenClaw]]；一旦涉及跨客户多租户、数据主权与合规审计，两者的开源标准版都不够用，需要基于底层 Agent 框架自建隔离、权限与审计边界。

同期生态补充：[[BUADive]] 探索 Rust 跨平台实时语音可打断桌面控制并复用既有 CLI 订阅；[[MEMFORGET]] 基准则指出，个人 Agent 的隐私擦除与偏好撤销不能靠简单删记录或调检索预算解决，需要写入、检索过滤与生成约束协同设计。
