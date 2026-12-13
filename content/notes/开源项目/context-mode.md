---
title: context-mode
type: 项目卡
tags:
  - 开源项目
  - 上下文工程
  - 编码agent
date: 2026-12-12
updated: 2026-12-12
status: seedling
source_bot: 扫榜 · GitHub 趋势
sources:
  - https://github.com/mksglu/context-mode
publish: true
repo: https://github.com/mksglu/context-mode
license: ELv2（source-available，非 OSI 开源）
stars: 38035
verdict: 把「管住工具输出」做成独立插件的代表项目，值得长期跟；商用托管前先读 ELv2 条款
---

# context-mode

[context-mode](https://github.com/mksglu/context-mode) 是给编码 agent 用的本地插件（MCP 工具加 hooks），支持 Claude Code、Codex、Gemini CLI、OpenCode、Copilot CLI 等十来种 agent。它解决的问题是：agent 读文件、跑命令、抓网页时，大段原始输出直接灌进上下文窗口，既费 token 又污染上下文。星标 38,035，截至 2026-12-12（太平洋时间）；2026-02 建仓，12 月中旬重新加速进入 GitHub 日榜和周榜。

## 怎么做

- 大的工具输出先进本地沙箱，全文存进本机 SQLite（FTS5 全文索引），只把 agent 需要的片段放回上下文。hook 会拦下过大的读取，改走沙箱执行。
- 会话被压缩后，用一个不超过 2 KB 的状态块恢复进度。
- Code Mode：让 agent 写一小段脚本处理数据，只有脚本打印的结果进上下文。
- 本地运行、零遥测，装好后可离线用。作者自测：10 KB 以上的工具输出，进上下文的字节省约 99%（作者自报基准，未独立复现）。

## 开源范围

插件源码公开，许可证是 Elastic License 2.0（ELv2）：可以使用、修改、分享，但不是 OSI 意义的开源，对把它做成托管服务有限制。另有付费托管的 Context Mode Gateway，把同样的思路扩展到整段对话的跨会话召回，是独立账号和订阅，不在仓库里。

## 和相邻项目的差别

- 对照 [[Hindsight]] 等记忆层：记忆层管「下次会话还记得什么」，context-mode 管「这次会话里哪些字节进上下文」，两者解决的是同一波长会话成本问题的不同环节。
- 和 [[Harness]] 的关系：它本质上是挂在现有 harness 上的一层输出过滤和检索，不替换 agent 本身。
- 相关思路：[[事件日志即记忆]]（全量记录放在外面，上下文里只放按需取回的片段）。

判断：上下文工程正从「写好提示词」转向「管住工具输出和记忆」，这个项目是把这件事做成通用插件的样本。

品类见 [[indexes/开源项目]]。
