---
title: NOCA
type: 项目卡
tags:
  - 开源项目
  - 安全
  - 沙箱
  - PersonalAgent
date: 2026-12-21
updated: 2026-12-21
status: seedling
source_bot: 监控 · Personal Agent
sources:
  - https://github.com/NVIDIA/NOCA
  - https://research.nvidia.com/ai-security/five-controls-help-keep-computer-use-agents-within-scope
publish: true
repo: https://github.com/NVIDIA/NOCA
license: Apache-2.0
stars: 3164
verdict: Computer-Use Agent 的安全参考架构，五道外部确定性防线对设计高权限桌面代理有直接工程价值
---

# NOCA

[NOCA](https://github.com/NVIDIA/NOCA)（NVIDIA Open Computer Agent）是 NVIDIA 开源的 Computer-Use Agent 研究框架（Go CLI + Python agent），面向隔离目标机上的桌面、浏览器与终端工作流。可完全自部署，不依赖闭源云服务。

许可证为 Apache-2.0，星标 3,164（统计截至 2026-12-21）。

## 开源范围

全仓以 Apache-2.0 开源，包含 CLI、agent 运行时以及隔离执行与审批控制逻辑。

## 五道外部确定性防线

NOCA 的核心判断是：真实桌面环境充满提示词注入、断网中断与状态竞态，安全边界不能靠模型自律，必须下沉到模型外部的确定性 harness 中（参见 [[Agent安全分层]]）：

1. **权限与凭据分离**：Agent 运行在 OpenShell 沙箱内且不持有任何宿主机凭据；模型 Key、工具 Token、SSH 登录全留在宿主机，由中继按需校验并签发，网络出口受白名单限制。
2. **观测绑定动作（乐观并发）**：每次桌面观测带唯一标识与版本号；目标机控制器执行前校验界面焦点、几何与遮挡状态，界面变化即拒绝执行，堵死 TOCTOU 竞态。
3. **对账替代重放**：调用中断后结果不明时，不盲目重试（避免重复提交表单或传输文件），改为重新观测目标状态消歧或交由人确认。
4. **精确调用审批**：人工审批绑定具体调用参数与当时观测版本，界面变动即作废，宿主机中继审批单次有效。
5. **证据门控完成**：不采信模型自称「已完成」，要求绑定运行期记录的可验证观测证据（参见 [[操作后状态校验]]）。

## 和相邻项目的差别

- 对照 [[OpenClaw]]、[[Hermes-Agent]] 等面向日常聊天的个人助手：NOCA 偏高权限桌面自动化与安全参考架构，不主打多频道日常对话，重点在于把凭据隔离、乐观并发和证据门控做成可执行范式。
- 对照 [[OneCLI]]：OneCLI 聚焦密钥保险库与按条目审批网关，NOCA 则把观测版本绑定、断网对账和完成证据一起纳入计算机操作闭环。

相关概念见 [[Agent安全分层]]、[[Agent电脑与沙箱层]]，入口见 [[indexes/开源项目]]。
