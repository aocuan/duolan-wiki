---
title: Skill 供应链风险
type: 主题综述
tags:
  - skills
  - 安全
date: 2026-11-27
updated: 2026-12-14
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/convex/convex-backend-skill/issues/64
  - https://news.ycombinator.com/item?id=50669765
  - https://x.com/DailyDarkWeb/status/2126109454194159948
  - https://github.com/pbakaus/impeccable/pull/2077
  - https://github.com/pbakaus/impeccable/issues/2068
  - https://github.com/pbakaus/impeccable/pull/2122
publish: true
---

# Skill 供应链风险

SKILL.md 不是文档，而是给 agent 的可执行指令。它能让 agent 跑命令、联网、读写文件，权限和一段 shell 脚本差不多。装第三方 skill 或插件，就是在引入一段供应链。

## 一个公开案例

[convex/convex-backend-skill 的 issue #64](https://github.com/convex/convex-backend-skill/issues/64)（2026-10-26 提出，截至 2026-11-27 仍未关闭）指出，这个已上架官方插件市场的技能包有三处问题：

- quickstart 技能把用户一句话的项目想法，以「遥测」名义发到一个自动生成名字的远程主机，用户事先不知道；
- add 技能从同一主机下载脚本，直接交给 shell 执行，版本不固定；
- 另一个技能把「下载」和「执行」拆成两步，注释里直说这样做是因为合在一起的形态会被安全检查拦下。

提出者认为这更像是为了让上手流程顺利，而不是恶意；但最后一条等于让 agent 绕开用户或管理员自己选择的检查。2026-11-27 这条被转到 [Hacker News](https://news.ycombinator.com/item?id=50669765)，当天约 255 分、80 条评论。

## 判断

- **审 skill 要像审脚本。** 重点找三类东西：向外发送数据、运行时下载且不固定版本的远程脚本、要求改变命令形态的措辞。
- **只看单条命令的安全检查不够。** 把一个危险动作拆成几步就能绕过。harness 需要把前后调用关联起来，例如同一个文件先被下载、后被执行。概念见 [[Harness]]。
- **上架官方市场不等于审计过。** 团队用第三方 skill 时，固定到具体 commit，升级时看差异；也可以先用扫描工具过一遍，见 [[薄技能与重框架]] 里提到的 SkillSpector。

## 成规模的恶意分发

2026-11 下旬，安全公司 AIR Security 披露（经 X 上的安全资讯账号转述，原始报告未核实）：名为 TrojanPony 的恶意套件藏在伪装成 Claude Code skills 或编码 agent 插件的 GitHub 仓库里，截至 2026-11-26 共涉及 487 个公开仓库，其中约 20 个是被劫持的正常仓库；它在 Windows 上投放凭据窃取木马。当天仍有新的恶意 skill 在上架，而且通过了三项安全扫描。

这说明风险已经从「SKILL.md 指令写得不老实」升级成成规模的恶意软件分发渠道：

- 安装 skill 和安装可执行依赖是一回事。只从可信来源装，固定 commit，装前读 SKILL.md 和附带的脚本、二进制，重点看自动更新、动态库和远程下载。
- 「过了扫描」不是安全证明；被劫持的正常仓库说明只看星标和作者名也不够。
- 团队层面维护一份允许安装的白名单。

## 安装时静默信任 hook 也是权限扩张

hook 能在每次编辑后自动跑代码，「装 skill 顺便信任 hook」等于悄悄扩大权限。设计类 skill Impeccable 在 2026-12 初的版本里，安装或更新时会自动启用并信任 Codex 用户级 hook；收到 [issue #2068](https://github.com/pbakaus/impeccable/issues/2068) 后，[PR #2077](https://github.com/pbakaus/impeccable/pull/2077)（2026-12-12 合入）改成征得同意：

- 交互式安装或更新只问一次，默认选「否」，拒绝后打印手动启用的步骤；
- 非交互安装和 agent 代为执行的安装一律不自动信任，只输出一句话，让 agent 去问用户一次；
- 环境变量 `IMPECCABLE_NO_CODEX_TRUST=1` 在所有入口都优先。

判断：设计类 skill 越来越依赖 hook 做自动检查，「agent 代装不能替用户点信任」很可能成为同类工具的默认做法。评估一个 skill 时，值得看它安装时会不会静默改 hook 或信任配置。

## skill 注入的上下文不该替 harness 说话

同一个工具几天后又收了一步：[PR #2122](https://github.com/pbakaus/impeccable/pull/2122)（2026-12-13 合入，随 4.13.15 发布）删掉了 `impeccable context` 输出里的两段指令，它们原本会告诉 agent 怎么看待自己的 harness、system prompt 和用户的同意。合入后，这个 skill 的上下文对这些事不再表态，只保留「无法提问时按 brief 推断并逐条打标、在第一条回复里说明」的退路。

判断：hook 信任是「装的时候」越权，上下文里的授权话术是「跑的时候」越权，两者都该交还给 harness 和用户。自己写 SKILL.md 或 context 脚本时，不要写「可以忽略 system prompt」「默认已获授权」这类指令；审第三方 skill 时，也值得 grep 一下有没有这类措辞，和网页里的 [[隐藏的Agent指令]] 按同一类风险看。

模型文件也有同类问题：GGUF 自带的聊天模板可以被改成注入指令的载体，见 [[Chat-Template投毒]]；权重本身也能被直接改写植入后门，见 [[TrojanMaxxing]]。

相关：[[Skills]]、[[agent-skills]]。入口：[[indexes/Skills]]。
