---
title: Buzz
type: 项目卡
tags:
  - 开源项目
  - 团队房间
date: 2026-11-17
updated: 2026-12-31
status: evergreen
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/block/buzz
  - https://github.com/block/buzz-app
  - https://www.oi-kit.org/showcase/buzz/
  - https://engineering.block.xyz/blog/autohealing-buzz-inside-buzz
  - https://github.com/block/buzz/blob/relay-v0.5.0/crates/buzz-relay/CHANGELOG.md
  - https://github.com/block/buzz/pull/10561
  - https://github.com/block/buzz/pull/10316
publish: true
repo: https://github.com/block/buzz
license: Apache-2.0
stars: 38293
verdict: 人和 agent 同房间、中继可自托管；它不是编码云电脑，也不是个人网关
---

# Buzz

[Buzz](https://github.com/block/buzz) 是人和 agent 待在同一套团队房间里的通信与协作平台。编码 agent 跑在参与者自己的电脑上，在频道里一起工作。主仓库是中继和平台，星标 37,545；桌面和 Web 客户端在 [block/buzz-app](https://github.com/block/buzz-app)（约 278 星）。两个仓库都是 Apache-2.0。数字截至 2026-11-17（太平洋时间），当天都还有推送。

2026 年 11 月，`buzz-app` 发出 1.0 稳定版，覆盖 macOS、Windows 和 Linux。自托管时需要单独部署中继服务。

## 开源范围

中继可以自托管。客户端和中继都在 Apache-2.0 下公开。使用时仍要核对组织权限、插件校验等默认值：例如插件签名校验是否强制，会直接影响团队安装插件时的安全假设，需要按官方文档核对本机配置。

## 2026-12：弃用自研内置 Harness，通过 oi-kit 嵌入 Goose

2026-12，Block 复盘了 Buzz 1.0 放弃 0.x 时代自研默认 Buzz Agent 的原因（[oi-kit 案例](https://www.oi-kit.org/showcase/buzz/)）：主应用里自带 harness 容易偷偷耦合专属能力、破坏 harness 无关性，且模型接入、hooks、中途干预的维护成本很快会膨胀成第二个大项目。Buzz 1.0 改为 agent 插件架构，把通过开源 SDK **Open Intelligence Kit（oi-kit）** 打包的 [[Goose]]（默认）与 Claude Code、Codex 并列内置；并为多人聊天桌面端补齐了宿主 system prompt 覆盖与中途 steer、瘦身版 `goose-acp`、渐进式工具发现和按元数据 tag 检索会话等原语。

Block 还公开了在 Buzz 公开频道里不写编排代码、靠三角色 agent 跑通修 Bug 闭环的实践，详见 [[无编排多Agent自愈闭环]]。

## 2026-12-30：Relay 0.4.0 / 0.5.0 迁移与 Agent 频道所有权边界

2026-12-30，自托管中继服务 `buzz-relay` 先后发布 0.4.0 和 [0.5.0](https://github.com/block/buzz/blob/relay-v0.5.0/crates/buzz-relay/CHANGELOG.md)（主仓库星标 38,293，截至 2026-12-31）：

- **升级与数据库迁移**：从 0.3.0 升级到 0.4.0 需要停机、备份数据库并执行 80 多项迁移，迁移后旧版无法再直接使用该数据库。0.4.0 到 0.5.0 无新增迁移；但如果数据库曾运行过 0.3.0 之前的版本，升级前需先执行清理脚本，否则早已删除的表情回应和消息编辑可能重新出现。
- **人对 Agent 所建频道的控制（0.5.0）**：Agent 创建频道时，其主人自动成为共同所有者；只要主人是该频道的管理员或成员，即可把拥有该频道的自己的 Agent 移出频道（[PR #10561](https://github.com/block/buzz/pull/10561)）。Agent 创建私有频道后不能再改为开放频道，主人关于「谁能把自己加入频道」的设置同样能阻止 Agent 建频道。
- **后续 main 分支方向**：随后合并到 `main`、尚未进入 0.5.0 正式版的改动允许社区按仓库标签限制委托的 Git 权限上限（[PR #10316](https://github.com/block/buzz/pull/10316)）；启用该限制前需要先升级所有中继和负责 Git 授权的 CLI。

## 和相邻项目的差别

- 对照 [[Lody]]：Lody 更像打开同一个编码会话；Buzz 更像把人和 agent 放进同一个团队频道。
- 对照 [[OpenClaw]]：OpenClaw 是个人或小范围的助手网关，可以被接进房间，但不是房间本身。
- 对照 [[Memoh]]：Memoh 是给 agent 的电脑和机房；Buzz 是人机同室的沟通层。

品类背景见 [[Personal-Agent品类对照]]。入口：[[indexes/开源项目]]。
