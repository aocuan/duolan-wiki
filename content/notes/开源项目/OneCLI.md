---
title: OneCLI
type: 项目卡
tags:
  - 开源项目
  - 凭证
  - 权限
date: 2026-12-06
updated: 2027-01-01
status: seedling
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/onecli/onecli
  - https://github.com/onecli/onecli/releases/tag/v3.0.0
  - https://github.com/onecli/onecli/releases/tag/v3.1.0
  - https://github.com/onecli/onecli/releases/tag/v3.2.0
  - https://github.com/onecli/onecli/pull/670
  - https://github.com/onecli/onecli/releases/tag/v3.3.0
  - https://github.com/onecli/onecli/releases/tag/v3.3.1
  - https://github.com/onecli/onecli/releases/tag/v3.4.0
  - https://github.com/onecli/onecli/releases/tag/v3.6.0
  - https://github.com/onecli/onecli/pull/710
  - https://github.com/onecli/onecli/pull/722
publish: true
repo: https://github.com/onecli/onecli
license: Apache-2.0
stars: 3761
verdict: 把 agent 用的密钥放进保险库、再按条目设审批的开源网关；3.0 起全仓库 Apache-2.0，3.2 起 agent 不再是长期凭据，而是只含少数服务、到期自动结束的限时会话；3.3 又撤掉了运行中申请扩权的访问请求
---

# OneCLI

[OneCLI](https://github.com/onecli/onecli) 自称是「agent 所用密钥的开源保险库」。agent 的 API key、模型 key 和已连接应用放进 vault，网关检查每次调用并附上密钥，agent 本身拿不到明文。许可证 Apache-2.0，星标 3,761（截至 2027-01-01）。

## 3.0 的变化（2026-12-02）

- 用 **vault** 取代原来的 workspace 和按 agent 授权：同一个 vault 上的 agent 共享权限，每个 agent 有自己的凭证。
- 每个条目可设 Always allow、Needs approval 或 Never；组织层还可以设规则：拦截、要求审批或限速。
- 新增有文档的 `/v2` API。
- **全仓库 Apache-2.0**，贡献按同一许可，不再要求签 CLA。
- 这是破坏性升级：旧凭证失效，官方要求先做可恢复的数据库快照、固定版本部署、手动执行 vault 数据迁移，并重新生成 API key、重新连接 agent；原先托管的 agent 运行类接口（定时任务、渠道、webhook 等）也从 `/v1` 移除。

3.1.0（2026-12-04）只是跟进：vault 图片、给 agent 读的 `auth.md`、Activity 里的请求详情，没有再改授权模型。

## 3.2 的变化（2026-12-10）：限时 agent 会话

[3.2.0](https://github.com/onecli/onecli/releases/tag/v3.2.0)（[PR #670](https://github.com/onecli/onecli/pull/670)）取消了「agent」这个长期存在、自带凭据的对象：

- vault 里的条目改叫 **service**（API key、模型 key、已连接的应用或数据库），每个工具仍可设为 Always allow、Needs approval 或 Never。
- **agent session** 取代原来的 agent、它的凭证和连接 token：一个会话只包含从某个 vault 里挑出的几个 service，并有截止时间。经 API 和 SDK 创建默认 1 小时，经面板创建默认 7 天，可设 5 分钟到 90 天，也可以随时手动结束。
- **access request**：运行中的会话想多用一个 service 或延长时间，要发请求，由人批准或拒绝。人在回路从「单次工具审批」扩展到了权限范围和时长本身。
- **identity 和 auth key**：CI 和服务器用 vault 的 identity 下的 auth key 开会话；本机 `onecli login` 之后，用 `onecli run` 启动 agent，命令退出时会话结束。
- **网关**：会话被结束、暂停或超时后，立刻拒绝新请求，并关掉已打开的流、隧道、WebSocket 和数据库连接。网关的每一跳 TLS 默认提供后量子混合密钥交换 X25519MLKEM768。
- 自托管升级：迁移不可回滚，升级前要备份数据库；原有 agent 会变成同 id、同 token 的会话，运行中的 agent 不会断；个人 vault 变成以其主人命名的普通 vault；只有 `use` 权限的管理 key 会被吊销；移除的接口返回 404，要配套 CLI 3.12.0、Node SDK 4.4.0、Python SDK 0.4.0 或更新版本。

## 3.3–3.4 的跟进（2026-12-11 至 12-13）

3.2.0 之后三天内连发 3.3.0、3.3.1、3.4.0，授权模型还在快速调整：

- [3.3.0](https://github.com/onecli/onecli/releases/tag/v3.3.0)（2026-12-11）：新增设备和机器，以及 vault 的 Access 页面，同时**移除了 3.2.0 刚引入的 access request**。会话运行中向人申请扩权的路径被撤掉，权限更偏向开会话时一次定好。
- [3.3.1](https://github.com/onecli/onecli/releases/tag/v3.3.1)（2026-12-12）：吊销未被认领的登录，按范围隔离机器游标，完成设备功能的上线。
- [3.4.0](https://github.com/onecli/onecli/releases/tag/v3.4.0)（2026-12-13）：去掉「近期登录」检查；拒绝 `BETTER_AUTH_SECRETS`，只用 `AUTH_SECRET` 登录；网关 CORS 只放行面板来源；自动刷新过期的 GitHub 用户 token；better-auth 升到 1.7.30，清掉它的 4 个安全公告；更早的数据库会经由 3.1.0 的迁移升级上来。

## 3.6 的变化（2026-12-31）：审批不再卡住连接，聊天应用经 MCP 接入

[3.6.0](https://github.com/onecli/onecli/releases/tag/v3.6.0)（[PR #710](https://github.com/onecli/onecli/pull/710)、[PR #722](https://github.com/onecli/onecli/pull/722)）有两处值得记下：

- **异步审批**：需要人批准的调用，网关先把请求留下，立刻返回 `403 approval_pending` 和批准链接；人批准后由网关代发一次，agent 事后查询审批结果或重发同一请求拿到答复。人也可以批准整条命令（`onecli exec`），此后 15 分钟内对同一会话、同一服务放行一次运行。存不下的调用（模型调用、超过 1 MiB 的请求体）如果不是来自某条命令，仍在连接上等待，最长 3 分钟。
- **聊天应用经远程 MCP 接入 vault**：ChatGPT、Claude、Claude Code、Codex、VS Code 等可以把 OneCLI 当远程 MCP 服务接入某个 vault。应用拿到的是该 vault 的 agent 会话而不是密钥，登录用 OAuth 2.1 + PKCE，不需要客户端密钥；组织管理员在设置里逐个开关应用，关掉即结束其会话。
- 一个 vault 可以放同一应用的多个账号。批准只对当时那个账号有效：应用重新连接或密钥换值后，等待中的调用、已批准的命令都要重新批。
- 升级注意：通过 Agent Access listener 连接的 Bitwarden 需要改用 Secrets Manager 访问令牌重新连接。

这是把人在回路从「同步阻塞等人」改成「异步排队、批完再执行」，更适合多个 agent 并行、人隔一阵统一审批。

## 判断

和 [[Personal-Agent品类对照]] 里「凭证不进模型」的趋势一致：密钥由中间层持有，模型只发起调用，审批按条目而不是按整个 agent。3.2 又往前一步，给 agent 发凭据的范式变成「最小权限、自动过期」，可以作为同类工具的参考设计；但 3.3 随即撤掉了「扩权要人批」这一环，说明运行中审批扩权怎么做还没定型。3.6 的方向是组织级审批、审计加多客户端接入：审批异步化，同一 vault 可以同时给 CLI agent 和聊天应用用。跟踪这类网关要以最新版本为准，不能只看某一版的说明。自部署时要把「升级前能否回滚」当作一项成本：3.0 和 3.2 连续两次破坏性迁移。

相关：[[AI-Native组织对照]]、[[输出权限继承]]。入口：[[indexes/开源项目]]。
