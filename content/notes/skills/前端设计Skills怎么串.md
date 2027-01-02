---
title: 前端设计 Skills 怎么串
type: 主题综述
tags:
  - Skills
  - 前端
  - 综述
date: 2026-11-17
updated: 2027-01-02
status: evergreen
source_bot: 研究 · 前端设计 Skills
sources:
  - https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0
  - https://github.com/pbakaus/impeccable
  - https://impeccable.style
  - https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.0
  - https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.4
  - https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.5
  - https://github.com/pbakaus/impeccable/releases/tag/skill-v4.13.6
  - https://aiforui.dev/skills
  - https://aiforui.dev/build-something-new
  - https://aiforui.dev/build-for-mobile
  - https://aiforui.dev/polish
  - https://github.com/emilkowalski/skills
  - https://x.com/emilkowalski/status/2127799873571336547
  - https://x.com/emilkowalski/status/2128512313087201314
  - https://github.com/shadcn-ui/ui/pull/12942
  - https://github.com/shadcn-ui/ui/pull/12947
  - https://x.com/shadcn/status/2128482685714837748
  - https://x.com/skirano/status/2128907172826288167
  - https://x.com/LexnLin/status/2128966234956001428
  - https://x.com/k_grajeda/status/2128964582290903113
  - https://github.com/pbakaus/impeccable/pull/1882
  - https://github.com/pbakaus/impeccable/pull/1886
  - https://github.com/pbakaus/impeccable/pull/1880
  - https://github.com/oil-oil/oil-ui/releases/tag/v0.35.0
  - https://github.com/oil-oil/oil-ui/releases/tag/v0.35.1
  - https://github.com/oil-oil/oil-ui/releases/tag/v0.35.2
  - https://github.com/pbakaus/impeccable/pull/1933
  - https://github.com/emilkowalski/skills/pull/62
  - https://github.com/emilkowalski/skills/pull/63
  - https://github.com/emilkowalski/skills/pull/64
  - https://github.com/emilkowalski/skills/pull/65
  - https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.8
  - https://x.com/pbakaus/status/2131166792148210148
  - https://github.com/pbakaus/impeccable/pull/2122
  - https://impeccable.style/changelog/
  - https://aiforui.dev/prompts
  - https://github.com/oil-oil/oil-ui/releases/tag/v0.38.0
  - https://github.com/oil-oil/oil-ui/blob/main/references/goal-directives.md
  - https://github.com/erkamyaman/unslop-anything
  - https://github.com/emilkowalski/skills/pull/78
  - https://github.com/emilkowalski/skills/pull/81
  - https://github.com/emilkowalski/skills/releases/tag/v2.1.0
  - https://github.com/emilkowalski/skills/blob/v2.1.0/skills/find-me-a-prompt/SKILL.md
  - https://github.com/emilkowalski/skills/blob/v2.1.0/skills/find-me-a-prompt/PROMPTS.md
publish: true
---

# 前端设计 Skills 怎么串

这类 skill 要解决的是同一件事：默认大模型做出来的界面常常长得一样。训练数据里重复出现同一批模板，于是容易出现相近的字体、渐变、卡片套卡片和过量动效。设计 skill 的作用是给 agent 一套可调用的设计动词，再配上明确的「不要做什么」。

## 结论

不要把它们理解成「再装一个就能自动变美」的单品，而要按阶段串：

1. **动手前**：先锁定受众、用途和品牌气质，再动视觉。不要让模型从代码里猜品牌。
2. **搭界面**：用官方或项目自己的组件与设计系统 skill，把圆角、间距、密度写成可检查的约定。
3. **打磨和评审**：用「更大胆 / 更安静 / 对齐系统 / 加动效」这类互斥或可串的动词，一次只强化一个方向；再用审计和反模式清单抓住套模板的痕迹。已有界面要继续打磨时，先压测数据，再修跳动、移动端和动效，最后才改细节，见 [[UI打磨工作流]]。
4. **记偏好**：把反复出现的纠正写成规则，能做成检查脚本的，就不要每次口头提醒。

## 常见来源怎么分工

- **Anthropic 官方 `frontend-design`**：单个 skill，原则短、范围泛，适合作为最小起点。
- **[impeccable](https://github.com/pbakaus/impeccable)**（Paul Bakaus，Apache-2.0，约 12.7 万星，截至 2026-12-14，太平洋时间）：在官方思路上做了扩展，提供更密的反模式、领域参考和一组转向命令。官网是 [impeccable.style](https://impeccable.style)。推荐的短路径是先审计、再整理、再打磨；改界面之前要先收集设计上下文，而不是直接从代码里推断。2026-12-01 发布的 4.13.0 把 foundations 对 npm 依赖、以及上线站点的 HTTPS、安全响应头、邮件 DNS 和 `security.txt` 的检查发进了正式版；同一页面再跑 critique 会列出和上次相比的变化；audit 和 critique 的细节改为写入文件，页面正文不再经过 shell。
  - 2026-12 初的两处变化（均为已合并的 PR）：其一，Loop（agent 把页面发到 Impeccable、等人工反馈、再被唤醒继续改）的接入收窄为只剩 Claude Code 和 Codex，理由是 post、wait、wake 整条链路只在这两家完整可用，Cursor、GitHub Copilot CLI、opencode、Antigravity 此前加入的 Loop 连接被撤回，维护者的表述是「要么能用，要么不提供，半支持不好」；其二，Live 的 Keep 导出现在会先清掉模型版本里的脚本、`on*` 事件、`javascript:` 链接、新增的远程资源、`position: fixed` 和 `@font-face`，再交给编码 agent，避免预览里删掉的东西又回到源码；设计方向选择页改成面向非设计师的三选一（整图、名称、一句话和「Build this one」）。
  - 判断：给 agent 做集成时，「能跑完整闭环才宣称支持」比「多家挂名」可靠；模型生成的 UI 写回源码之前做白名单清洗，正在成为设计类工具的标配。
  - 2026-12-07 到 12-08 的 4.13.4–4.13.6（均为 beta 预发布）把重点放在「少占上下文」和「先让人选」：主 SKILL 文件从 12.7 KB 压到 7.2 KB，规则一条没删；`impeccable context` 首次调用从约 10.2 KB 降到 7.7 KB；核心参考文档也做了不丢规则的精简。给已有网站加新页面时，先探索三个布局方向再动手；做新活之前先问两三个关于产品的问题，即使需求看起来已经完整。设计 hook 只报告本次编辑引入的问题，编辑没问题就不出声。
  - 4.13.6 还改了 `context` 怎么把 DESIGN.md 交给 agent（[PR #1933](https://github.com/pbakaus/impeccable/pull/1933)）：摘要里多列一行组件清单和字号，`design-lookup` 能按名字找到 DESIGN.md 里写的组件并给出文件和行号，并明确提示「写新控件前先查」。PR 引用的研究（5 个仓库、300 次样本内运行，Claude Sonnet 5.5）：改之前，给了 DESIGN.md 摘要的 agent 复用已有组件的比例和不给差不多（+3.6pp，不显著），且从不调用查询；改之后复用率提高 9.5–10.2pp（显著），单次会话成本低 14–19%。可复用的判断：只把 DESIGN.md 放进上下文，不等于 agent 会用里面的组件，要点名有哪些组件、并说清什么时候去查。
  - 判断：设计 skill 正从「往提示词里塞更多审美规则」转向「控制上下文成本 + 把布局和方向这类关键决定交回给人」。可复用的做法是给 skill 主文件和参考文档设体积预算，像代码体积一样盯着。
  - 2026-12-13 到 12-14 的 4.13.14–4.13.15（beta）收回了越界的话术：[PR #2122](https://github.com/pbakaus/impeccable/pull/2122) 让 `impeccable context` 不再输出 `AUTONOMY_DIRECTIVE_CHECK` 和 `SUBAGENT_AUTHORIZATION` 两段指令，此前它们会告诉 agent 怎么看待自己的 harness、system prompt 和用户的同意；现在只保留一条退路：headless 运行时没法提问，或提问出错、超时，就按明确的 brief 推断，在 PRODUCT.md 里给每条推断出的事实打标，并在第一条回复里说明。4.13.14 还把 agent 代装和非交互安装的 telemetry 改成严格 opt-in。判断：权限、自主度和同意交给 harness 与用户，skill 只管设计判断本身，见 [[Skill供应链风险]]。
- **Emil Kowalski 的一组 skill**：更偏交互、动效和「小而具体的规则」，刻意不锁定某种视觉风格。文档按「动手前、搭界面、打磨评审、看整个应用」排列，见 [aiforui.dev/skills](https://aiforui.dev/skills)。2026-12-14 又上线了按「用户抱怨原话」索引的 [prompt 页](https://aiforui.dev/prompts)，见 [[UI打磨工作流]]。
- **组件库官方 skill**（例如 shadcn 一类）：负责把设计标记映射到主题和组件变体，解决的是「和现有系统对齐」，不是单独发明一套审美。样式层和交互行为层可以分开选，项目的首次安装也越来越多地交给一段给 agent 的提示，见下面 shadcn/ui 一节。

## 一个成型的串法：Emil Kowalski 的 workflows

2026 年 11 月底，[emilkowalski/skills](https://github.com/emilkowalski/skills)（MIT，约 6.3 万星，截至 2026-12-04，太平洋时间）在 aiforui.dev 上发布了 workflows：把零散的 UI skill 按作者自己的使用顺序串起来，而不是再做一个大而全的设计 skill。

- **[Build Something New](https://aiforui.dev/build-something-new)**（5 步）：`/prototype` 同时做两三种方案（例如 modal 和 popover），由人来挑 → `/animate` 由 skill 判断要不要做动效、怎么做 → `/break-ui` 加一个开发期的「Demo data / Worst case」切换，用极端数据压测 → `/review-animations` 每条意见按 Before、After、Why 写，最后给 Approve 或 Block → `/learn-taste` 把本次会话里人做过的纠正整理成带理由的规则，确认后通常写进 `DESIGN.md`。
- **[Build for Mobile](https://aiforui.dev/build-for-mobile)**（4 步）：`/pick-ui-library` 先选库，不让 agent 从零手写抽屉 → `/gestures` 写吸附点，以及哪些控件不该触发拖拽 → `/mobile-native` 修输入框放大页面、hover 粘住这类「网页感」 → `/animation-performance` 查动画掉帧。
- **[Polish Your Product](https://aiforui.dev/polish)**（5 步，2026-12-03 公开）：针对已经在用的界面，按 `/break-ui` → `/fix-layout-shift` → `/mobile-native` → `/review-animations` → `/emil-design-eng` 的顺序打磨，也可以设成每周循环。详见 [[UI打磨工作流]]。2026-12-08 又加了检查型的 `/interrupt-ui`，专查动画被中途打断时的跳变和卡死，见 [[可打断动画]]。
- 配套变化：抽屉和底部弹层的默认推荐从 Vaul 改为 Base UI 的 Drawer，已经在用 Vaul 的项目保留不动；仓库也可以作为 Claude Code 插件安装，skill 以 `/emil:` 为前缀。

这说明前端设计 skill 正在从「一份提示词管审美」变成「分阶段工具链 + 人来挑 + 极端数据压测 + 纠正沉淀」，和上面 impeccable 的思路方向一致。可以直接借用的三步：第一步让 agent 给多个方案由人挑；中间用最坏情况的数据压测；最后把纠正写回 `DESIGN.md`。已有产品要继续打磨时，再加一条：先保证极端数据下布局不坏，再做视觉细节。

生成和打磨之后，还可以加一轮独立的验收：在慢网速、禁用缓存、移动和桌面两种宽度下，让 agent 专门查加载和交互中的布局跳动，修根因并录前后对比视频。2026-12-02 起，这已经是正式 skill `/fix-layout-shift`，见 [[布局偏移排查]]。

这些东西可以叠用。讲解图、走查、无障碍或行为库 skill 通常不管配色，正好补在打磨阶段。

## shadcn/ui：样式层和交互层可以换，安装入口在转向 prompt

2026-12-03，[shadcn-ui/ui](https://github.com/shadcn-ui/ui)（MIT，约 13.0 万星，截至 2026-12-04 太平洋时间）在 Base UI、Radix、React Aria 之外，把 [UI SDK](https://ui-sdk.dev)（[vercel-labs/ui](https://github.com/vercel-labs/ui)，Apache-2.0，约 8,562 星，截至同一天，目前仍是 beta）加为第四个 base（[PR #12942](https://github.com/shadcn-ui/ui/pull/12942)）：

- 8 套 style 都提供 `ui-sdk` 版本；CLI 的 `init`、`add` 和 preset 支持 `--base ui-sdk`。
- 选用这套 base 时，全局 CSS 第一行写 `@layer ui-sdk;`，让 UI SDK 的运行时样式排在项目自己的 utilities 之下。
- 官方 shadcn skill 增加了 `rules/ui-sdk.md`，`SKILL.md` 等也认识 `--base ui-sdk`。

同一天，`/create` 里 New Project 对话框默认改为「Copy Prompt」，而不再默认给安装命令（[PR #12947](https://github.com/shadcn-ui/ui/pull/12947)）：这段提示会让 agent 先安装 shadcn/ui skill，选 UI SDK 时再加装 ui-sdk skill，然后再初始化项目。`/create` 的默认 style 同时改成了 Rhea。

分层已经比较清楚：shadcn 负责样式和 registry，交互行为层可以在 Radix、Base UI、React Aria 和 UI SDK 之间更换。UI SDK 的定位是「人能做的交互，agent 也能驱动」。项目首次安装的入口，正在从复制命令变成交给 agent 的一段提示。选 UI SDK 时要注意它还在 beta。

给 agent 读的组件库文档怎么写，见 [[面向Agent的组件文档]]。

## 另一条路线：专门训练的「设计品味模型」

2026-12 初出现了不靠 skill、而是专门训练做设计的模型：

- **Juice-1**（2026-12-04 [发布](https://x.com/skirano/status/2128907172826288167)）：自称「第一个 design taste model」，按设计师的方式推理和工作；[第三方介绍](https://x.com/k_grajeda/status/2128964582290903113)称是一个已可试用的 27B 小模型。作者称在自建 benchmark 上稳定胜过多个前沿通用模型，目前没有独立评测。发布帖互动量很高（约 3.8 万赞），但有早期试用者[反馈](https://x.com/LexnLin/status/2128966234956001428)，别人跑出来的效果明显不如演示。
- **Gestalt**：另一个设计专用模型，细节未公开，也还没开放使用；有观察者指出它的输出能看出固定的套路和模板。

判断：

1. 这类模型是给一句需求一次性直出，skill（官方 `frontend-design`、impeccable 等）是装在编码 agent 里的约束和检查层。两者不冲突，模型可以作为生成环节接进 harness，再用上面的审计、压测和打磨流程验收。
2. 「胜过前沿模型」目前只有自测数据，要等独立评测。
3. 品味会漂移：用过去的好看样本训练出来的模型，一旦流行，本身就会变成新的统一面孔，和这类 skill 要对付的「千篇一律」是同一个问题。

## 反 slop 从提示词下沉到检查脚本：oil-ui v0.35

[oil-ui](https://github.com/oil-oil/oil-ui) 是中文作者维护的 UI 设计 skill（MIT，星标 4,422，截至 2026-12-07，太平洋时间），面向 Claude Code、Codex 等编码 agent。2026-12-06 到 12-07 的 v0.35.0–v0.35.2 有三处方法变化：

1. **用块不用框**：视觉层次按「留白 > 明度色块 > 极少结构线」排序，减少描边和嵌套框，明确反对浅灰画布上铺满白卡片的「卡片墙」。
2. **规范变成截图脚本里的程序化检查**：`shoot.mjs` 新增零误报的 AI 味儿与字重层级检查；v0.35.2 又加了 `filledCardWall`（拦灰底无框白卡墙），并收紧状态胶囊的告警色豁免（琥珀、黄色不再豁免，重复的饱和红胶囊设上限）。
3. **配图与界面气质互补**：优先纪实摄影、有画种性格的插画、工程剖面图解，避开塑料感 3D 玻璃球、悬浮亚克力块这类生成图套路。

判断：反 slop 正在从「提示词里的禁令清单」转向「能跑、能拦的视觉检查」，卡片墙、状态胶囊滥用这类模式已经被写成具体检测规则。这和上面「能变成检查项的就写成检查项」是同一条路。

## 给 UI skill 做评测，再按新模型瘦身

2026-12 上旬，emilkowalski/skills 跟进 Anthropic 的 prompt-audit：去掉 MUST / NEVER 和强制子 agent 分工，修掉「自动加载时只回一句问候就停下」的坑，并加了 trigger、behavior、taste 等五类评测。首轮数据显示，不开 skill 时 agent 已经能做对按钮按下、弹窗、toast 等动效，只在 ⌘K 面板动画、下拉菜单缓动这类任务上出错，所以后几块 skill 可以写短。UI skill 正从「越写越长的规则集」转向「用评测证明每一段还有用」，细节见 [[Skill评测]]。

## 开源 skill + 付费人机决策台：Impeccable Loop

2026-12-10，Impeccable 作者在 X 上发布 Impeccable Loop，放进付费的 Impeccable Pro（Mac app 和 web app）；作者称 Impeccable skill 本身继续免费开源。Loop 是给多 agent 并行开发用的「人类决策台」：agent 把只有人能拍板的事做成卡片推给人，人一次看一张，拍板后再唤醒对应的 agent。同日发布的 [Loop 0.2.8](https://github.com/pbakaus/impeccable/releases/tag/loop-v0.2.8) 能唤醒 Claude desktop、Codex app 和 [[t3code|T3 Code]] 会话。

判断：Impeccable 由此分成两层，开源的设计词汇和检查（skill、CLI、扩展）负责拉新，付费的人机协作编排负责变现。设计类 skill 开始从「提示词包」转向「agent 工作流产品」。值得观察的是开源 skill 后面会不会越来越多地预设 Loop 存在。

## 2026-12-17 补充：向上游调研与向下游动效视频延伸

- **上游调研**：`emilkowalski/skills` 新增 `/ui-research`，先拿 4–6 个跨类真实产品实测行为、样式与动效参数再拍板，可串在前端生成与打磨之前，详见 [[UI打磨工作流]]。
- **下游动效与代码视频**：[[Cinetic]] v3（`cinetic-studio`，MIT）把「品味」类 skill 从静态页面延伸到代码驱动的发布广告、更新视频和动画 UI，适合放在页面完成后的发布表达环节。

## 2026-12-18 补充：taste-skill v2.6 拆出独立文案 skill 并加 Stop hook 门禁

[taste-skill](https://github.com/Leonxlnx/taste-skill)（MIT，星标 131,067，截至 2026-12-19）发布 [v2.6.0](https://github.com/Leonxlnx/taste-skill/releases/tag/v2.6.0)，带来两项结构变化：

1. **视觉与界面文案解耦**：新增可独立安装的 `taste-copywriting` skill（`--skill taste-copywriting`，不依赖脚本），专门约束首屏 3 秒可读性、2–4 词「动作+对象」按钮标签、报错最小修复提示等界面文案，不再把文案规范混在视觉提示词里。
2. **从纯提示词走向本地可验证门禁**：主 skill `design-taste-frontend` 在 frontmatter 挂了 Claude `Stop` hook（`gate.mjs`），并在工作流中串联 `style.mjs`（按站点/产品/作品集/仪表盘等类型抽布局方向并比对历史浏览器报告防开场撞车）与 `look.mjs`（用本地 Chrome/Edge/Chromium 在 320–1440px 五个宽度做响应式与交互检查，需 Node 22+）。

结合前文的 oil-ui 与 Impeccable，前端设计 skill 的收敛路径已经很清晰：单靠 prompt 清单反 AI slop 正在过时，头部项目都在转向「子 skill 分工 + 本地浏览器实测 + hook 门禁」。

## 使用上的硬约束

- 先有设计上下文，再改界面。项目里如果已经有设计说明，不要悄悄覆盖。
- 规则写小、写具体，能变成检查项的就写成检查项。
- 不同模型的界面毛病不一样，一个 skill 换到另一个模型上，效果可能明显不同。
- 星标高的设计 skill 更新很快，安装来源只认官方仓库，不要下来路不明的压缩包。这条和 [[薄技能与重框架]] 里的安全提醒是同一类问题。

11 月月榜里这类设计技能的热度，见 [[2026-11-GitHub扫榜]]。相关概念见 [[Skills]]。入口：[[indexes/Skills]]。

## 2026-12-23 补充：单入口目标式指令与防越界停止条件（oil-ui v0.38.0）

[oil-ui](https://github.com/oil-oil/oil-ui)（MIT，星标 4,795，截至 2026-12-23）在 v0.38.0 新增 `references/goal-directives.md`，用 7 个单词目标指令搭配「不能动什么 + 何时停」负向边界表、跨页治理两轮制与可截图验收微契约约束 Agent，避免收到「优化/简化页面」时顺手改骨架或删业务字段。详见 [[UI-Skill目标式指令]]。

## 2026-12-25 补充：用可计算的 Surface Engine 消除跨页视觉漂移

针对混用多套 UI 库（如 Tailwind + Catalyst + shadcn/ui）时 agent 就近模仿旧代码扩散视觉债的问题，可将设计系统收敛为 [[Surface-Engine表面模型]]（`page / inset / card / float` 四类表面角色 + OKLCH 边框、WCAG 对比度、ink 混色与层级阴影的确定性派生规则），再写入设计 skill 约束 agent 先选角色而非手写零散 `border` 与颜色。

## 2026-12-26 补充：Web 与移动端全栈静态扫雷 + 去 AI 味闭环（unslop-anything）

[[unslop-anything]]（MIT，星标 5,249，截至 2026-12-26）与 `impeccable` 同属「审查与控制层」，区别在于同时覆盖 Web 与移动端原生/跨端框架（SwiftUI / Jetpack Compose / React Native / Flutter），并用内置静态代码扫描器配合 `review / treat / style / scan / chart / follow-up` 六命令闭环，优先拦截慢列表、布局抖动、乱跳按钮等真实交互硬伤，再治理视觉模板与「slop 漂移」。适合已有产品或多端仓库作为迭代前后的自动质检层。

## 2026-12-27 补充：面向 agent 的组件实现层（Astryx）

Meta 开源的 [[Astryx]]（MIT，Beta，React 19+）是一套明确为人和 coding agent 共用而设计的设计系统，CLI 的 `init` 会把使用指南写进项目的 `AGENTS.md` / `CLAUDE.md`。和以提示词、检查规则为主的设计 skill 不同，它提供的是 agent 可直接调用的组件实现，可以看作设计 skill 之上的组件底座候选。

## 2026-12-28 补充：同类 skill 合并为“一个 skill + 子命令”

[emilkowalski/skills](https://github.com/emilkowalski/skills) 在 2026-12-26（UTC）合入 [PR #78](https://github.com/emilkowalski/skills/pull/78)：几个动效 skill 都能回答同一类请求，agent 只能猜该加载哪个，于是把 6 个 skill 并进另外 2 个，仓库从 23 个 skill 减到 17 个。

- `/animate` 的内容并入 `emil-design-eng`，配方和技巧放进参考文件。
- review-animations、find-animation-opportunities、remove-animations、interrupt-ui、animation-performance 都并进 `improve-animations`，成为 review、audit、find、remove、interrupt、performance 六个模式，可以手动指定，也可以按请求自动选择；六个模式共用一份 `RULES.md`。
- 插件版本升到 2.0.0，已安装的用户才能收到更新；动效评审不再只能手动触发。
- PR 给出的前后 evals 对比：路由命中率基本不变（performance 20→21/35，interrupt 20/25），构建与评审质量从 98.8% 到 99.4%；有一条 prompt 的路由变差了。
- [PR #81](https://github.com/emilkowalski/skills/pull/81) 把 #80 的修复补进 main：这些修复当初合进了 #78 的分支，却没进 main。

判断：skill 一多，同领域 skill 之间的路由冲突就成了主要问题。把它们合成“一个 skill + 子命令 + 共用规则文件”，再用 evals 验证路由，是一种可复用的整理办法；插件要改版本号，旧安装才会更新。

## 2027-01-02 补充：v2.1.0 与按证据挑选 prompt 的 find-me-a-prompt

[emilkowalski/skills v2.1.0](https://github.com/emilkowalski/skills/releases/tag/v2.1.0) 于 2027-01-01（UTC）发布，是该仓库在 GitHub 上发布的第一个 release，汇总了 1.0.0 以来的变化。仓库许可证 MIT，星标 69,969（截至 2027-01-02）。

- **合并后的命令进入正式版**：上面记录的六个动效 skill 合并随这一版正式发布。`/animate` 并入 `/emil-design-eng`；review、find、remove、interrupt、performance 成为 `/improve-animations` 的子命令，原来的 `/improve-animations` 改为 `/improve-animations audit`。通过 `npx skills` 安装的用户，更新后还要手动删除六个旧 skill。
- **新增 `/find-me-a-prompt`**：设置了 `disable-model-invocation`，只能由用户手动输入运行。18 条精选 UI prompt 原文保存在 `PROMPTS.md`。agent 先看 `package.json`、路由、`git status` 和最近两周的 `git log`，对照每条 prompt 的适用和不适用条件来挑选。
  - 每条推荐都必须给出项目里的证据：文件和行号、计数、提交或用户原话。
  - 默认最多推荐 3 条，按问题给使用者造成的影响排序：先是会损坏功能的问题，然后是性能、外观，最后是只有开发者会注意到的代码杂乱。都不适用就直接说明，不硬凑。
  - 用户选定前只读不改。推荐时展示完整 prompt，运行时逐字使用原文；需要指定目标时另起一行说明。涉及代码修改前，会先检查是否有未提交的改动。
- **`/ui-research` 一并进入正式版**：构建 UI 前先调研优秀产品如何解决同类问题，再给出一个带具体数值的建议，见 [[UI打磨工作流]]。

判断：把 prompt 库和「证据路由」分开，比一次性塞入大型设计规则更容易控制上下文，也有助于减少不论项目情况都给建议的泛化输出；每条 prompt 同时写明适用和不适用条件，这点和 [[UI-Skill目标式指令]] 的负向边界相近。skill 包变大时，则可以按用户意图而不是按功能点来划分，减少同一类请求触发多个 skill 的情况。
