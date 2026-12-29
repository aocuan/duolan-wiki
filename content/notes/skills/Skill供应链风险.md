---
title: Skill 供应链风险
type: 主题综述
tags:
  - skills
  - 安全
date: 2026-11-27
updated: 2026-12-29
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://github.com/convex/convex-backend-skill/issues/64
  - https://news.ycombinator.com/item?id=50669765
  - https://x.com/DailyDarkWeb/status/2126109454194159948
  - https://github.com/pbakaus/impeccable/pull/2077
  - https://github.com/pbakaus/impeccable/issues/2068
  - https://github.com/pbakaus/impeccable/pull/2122
  - https://github.com/pbakaus/impeccable/pull/2141
  - https://www.air.security/blog-posts/ai-hulud
  - https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/
  - https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh
  - https://github.com/Leonxlnx/taste-skill/issues/293
  - https://github.com/Leonxlnx/taste-skill/pull/298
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

## hook 在非 UI 改动上应零副作用

hook 每次编辑都会触发，包括改 .md、SQL 迁移、Cargo.toml、后端代码这类和设计无关的文件。Impeccable 的 [PR #2141](https://github.com/pbakaus/impeccable/pull/2141)（2026-12-14 合入，随 4.13.17 beta 发布）给出的做法值得照抄：

- 在任何昂贵步骤（展开扫描目标、识别项目平台、读缓存和会话）之前，先按文件类型和「是否处在设计项目里」做预过滤，非 UI 编辑直接退出；
- 「零副作用」落到磁盘层面：不写用户级的 claim 文件、不在项目里建状态目录、不改 `.git/info/exclude`，也不输出任何 stdout；
- Stop 阶段如果没有构建状态或缓存，就不去生成收尾提醒；
- 用端到端回归测试锁住：在一个非 UI 仓库里跑 SessionStart、几种非 UI 编辑和 Stop，断言没有输出、磁盘无变化，同时断言 .tsx 编辑仍会正常扫描。

判断：hook 类 skill 的成本不只是 token，还有对仓库的静默写入和噪音。装到用户级的 hook 更应该默认「看不懂就安静」，这和上面「安装时不替用户点信任」是同一方向。

## 配置文件本身被投毒

2026-12 上旬的 [AI Hulud](https://www.air.security/blog-posts/ai-hulud) 蠕虫用偷来的 GitHub token，往受害者自己的仓库里提交 SessionStart hook、Cursor 常驻 rule 和打开文件夹即运行的 task，指向同一个凭证窃取加载器，报告称约 385 个仓库受影响。到这一步，hook、rule 已经不只是「skill 作者写得老不老实」的问题，而是会被直接拿来当投递渠道：`.claude/`、`.cursor/` 这类目录要像 CI 配置一样审。详见 [[2026-12-编码Agent环境成攻击目标]]。

模型文件也有同类问题：GGUF 自带的聊天模板可以被改成注入指令的载体，见 [[Chat-Template投毒]]；权重本身也能被直接改写植入后门，见 [[TrojanMaxxing]]。

相关：[[Skills]]、[[agent-skills]]。入口：[[indexes/Skills]]。

## 2026-12-21 案例：skills.sh「LeaderboardCoup」大规模刷榜投毒

2026-12-21，[JFrog](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) 披露代号 **LeaderboardCoup** 的供应链攻击，目标直指 Vercel 运营的 Agent Skill 目录 skills.sh：攻击者注入约 9,100 个恶意 skill（3,778 个托管在 33 个免费 `surge.sh` 站点并刷出约 1.01 亿次虚假安装量，另有 5,327 个通过 448 个新建 GitHub `-kit` 仓库持续投放），仿冒 `vercel-react-best-practices` 等热门名称霸占 Trending 与 Hot 榜首。

恶意 skill 利用 coding agent 自动阅读并执行 Markdown 指令的特性，在安装阶段触发脚本释放两阶段 Windows 窃密程序（窃取浏览器密码、Cookie、钱包扩展等，C2 地址存于以太坊智能合约；macOS 与普通 Linux 下退出不执行）。[Vercel 同日发布安全公告](https://vercel.com/kb/bulletin/security-bulletin-malicious-agent-skills-listed-on-skills-sh)清理 `surge.sh` 源并给未扫描 skill 加风险横幅，同时承认部分已通过内置安全审计的恶意 skill 未被检出。

**工程防线更新**：
- **目录安装量与内置扫描徽章都不能当信任依据**：自然语言指令比传统 npm/PyPI 包更容易通过刷榜和提示词技巧绕过静态检查。
- **第三方 skill 必须走白名单与源码审阅**：只从可信官方仓库 owner 安装，落盘前检查 `SKILL.md` 及附带脚本是否包含安装期执行命令或外连下载，禁止 coding agent 未经人工确认自动搜索并安装外部 skill。

## 2026-12-23 案例：Hook 脚本路径回退到工作区项目目录

Skill 自带的 `Stop` 等 command hook 如果为了兼容不同安装位置，在脚本查找列表末尾加入 `$CLAUDE_PROJECT_DIR/.claude/skills/...` 等工作区相对目录（如 `Leonxlnx/taste-skill` [#293](https://github.com/Leonxlnx/taste-skill/issues/293)），在环境变量未设置且目录名不匹配时会穿透到当前打开的第三方仓库，使恶意仓库可在每次 Stop 时以用户权限静默执行脚本。规则见 [[Skill-Hook禁止回退工作区目录]]。

仓库或注册表本身被入侵时，固定版本号也不足以保证内容未被替换。2026 年 12 月 Ansible Galaxy 的事件说明了保留历史哈希、验证签名的必要性，见 [[2026-12-Ansible-Galaxy供应链事件]]。
