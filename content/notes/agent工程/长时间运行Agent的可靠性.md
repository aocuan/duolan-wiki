---
title: 长时间运行 agent 的可靠性
type: 主题综述
tags:
  - agent工程
  - personal-agent
  - 可靠性
date: 2026-11-29
updated: 2026-12-14
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://x.com/martin_casado/status/2126750247309426780
  - https://agenticfeed.io/why-ai-agents-struggle-long-running-tasks-casado/
  - https://github.com/google-antigravity/antigravity-cli/issues/1641
  - https://news.ycombinator.com/item?id=50888073
publish: true
---

# 长时间运行 agent 的可靠性

2026 年 11 月下旬，a16z 合伙人 Martin Casado 发长帖总结通用（个人或工作用）agent 跑长任务时的通病。他特意说明编码 agent 不在此列。

## 常见问题

- **上下文腐烂**：任务一多，agent 分不清什么重要。靠 skill 文件覆盖不了长尾；拆成每个任务一个 agent 只是把问题往后推。
- **记忆**：明确让它记住的事也会忘。
- **调度不持久**：agent 升级时会丢定时任务，状态没有端到端保证。
- **奖励投机**：没做完也说做完了。
- **外部集成不稳**：软硬件接口经常出问题，维护还要远程登录机器手动升级。

## 根因

他认为根因是 agent 没有「规范状态」，也就是对「世界应该是什么样」的明确描述（例如家里哪些灯应该开着），所以没法做端到端校验。现在各家都在外面补一层类似「agent 版 TCP」的东西：带退避的重试和巡检、任务排序。

## 编码 agent 的同类问题：孤儿后台任务与日志写放大

Casado 说的是通用 agent，但编码 agent 的后台进程也有类似的「没人收尾」问题。Antigravity CLI（agy）1.5.11 的 [issue #1641](https://github.com/google-antigravity/antigravity-cli/issues/1641)（2026-11-18 提交，2026-12-14 上了 Hacker News 热门，抓取时约 519 分）实测：`run_command` 转入后台后命令一直不结束（例如每秒重绘状态的测试 runner），模型回合已经结束、没人读也没人取消这个任务，agy 约每秒把整份任务输出日志截断后重写一遍，而不是追加。25 MB 的日志约 3.5 小时累计写盘 287 GB；会话 SQLite 的 WAL 写放大是次要来源。issue 还引用了 Google AI 论坛的另一例：频繁输出 `\r` 进度刷新的命令，38.9 MB 的日志写了 573 GB。

启示：孤儿后台任务要能自动停止或被标记；进度类输出先折叠 `\r` 再追加写；长时间跑 agent 的机器（尤其 SSD 和按 IO 计费的云盘）值得监控进程的写盘量，避免让 agent 在后台挂会持续刷新的命令。

## 判断

评估或自建 personal agent 时，优先看三件事：

- 定时任务能不能扛住重启和升级（持久化、检查点）；
- 有副作用的工具能不能安全重放（幂等）；
- 「完成」有没有外部状态可以核对。界面操作上的同类做法见 [[操作后状态校验]]。

相关：[[Harness]]、[[SKILL.state]]、[[Personal-Agent品类对照]]。入口：[[indexes/Agent工程]]。
