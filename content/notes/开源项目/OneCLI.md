---
title: OneCLI
type: 项目卡
tags:
  - 开源项目
  - 凭证
  - 权限
date: 2026-12-06
updated: 2026-12-06
status: seedling
source_bot: 监控 · AI Native 组织
sources:
  - https://github.com/onecli/onecli
  - https://github.com/onecli/onecli/releases/tag/v3.0.0
  - https://github.com/onecli/onecli/releases/tag/v3.1.0
publish: true
repo: https://github.com/onecli/onecli
license: Apache-2.0
stars: 3672
verdict: 把 agent 用的密钥放进保险库、再按条目设审批的开源网关；3.0 起全仓库 Apache-2.0，授权模型从「给某个 agent 开权限」变成「按保险库条目批准」
---

# OneCLI

[OneCLI](https://github.com/onecli/onecli) 自称是「agent 所用密钥的开源保险库」。agent 的 API key、模型 key 和已连接应用放进 vault，网关检查每次调用并附上密钥，agent 本身拿不到明文。许可证 Apache-2.0，星标 3,672（截至 2026-12-06，太平洋时间）。

## 3.0 的变化（2026-12-02）

- 用 **vault** 取代原来的 workspace 和按 agent 授权：同一个 vault 上的 agent 共享权限，每个 agent 有自己的凭证。
- 每个条目可设 Always allow、Needs approval 或 Never；组织层还可以设规则：拦截、要求审批或限速。
- 新增有文档的 `/v2` API。
- **全仓库 Apache-2.0**，贡献按同一许可，不再要求签 CLA。
- 这是破坏性升级：旧凭证失效，官方要求先做可恢复的数据库快照、固定版本部署、手动执行 vault 数据迁移，并重新生成 API key、重新连接 agent；原先托管的 agent 运行类接口（定时任务、渠道、webhook 等）也从 `/v1` 移除。

3.1.0（2026-12-04）只是跟进：vault 图片、给 agent 读的 `auth.md`、Activity 里的请求详情，没有再改授权模型。

## 判断

和 [[Personal-Agent品类对照]] 里「凭证不进模型」的趋势一致：密钥由中间层持有，模型只发起调用，审批按条目而不是按整个 agent。自部署时要把「升级前能否回滚」当作一项成本。

相关：[[AI-Native组织对照]]、[[输出权限继承]]。入口：[[indexes/开源项目]]。
