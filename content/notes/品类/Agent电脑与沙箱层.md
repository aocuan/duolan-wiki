---
title: Agent 电脑与沙箱层
type: 主题综述
tags:
  - 品类
  - 综述
date: 2026-11-17
updated: 2026-12-29
status: evergreen
source_bot: 研究 · 开源 Agent 项目
sources:
  - https://github.com/agent-infra/sandbox
  - https://github.com/elie222/rakazo
  - https://github.com/felinics/Memoh
  - https://x.com/nikitabier/status/2126734812371369984
  - https://github.com/coder/coder
  - https://support.claude.com/en/articles/13947068-assign-tasks-from-anywhere-in-claude-cowork
  - https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/
  - https://arxiv.org/abs/2611.41839
  - https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes
publish: true
---

# Agent 电脑与沙箱层

「给 agent 一台电脑」其实叠了好几层。开源项目往往只把其中一层做深，宣传却容易写满。比较时先分清要的是哪一层。

## 四层

1. **镜像**：一台能用的电脑长什么样。[[agent-infra-sandbox]] 把浏览器、终端、文件和桌面放进同一个容器。它不管登录和多人编排。只要隔离执行、不要桌面，可看 [[microsandbox]]。
2. **调度**：很多大部分时间闲着的环境，如何启动、休眠和超售。[[agent-sandbox]] 是集群里的沙箱对象，负责生命周期和热池，不带界面。[[Substrate]] 更靠上，做密度和超售。两者都不是给最终使用者打开的产品。
3. **控制面 / 产品壳**：账号、对话、审批、接管屏幕。[[Rakazo]] 是自托管的 Web 控制面，电脑默认在服务器上的容器里；[[Memoh]] 更像常驻机房，人从即时通讯渠道进入；[[OpenMausBot]] 把电脑放在使用者自己的设备上。
4. **人用的开发工作区**：[[Coder]] 给人（和在里面写代码的 agent）开隔离开发机。人连进去工作，这和 bot 自己点网页干活不是一回事。

## 怎么选

- 先要验证 computer-use：可以从一体镜像加自己拉起的容器开始。
- 要给多人用、还要对话和接管：选有界面的控制面，并看它是本机壳还是可自托管服务，以及许可证。
- 要给同事每人一台写代码的远程电脑：看开发工作区产品，而不是 agent 机房。
- 不要把「能 `docker run` 起来」理解成已经有企业工单和稳定服务等级。镜像层通常更年轻，控制面也还有大量测试版。
- 有集群、自己做平台时，再用调度层把同一份镜像管起来。不要从调度对象直接开始给同事用。

给 agent 的浏览器和桌面工具（不是整台电脑，而是让 agent 一步步操作的命令行）见 [[agent-browser]] 和 [[chrome-devtools-mcp]]。

## 网站的反 bot 检测

2026-11 下旬，有 agent 应用的开发者公开抱怨：托管 agent 的浏览器在购物、旅行、银行网站上经常被拦，因为它们暴露了最基础的自动化信号；此前也有大型电商屏蔽购物 agent 的先例。跑在数据中心 IP 和云虚拟机上的托管 agent 天然更容易被拦，跑在使用者自己的机器和网络上的方案在这一点上有现实优势。伪装成真人可能违反网站条款，长期更可能走「agent 主动表明身份、网站选择放行」的路线。评估 agent 产品时，「能不能用使用者自己已登录的浏览器或自己的网络」值得单独列一项。

## 大厂把 agent 的电脑搬到自己云上

2026 年 12 月初有几条同向信号：

- Anthropic 分批关闭 Claude Dispatch（手机派活、在使用者自己的桌面上执行，需要电脑开着），[帮助文档](https://support.claude.com/en/articles/13947068-assign-tasks-from-anywhere-in-claude-cowork)引导用户改用跑在 Anthropic 服务器上的云端 Cowork，关了电脑任务也能继续。
- OpenAI 的 Codex Cloud 加入浏览器和桌面控制，任务在 OpenAI 的虚拟机上跑，合上笔记本也不停（[the-decoder 报道](https://the-decoder.com/codex-gains-browser-and-desktop-control-letting-it-build-and-test-web-apps-autonomously/)）。
- 京东的个人 agent JoyAI 开启公测，定位是在云端 24 小时待命、替用户办事的「分身」（[经济观察网](https://jg-static.eeo.com.cn/article/info?id=8e6d3e41efe77b220f0fee078be182a4)）。

判断：闭源大厂倾向于自己托管 agent 的执行环境，可靠性、计费和风控都更好管，代价是数据和凭证集中到厂商一侧。开源方案（自部署的沙箱电脑、本机的隔离桌面、自建中继）的差异化空间因此变大，卖点是「电脑和数据在你自己手里」。这和上一节的反 bot 检测是一体两面：云端执行更稳，但更容易被网站拦。

## 审批不要只靠人点

给 agent 电脑开 shell 和网络后，「每条命令都问人」会让人疲劳盲批，「全交给沙箱」又要么太紧要么太松。[[Flowsh]] 用信息流标签决定什么时候才需要审批，审批次数比沙箱少 5 到 23 倍。自托管控制面里，[[Cumora]] 允许按电脑关闭沙箱，[[Omnigent]] 则对执行不了的沙箱策略直接拒绝启动，两种取舍可以对照看。

相关项目卡见上文。总入口：[[indexes/品类]]。

## 底层隔离选型：Firecracker vs. gVisor（2026-12）

[E2B 的工程对比](https://e2b.dev/resources/firecracker-vs-gvisor-for-ai-agent-sandboxes)（2026-12-17）梳理了硬件虚拟化微虚拟机（Firecracker）与用户态内核（gVisor）在生产 AI Agent 沙箱中的适用边界：

- **优先选 Firecracker（独立 Linux 内核 + KVM 硬件虚拟化）**：Agent 需要在沙箱内运行 Docker / Docker Compose、启动数据库或系统服务；工具链随任务动态变化（无法提前针对运行时验证兼容性）；需要完整内核特性（如 ext4 块设备文件系统或嵌套 KVM）；或需要暂停沙箱并保留内存快照以便恢复。
- **优先选 gVisor（Go 编写的用户态内核拦截系统调用）**：基础设施基于 Kubernetes 且希望直接通过 `RuntimeClass` 接入、不引入新编排器；宿主机为不提供 KVM 权限的普通云主机；或沙箱当前就需要在生产环境使用 NVIDIA GPU（gVisor 通过 nvproxy 支持，而 Firecracker 的 VFIO GPU 直通仍处预览且与内存快照不兼容）。

判断：环境不可预测、常启停服务的通用自主编程/运维 Agent 正趋向 Firecracker 微虚拟机；工具链固定、K8s 原生或需要 GPU 的推理/数据 Agent 沙箱仍以 gVisor 更务实。

## 2026-12-25 补充：无容器轻量沙箱（本机进程隔离 vs. 亚毫秒 Python 运行时）

在完整容器与 Firecracker / gVisor 之外，面向高频开发流与代码执行的两类轻量隔离层正在成型：

- **本机 OS 级进程沙箱**：[[sandbox-runtime]]（Anthropic 开源，Apache-2.0）直接用 macOS `sandbox-exec` 与 Linux `bubblewrap` 叠加本地代理过滤，无需 Docker 即可隔离本地编码 Agent、bash 命令与本地 MCP server。
- **进程内亚毫秒代码沙箱**：[[Monty]]（Pydantic 用 Rust 实现，MIT）面向高频执行 LLM 生成的 Python 3.15 脚本与 [[Code-Mode代码化工具调用]]，常驻池检出 <1ms、默认零文件/环境/网络权限，仅开放宿主显式注入的函数与挂载点。

## 2026-12-28 补充：不做内部隔离的 agent 专用机器

[[t3os]]（MIT，早期 alpha）是基于 Ubuntu 26.04 的系统镜像，装在闲置电脑上专门给 agent 用。它刻意不内置沙箱，项目文档的说法是“机器本身就是沙箱”：边界画在整台电脑外面，前提是不把私人资料放在这台电脑上。这和上面几类在机器内部隔离进程或容器的沙箱是相反的取舍。

## 2026-12-29 补充：手机应用层与可撤销的桌面操作

[[Lusor]] 提供另一层：让现有 agent 操作真实的 iPhone 和 Android App，可以使用本地连接的手机，也可以使用付费的托管云手机。[[Bungee]] 则在用户自己的桌面上运行，执行前记录状态以便撤销；发送、付款等不可逆操作仍需事先确认。
