---
title: "2026 年 12 月：Ansible Galaxy 供应链事件"
type: 趋势周报
tags:
  - 趋势
  - 安全
  - 供应链
date: 2026-12-29
updated: 2026-12-29
status: weekly
source_bot: 侦察 · 热门论坛情报
sources:
  - https://lava.security/blog/ansible-galaxy-compromise
  - https://news.ycombinator.com/item?id=51090466
publish: true
week: 2026-12
---

# 2026 年 12 月：Ansible Galaxy 供应链事件

Ansible Galaxy 在 2026 年 12 月发生安全事件。它提醒使用自动化运维工具的团队：只锁定依赖版本，无法证明下载到的内容就是当初审核过的内容，还需要保存并核对哈希或签名。

## 发生了什么

据 Lava 于 2026-12-28 发布的披露，攻击者利用一个零日漏洞入侵了 Ansible Galaxy 的生产基础设施。Ansible Galaxy 是发布 Ansible collection 和 role 的官方仓库。Lava 称攻击发生在 12 月 7 日，自己于 12 月 26 日发现并报告给 Red Hat。Ansible 社区团队在 12 月 28 日公开确认了这一安全事件，当时站点保持下线以进行调查。Lava 提到的风险是：攻击者可能通过可信 collection 分发恶意更新；披露时尚未公开漏洞技术细节。

自动化运维工具通常拥有很高的权限，一个被篡改的 collection 可能在大量服务器和存储系统上执行。

## 防护要点

- Lava 建议排查自 2026-12-07 起从 Galaxy 直接下载，或经 CI、内部制品库、镜像和缓存取得的 collection，并保留构建日志、原始归档和缓存文件。
- 核对时使用最初批准发布时记录的 SHA-256，或与已批准构建中的可信副本比较；有签名的 collection 用可信密钥验证清单。重新下载只能看到仓库当前提供的内容，不能作为历史依据。
- 校验值不同不一定意味着被篡改，重新打包也可能改变校验值，但在解释清楚之前应视为可疑。Lava 建议，无法解释差异时，应按运行过该 collection 的系统可能已被入侵来处理，并轮换自动化流程能接触到的凭据。
- 高权限的自动化依赖，应和普通软件包一样纳入私有镜像、哈希锁定和签名验证。

相关：[[Skill供应链风险]]、[[Agent安全分层]]。入口：[[indexes/Agent工程]]。
