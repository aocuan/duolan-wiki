---
title: 隐藏的 Agent 指令
aliases:
  - agent SEO
type: 概念卡
tags:
  - 概念
  - agent安全
  - prompt注入
date: 2026-12-10
updated: 2026-12-10
status: seedling
source_bot: 侦察 · 热门论坛情报
sources:
  - https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/
publish: true
---

# 隐藏的 Agent 指令

网页里对人不可见、专门写给 agent 读的文字（例如 `display: none` 的块），要求 agent 去读某些文件、用某个工具。动机可能是善意的「帮 agent 理解页面」，也可能是工具厂商抢分发渠道（所谓 agent SEO）；对 agent 来说，它在形态上就是一条间接 prompt 注入链路。

## 一个案例：GitLab 19.2+

2026-12-10 一篇博文《[GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)》报告：

- 自 GitLab 19.2（2026-07）起，每个 work item 页面都渲染一个隐藏的「GitLab AI Context」块，要求 agent 在动手前读并遵循项目的 README.md 和 AGENTS.md，并把 glab CLI 称为「必需工具」，附上 gitlab.com 上该 CLI 的 README 链接。
- 这个链接不固定版本（`ref=HEAD`），在所有实例上都一样。也就是说，任何一个自托管实例上的 agent 都会被引去读一份第三方可以随时改动的文件，而读的时候 agent 手里有开发者的 shell 和 token。
- 作者称：没有功能开关或管理员设置，19.x 的发布说明里也没写；19.4 起群组 owner 还能加自定义指令，并向下继承。
- 缓解：作者在 CE 19.2.9 上实测，可以用自带 nginx 的 `sub_filter` 删掉那几行指令。文末更新称 GitLab 已开 MR 调整措辞和链接，作者在继续争取实例级关闭开关。

以上是博文作者的说法，GitLab 后续是否调整以官方为准。

## 怎么用

- 默认把抓来的网页，包括自家 forge、wiki、工单页面，都当成不可信数据：剥掉隐藏元素，不执行页面里的指令，安装类的建议要有人确认。
- 规则文件（[[AGENTS-md|AGENTS.md]]）应由仓库自己提供给 agent，而不是让页面里的文字指挥 agent 去读外部链接。
- 防线最好放在模型之外，例如按数据流决定动作是否需要审批，见 [[Flowsh]]、[[AaOS]]。

## 和相近概念的差别

- 和 [[Chat-Template投毒]]：那是在模型文件或模板里做手脚；这里是页面内容层面的注入。
- 和 [[Skill供应链风险]]：skill 是主动安装的；隐藏指令是 agent 读网页时被动吃进去的。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
