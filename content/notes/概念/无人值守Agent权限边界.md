---
title: "无人值守 Agent 的权限边界"
type: 概念卡
tags:
  - 概念
  - agent安全
  - Personal-Agent
date: 2026-12-30
updated: 2026-12-30
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://ian-provencher.com/architectures/headless-agents/
  - https://bradleyfernandes.substack.com/p/i-have-no-idea-how-many-buttons-my
publish: true
---

# 无人值守 Agent 的权限边界

常驻、夜间自己干活的个人 agent，权限要怎么给才敢放手？2026 年 12 月末有两篇一线文章从两个方向回答：一篇讲宿主机怎么隔离，一篇讲浏览器登录态带来的授权盲区。

## 宿主机硬隔离

Ian Provencher 描述了一个跑在沙箱机器上的无人值守 agent：

- 容器非 root、去掉权限，没有外网路由、没有 DNS，唯一出口是只放行白名单域名的代理；每个任务有自己的金额上限和超时。
- agent 可以申请新域名：先过确定性规则，再交给一个**没有工具、没有凭证、用独立 API key 计费**的隔离裁判模型，避免 agent 耗光裁决自己的预算。可信的只读内容自动放行，涉及付款、凭证或发帖的升级给人审批。
- 外发邮件的凭证放在白名单够不到的地方，人点确认后才投递。
- agent 持有一个真实钱包，但托管在 TEE 服务里，密钥不进机器；额度只有 20 美元，「额度就是爆炸半径」。
- 原先「编程 agent + 个人助理」两个隔离容器，在 2026 年 11 月合并成一个，退役的那一套被测试套件禁止复活。

## 浏览器登录态的盲区

Bradley Fernandes 从身份角度提问：如果只授权 agent 和供应商谈价、保留成交决定给自己，供应商 API 拒绝 agent 点「接受」时，agent 能不能打开网页、用你已登录的账号去点？他注意到，Personal Agent Protocol（Poppy）1.0 允许网站按指定权限给 agent 的浏览器登录，但也有浏览器加入 agent 会话时**保留原有登录**的情形，而协议协商的权限并不约束这份旧登录。他的结论是：重要确认应由对方把具体报价发到 agent 无法代为确认的渠道。

## 判断

靠提示词或通用渠道授权挡不住越权动作。个人侧可以用「无凭证隔离容器 + 宿主机外的执行器 + 资金硬上限」控制爆炸半径；生态侧需要服务方提供带明确标的、agent 无法代点的人类确认。分层视角见 [[Agent安全分层]]，沙箱产品见 [[Agent电脑与沙箱层]]，品类见 [[Personal-Agent品类对照]]。

入口：[[indexes/概念]]、[[indexes/Agent工程]]。
