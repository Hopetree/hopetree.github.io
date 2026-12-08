# GitHub 周榜解读 · 2026.12.01–12.06

这一期（2026.12.01–2026.12.06）的 GitHub 周榜换血得很彻底：20 个项目里有 10 个是上周没出现过的，而且新面孔几乎都在给 AI Agent 打工。

## 1. 本期速览

- **榜首**：ccch1mneyyy/dsh-Go 连续两期排第一，本周新增 6925⭐，比上期少了约三成。
- **新上榜**：10 个，占榜单一半，是最近几周里替换率最高的一期。
- **最猛的新项目**：forma 建库才三天，就以 4552⭐ 冲到第 6。

| 排名 | 项目 | 周增⭐ | 总星 | 状态 |
|------|------|--------|------|------|
| 1 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 6925 | 38.8k | 上期 #1 |
| 2 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 6237 | 22.3k | 上期 #4 |
| 3 | [heydamir/unslop](https://github.com/heydamir/unslop) | 4824 | 26.5k | 上期 #3 |
| 4 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 4803 | 14.3k | 上期 #2 |
| 5 | [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 4763 | 8.5k | 上期 #8 |
| 6 | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 4552 | 9.4k | icon:star 新上榜 |
| 7 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | 4025 | 11.8k | 上期 #6 |
| 8 | [alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) | 3867 | 6k | icon:star 新上榜 |
| 9 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 3762 | 16.7k | 上期 #5 |
| 10 | [nexu-io/opengame](https://github.com/nexu-io/opengame) | 3428 | 5.6k | icon:star 新上榜 |
| 11 | [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 2975 | 6.9k | icon:star 新上榜 |
| 12 | [CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser) | 2403 | 35.5k | icon:star 新上榜 |
| 13 | [cursor/plugins](https://github.com/cursor/plugins) | 2359 | 21.9k | 上期 #9 |
| 14 | [Reukix/Reloc](https://github.com/Reukix/Reloc) | 2319 | 4.9k | icon:star 新上榜 |
| 15 | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | 2102 | 11.3k | 上期 #18 |
| 16 | [facebook/astryx](https://github.com/facebook/astryx) | 1955 | 35k | 上期 #7 |
| 17 | [tailscale/tailcat](https://github.com/tailscale/tailcat) | 1939 | 12.1k | icon:star 新上榜 |
| 18 | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) | 1875 | 26.4k | icon:star 新上榜 |
| 19 | [AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) | 1826 | 5.7k | icon:star 新上榜 |
| 20 | [ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) | 1622 | 37.4k | icon:star 新上榜 |

## 2. 本周新上榜

### 2.1 forma

[wrong-nebula/forma](https://github.com/wrong-nebula/forma) ｜ 本期 #6 ｜ 周增 4552⭐ ｜ 总星 9.4k ｜ 建于 2026-12

**给 AI Agent 用的纯 Rust 无头建模引擎，想用 1.7MB 的二进制替掉 953MB 的无头 Blender。**

它用一条声明式管道语言描述建模过程，`box(4, 2, 0.4) | bevel | cut(cyl(0.5, 1))` 这样一路串下去，选择边和面时用语义名（顶边、外圈）而不是顶点编号，模型不用去记索引。入口有三个：命令行、`npx forma-3d` 的 WASM 版本、以及 MCP server；产物能导出 glb、step、3MF、STL，还自带零 GPU 的四视图渲染和 SVG 工程图。README 对标的是无头 Blender 的 `bpy` 脚本流程：冷启动加导出从 1.3 秒压到十几毫秒，常驻内存也从 223MB 降到十几 MB。

适合让 agent 批量出零件模型，或者把 3D 生成塞进 CI 的人。

![Forma 的管线式建模与四视图渲染](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/6-forma-hero.png)

### 2.2 llm.asm

[alesha-pro/llm.asm](https://github.com/alesha-pro/llm.asm) ｜ 本期 #8 ｜ 周增 3867⭐ ｜ 总星 6k ｜ 建于 2026-11

**用 x86-64 汇编写的裸机 AI 操作系统，UEFI 直启，单张 3090 跑 Qwen4-35B-A3B。**

它不经过 Linux、CUDA、NVIDIA 驱动和 libc，自己初始化 PCIe、显存和计算通道，推理内核是手写的 SM86 SASS 指令。系统里带一个 Tiny C 编译器和内存文件系统，模型可以在对话过程中写代码、编译、再热重载到旁边的分屏窗口。README 给的数字是 64K 上下文、22GB 显存内跑 35B MoE、约 149 tok/s。

::: tip 门槛

这套东西要求 RTX 3090（24GB 显存）和 UEFI 裸机环境，不存在装个包就试试的路径，更适合当成技术演示来看。

:::

它的价值是演示这条栈到底能压到多薄：没有操作系统，没有运行时，从冷硅片到出 token 只隔一层固件。想研究推理引擎和 GPU 底层实现的人可以翻翻它的内核目录。

![llm.asm 在 3090 上裸机运行 Qwen4](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/8-llm-asm-cyberpunk.png)

### 2.3 opengame

[nexu-io/opengame](https://github.com/nexu-io/opengame) ｜ 本期 #10 ｜ 周增 3428⭐ ｜ 总星 5.6k ｜ 建于 2026-11

**把本地 coding agent 变成游戏工作室的「超级游戏 Agent」。**

接上 DeepSeek、Claude Code、Codex、Gemini 等二十多种本地 agent 之后，可以从 25 个可玩模板 remix 出 3D、体素、像素或竖屏小游戏，换角色、换地图、换美术风格；流程里还有逻辑检查、数值平衡模拟、无头试玩，以及封面和玩法预告片生成。做完能发到 TapTap、微信/抖音小游戏、Telegram、itch.io，也能导出 9:16 的可玩广告投到 Meta、TikTok 这些平台。代码、美术、音乐、语音整条链路开源，用你自己的 key。

![OpenGame 的游戏模板与发布链路](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/10-opengame-hero.webp)

### 2.4 nvdriver

[QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) ｜ 本期 #11 ｜ 周增 2975⭐ ｜ 总星 6.9k ｜ 建于 2026-12

**用 Rust 重写的 NVIDIA Linux 内核驱动，目标是完整替代官方闭源驱动。**

`nvidia_rs.ko` 是一个 `#![no_std]` 的 clean-room 实现，从 Maxwell 一路覆盖到 Blackwell 和 Rubin，x86_64 与 arm64 都支持，对上层保持未修改的 libcuda、nvidia-smi、PyTorch、Vulkan 可用。它还把官方驱动里的软件限制打开了：NVENC 会话数、矿卡算力、P2P BAR1、ECC 开关，V100 上甚至能把 HBM2 拉到 1107MHz。README 声称在 8 张实体 V100 上跑通了 77/77 项 CUDA 一致性检查。

这是硬核玩家的项目，装之前先确认自己的卡在支持列表里，别拿生产机试。

### 2.5 CloakBrowser

[CloakHQ/CloakBrowser](https://github.com/CloakHQ/CloakBrowser) ｜ 本期 #12 ｜ 周增 2403⭐ ｜ 总星 35.5k ｜ 建于 2026-02

**在 C++ 源码层改指纹的隐身 Chromium，Playwright 和 Puppeteer 直接替换。**

它不是 JS 注入，也不是配置补丁，而是在编译期打了 108 个补丁，覆盖 canvas、WebGL、音频、字体、WebRTC、CDP 输入行为这些检测点，声明能通过 Cloudflare Turnstile、FingerprintJS 等 50 多个检测站点。Python 和 JavaScript 的 API 与 Playwright 保持一致，换一行 import 就能跑。

爬虫和自动化在反爬严格的站点上会用到它，具体用法边界得自己把握。

### 2.6 Reloc

[Reukix/Reloc](https://github.com/Reukix/Reloc) ｜ 本期 #14 ｜ 周增 2319⭐ ｜ 总星 4.9k ｜ 建于 2026-11

**iPhone 与 iPad 上不需要电脑的定位模拟工具，走的是本机虚拟外设。**

它在系统里创建一个虚拟外设端点，做完 iAP2 同步和 MFi-v3 鉴权后直接灌 NMEA 报文，系统就把它当成一个真实 GPS 外设。因此不用连电脑、不用配对文件、不用代理回环，蜂窝网络下也能单机使用。功能上有选点定格、贴路轨迹、手绘路线、GPX 导入导出和虚拟摇杆。

::: warning 停更

作者在 README 顶部写明项目已停止更新，原因是倒卖和灰黑产滥用，之后不再适配新系统、也不再提供支持。它只适合开发调试，别拿去做打卡签到这类用途。

:::

### 2.7 tailcat

[tailscale/tailcat](https://github.com/tailscale/tailcat) ｜ 本期 #17 ｜ 周增 1939⭐ ｜ 总星 12.1k ｜ 建于 2024-10

**Tailscale 官方出的 netcat：只借数据面，不碰控制面。**

它复用 Tailscale 的 magicsock 做点对点 WireGuard 加密隧道，用 DERP 节点打洞、打不通时兜底转发，但不需要 Tailscale 账号，也不改本机路由和 DNS。一端起 listener 拿到一个短地址，另一端拿地址连上来就能传文件或接管道，连接信息怎么交换由你自己决定。Linux、macOS、Windows 都有单文件二进制，还有一个编译成 WASM 的网页版可以和命令行互通。

临时跨机传文件、穿内网又不想部署整套 Tailscale 的场景挺合适。

### 2.8 ego-lite

[citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) ｜ 本期 #18 ｜ 周增 1875⭐ ｜ 总星 26.4k ｜ 建于 2026-04

**给 AI Agent 单独划工作空间的浏览器。**

agent 的网页任务跑在独立的 Space 里，你继续在自己的标签页里操作，不会被抢走窗口；agent 通过 `ego-browser` 技能直接使用你已经登录的会话，省掉重新登录和搬 cookie 的麻烦。官方把它和 browser-use 这类桥接工具对比：那些方案要另开一个浏览器去驱动，登录态带不过去，还会和你抢控制权。目前支持 macOS 和 Windows，Linux 在路线图上。

![ego lite 的界面示意](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/18-ego-lite-banner.png)

### 2.9 xnulinux

[AFK-surf/xnulinux](https://github.com/AFK-surf/xnulinux) ｜ 本期 #19 ｜ 周增 1826⭐ ｜ 总星 5.7k ｜ 建于 2026-11

**把 macOS 内核当内核模块加载进 Linux，直接跑 macOS 用户态。**

它从 Apple 公开的源码编译 XNU，做成 `xnu.ko` 插进未修改的 arm64 Linux 内核；XNU 自己管 CPU 和 MMU，macOS 进程与 Linux 进程在同一批核上原生并行，中间没有虚拟机。内存、定时器、文件、网络和 GPU 由 Linux 通过 `fki.ko` 借出去。README 演示了在 stock Ubuntu 上 `insmod` 之后启动 macOS 27 桌面，Safari、Finder 正常用，也能在 DGX Spark 上跑起来。

实验性质很重，别指望拿它当生产力环境。

![macOS 与 Linux 用户态并排运行](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/19-xnulinux-macos-linux.jpg)

### 2.10 mcp-for-blender

[ahujasid/mcp-for-blender](https://github.com/ahujasid/mcp-for-blender) ｜ 本期 #20 ｜ 周增 1622⭐ ｜ 总星 37.4k ｜ 建于 2025-03

**用自然语言驱动 Blender 的 MCP 插件，原名 blender-mcp。**

装一个 Blender 插件加一段 MCP 配置，就能让 Claude、Codex 这类客户端直接建模型、搭场景、调材质、出渲染，配合视口截图来回改。项目最近从 `blender-mcp` 改名成 `mcp-for-blender`，PyPI 包名跟着变，但旧配置不用动，`uvx blender-mcp` 还能跑。它是第三方项目，和 Blender 基金会没有关系。

![MCP for Blender 在 Codex 里与视口并排工作](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261206/20-mcp-for-blender-codex.png)

## 3. 本期观察

**AI Agent 工具包揽了新面孔。** 10 个新上榜项目里，forma、llm.asm、opengame、nvdriver、ego-lite、CloakBrowser 都能直接归到「给 agent 干活」这一类：建模、跑模型、做游戏、驱动显卡、开浏览器、过反爬。剩下几个也多少沾边，tailcat 是给 agent 搭通道的那类基础设施，mcp-for-blender 干脆就是 agent 的 3D 入口。

**形态在往「小、本地、可嵌入」走。** 没有一个大而全的平台，全是单体工具加一层 agent 接口（MCP、Skill、CLI）。forma 用 1.7MB 的二进制替 953MB 的 Blender，tailcat 是一个静态二进制，llm.asm 干脆零依赖。本地优先、自带 key、不订阅，是这批项目的共同口号。

**门槛抬高了，中段项目被挤出去。** 第 20 名的周增从上期 ~~1005~~ 1622，第 10 名从 ~~2031~~ 3428，整榜周增总量 6.85 万对 5.92 万。头部反而在退潮：前三名合计 ~~22995~~ 17986，dsh-Go 自己从 ~~9957~~ 6925。上期的 #10 VIctory、#13 baidu/Unlimited-OCR 这周都没留住位置。

```mermaid
graph LR
    A[AI Agent 工具扎堆头部] --> B[新库首周 3-6k 星]
    B --> C[第 20 名门槛 1005 到 1622]
    C --> D[上期中段项目掉出]
    D --> E[本期换血 10/20]
```

**建库到上榜的时间越来越短。** forma 12 月 4 日建库，3 天 9.4k 星；nvdriver 12 月 2 日建库，5 天 6.9k；Reloc 11 月 29 日建库，8 天 4.9k。这批项目的传播靠社区转发和 agent 生态互相推荐，起量速度和两年前完全不是一个量级。

## 4. 数据说明

本期数据取自 OpenGithubs 维护的 GitHub 周榜，统计窗口是 2026.12.01 到 2026.12.06，每周一更新，取这一周新增 star 最多的 20 个项目。表里的「上期 #N」是跟 2026.11.24–11.29 那一期对比出来的名次，没有名次的才是本期新上榜。

按周增星排序，天然偏爱基数小的新库：一个刚建三天的项目，几千星就能排进前十；一个几十万星的老项目，一周涨两千可能连榜都上不了。总星是发布时点的快照，榜单用 k 为单位做了约数处理，看趋势即可，别当精确值。

各项目的介绍来自仓库自己的 README，配图也取自 README 里的示意图。CloakBrowser 的演示图所在图床访问不了，nvdriver、tailcat、Reloc 则只有横幅或图标类的图，这四项就没有配图。榜单与历史归档见文末脚注[^rank][^archive]。

[^rank]: GitHub 周榜：https://github.com/OpenGithubs/github-weekly-rank

[^archive]: 历史归档按 `年/月/20261130.md` 这样的路径存放，例如上一期：https://github.com/OpenGithubs/github-weekly-rank/blob/main/2026/11/20261130.md
