---
title: OpenClaw
type: 项目卡
tags:
  - 开源项目
  - 个人网关
date: 2026-11-17
updated: 2026-12-18
status: evergreen
source_bot: 研究 · OpenClaw 生态
sources:
  - https://github.com/openclaw/openclaw
  - https://openclaw.ai
  - https://github.com/openclaw/openclaw/releases/tag/v2026.12.6-beta.1
  - https://raw.githubusercontent.com/openclaw/openclaw/main/CHANGELOG/2026.12.1.md
  - https://openclaw.ai/blog/tencent-openclaw-foundation-partnership
  - https://github.com/openclaw/openclaw/pull/213437
  - https://docs.openclaw.ai/releases/2026.12.6
  - https://docs.openclaw.ai/releases/2026.12.9
  - https://docs.openclaw.ai/concepts/compaction
  - https://www.surfercloud.com/blog/openclaw-multi-agent-separate-gateways
publish: true
repo: https://github.com/openclaw/openclaw
license: MIT
stars: 396132
verdict: 本地自托管个人助手网关的标杆；不要把它当成团队云或 agent 电脑来选
---

# OpenClaw

[OpenClaw](https://github.com/openclaw/openclaw) 是本地优先的开源个人 AI 助手。自己运行 Gateway，把它接到已经在用的聊天渠道，并连接浏览器、文件和工具；模型可以换成不同的云模型或本地模型。官网是 [openclaw.ai](https://openclaw.ai)。

许可证是 MIT。星标 396,132，统计截至 2026-12-13（太平洋时间），仓库当天仍有推送。这个星标量说明它是当前开源个人助手里的事实底座之一，但不等于「什么场景都该用它」。

## 开源范围

主仓库按自托管网关来开源，官方路线强调自己运行、而不是再提供一套多租户托管云。一个 Gateway 上可以建多个 agent，各自指定工作区，用来隔离不同任务。需要注意：技能目录、配对名单等仍可能是全局的，工作区默认也不是硬沙箱，绝对路径仍可能摸到别的目录，除非打开更严的隔离。

## 2026 年 12 月的版本

- **v2026.12.1**（官方写明 3,184 个 PR、180 位贡献者）：Code Mode 把多步操作合并执行，审批和权限照旧；Tool Search 按需查找工具说明，不再每条消息加载所有已连应用的说明；Templates 把 agent 的指令、skill、插件和定时任务打包分享，不含聊天、记忆和凭证。
- **v2026.12.4**：共享聊天重启恢复时，如果没有记录原请求者，且已有别人加入，中断的工作不再沿用会话所有者的权限；agent 可以在配对设备或云端 worker 上按指定分支、标签或提交起仓库任务；定时任务按调用者权限运行，只读对话里排的自动化保持只读。
- **v2026.12.6-beta.1**（预发布）：可以邀请他人进入单个 session，分只读、可建议、可发送三档，受角色上限约束，在控制台或 iPhone 上管理。多人共用同一个 agent 会话开始进入主流开源实现，见 [[AI-Native组织对照]]。
- **v2026.12.6**（正式版，官方写明 3,422 个 PR、217 位贡献者）：长期记忆加了「不可信」标记。按官方记忆文档，某些来源（例如联网搜索、本地 MCP 结果、插件声明为来自网络的工具结果）之后写进 MEMORY.md、USER.md 的内容会被记为不可信，不进自动上下文；用户在控制台或编辑器里实际改过内容（保存相同内容不算）才视为人工审核、重新放行，每日记忆文件仍排除在外。这是把「提示注入经记忆持久化」当成数据流问题处理，而不是只靠模型自觉，和 [[Learned-Behavior-Ambient-Authority]] 的按来源过滤思路一致。同版还允许多个 agent 通过可选设置共用一份 USER.md。
- **2026-12-06**：腾讯在深圳 ClawCon 宣布加入 OpenClaw 基金会的捐赠方，官方称其有全职维护者，且上传到 ClawHub 的 skill 和插件会经腾讯的 AI-Infra-Guard 接入 ClawScan 扫描。仓库仍是 MIT。
- **2026-12-06，压缩（compaction）重写合入 main**（[PR #213437](https://github.com/openclaw/openclaw/pull/213437)，截至 2026-12-07 的 v2026.12.4 发布说明里还没有这一项）。PR 列出的旧问题：摘要写完后被截到 16,000 字符，而截掉的恰好是最新的决定和待办；约一半内容是代码贴进去的遥测、ID 片段和重复的用户消息；每次压缩都是对上一次摘要再摘要，按维护者回放真实会话，第一窗口里的事实经过三次压缩后只有约 17% 还答得出；另有多条互相竞争的压缩路径。新做法：统一成固定九节的结构化检查点，保留当前目标、待办、决定、约束和精确标识符；被压缩部分里用户自己的消息原文保留；检查点末尾告诉 agent 去会话历史里查漏掉的细节；摘要写完不再截断，超预算就重生成一次，保不住时标记质量降级。代价是每次压缩约多 15 秒。启示：长期在线的 agent 里，压缩是记忆系统的隐性一环，「摘要的摘要」会让损失越滚越大，见 [[长时间运行Agent的可靠性]]。
- **v2026.12.9**：上面的压缩重写正式发布。内置会话压缩改为就地更新一份九段式任务状态检查点，按[官方文档](https://docs.openclaw.ai/concepts/compaction)，栏位包括目标、待处理请求（逐条引用原消息）、进行中、下一步、已完成、决定、约束（附来源）、精确标识（路径、命令、URL、ID、报错等逐字复制）和未核实（没人核对过的说法和结果）；没有内容的栏位写「(none)」，不删栏位。检查点带有限长度的原文引用和指向会话历史的指针，需要细节时用历史工具回查。官方也写明模型写的状态只是尽力而为，取决于保留的历史和允许的工具；保不住细节时会在聊天、`/compact` 回复和 `/status` 里提示「降级」。旧的压缩配置项、服务商侧压缩参数和插件压缩导出被移除，升级要跑 `openclaw doctor --fix` 迁移，自己维护压缩插件的要看迁移说明。启示：长任务 agent 的压缩正在从自由摘要转向「固定栏位 + 原文回查」，自建 agent 可以直接借鉴这几个栏位，尤其是「精确标识」和「未核实」，见 [[事件日志即记忆]]。

## 单机多 Agent 隔离边界：Persona 不等于 Sandbox

在单个 OpenClaw Gateway 配置里加第二个 agent，只做到了工作区、模型、权限配置和渠道绑定上的路由与人设隔离，**不是安全隔离**：所有 agent 共享同一个 Node.js 进程、同一个操作系统用户、同一份含 API key 的环境变量和同一个 WebUI 控制面端口（默认 18789）。仅给目录设 `chmod 700` 挡不住同 OS 用户下的越权访问。实操分界线：只区分工作流/人设用单 Gateway；只要两个负载互不信任（如对外公开群聊与私人凭证），必须拆成独立 OS 用户、独立配置目录、独立 systemd 单元和独立监听端口（[参考说明](https://www.surfercloud.com/blog/openclaw-multi-agent-separate-gateways)）。详见 [[Agent安全分层]]。

## 和相邻项目的差别

- 对照 [[Memoh]]：OpenClaw 是网关和渠道，不是给每个 agent 一台带桌面的电脑。
- 对照 [[Lody]]：Lody 聚焦共享编码会话；OpenClaw 聚焦个人或小团队把助手接到日常聊天里。
- 对照 [[Buzz]]：Buzz 是人和 agent 同处的团队房间；OpenClaw 可以被接进这类房间，但本身不是房间产品。

实践和版本追踪适合另外写成趋势稿，不必全部堆在项目卡里。品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
