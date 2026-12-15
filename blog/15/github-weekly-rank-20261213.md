# GitHub 周榜解读 · 2026.12.08–12.13

这一期（2026.12.08–2026.12.13）的 GitHub 周榜换血比上周更彻底：20 个席位里 12 个是新面孔，而且这批新项目干的事出奇地集中——把另一个系统的应用，搬到你的屏幕上。

## 1. 本期速览

- **榜首**：gamingwithhomie/larp 一周涨 10863⭐，总星 16.4k，等于三分之二的星标是这七天攒的。
- **新上榜**：12 个，比上期多 2 个；上期 20 个项目这期只剩 8 个还在榜上。
- **最猛的新项目**：tiann/iDroid 12 月 11 日建库，两天多冲到第 3，周增 5180⭐。

| 排名 | 项目 | 周增⭐ | 总星 | 状态 |
|------|------|--------|------|------|
| 1 | [gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) | 10863 | 16.4k | icon:star 新上榜 |
| 2 | [wrong-nebula/forma](https://github.com/wrong-nebula/forma) | 9815 | 19.2k | 上期 #6 |
| 3 | [tiann/iDroid](https://github.com/tiann/iDroid) | 5180 | 9.9k | icon:star 新上榜 |
| 4 | [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | 4398 | 23.8k | icon:star 新上榜 |
| 5 | [HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) | 4160 | 6.5k | icon:star 新上榜 |
| 6 | [mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) | 3554 | 7.2k | icon:star 新上榜 |
| 7 | [heydamir/unslop](https://github.com/heydamir/unslop) | 2967 | 29.5k | 上期 #3 |
| 8 | [mksglu/context-mode](https://github.com/mksglu/context-mode) | 2853 | 37.7k | icon:star 新上榜 |
| 9 | [andrewyng/openworker](https://github.com/andrewyng/openworker) | 2605 | 23.3k | icon:star 新上榜 |
| 10 | [skuza-oss/vodka](https://github.com/skuza-oss/vodka) | 2006 | 5.4k | icon:star 新上榜 |
| 11 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | 1790 | 13.6k | 上期 #7 |
| 12 | [cursor/plugins](https://github.com/cursor/plugins) | 1750 | 23.6k | 上期 #13 |
| 13 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 1628 | 23.9k | 上期 #2 |
| 14 | [Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) | 1437 | 4k | icon:star 新上榜 |
| 15 | [openai/mcpfs](https://github.com/openai/mcpfs) | 1325 | 3.9k | icon:star 新上榜 |
| 16 | [QuixiAI/nvdriver](https://github.com/QuixiAI/nvdriver) | 1299 | 8.2k | 上期 #11 |
| 17 | [JenkinWoo/sheeridVerify](https://github.com/JenkinWoo/sheeridVerify) | 1251 | 6.2k | icon:star 新上榜 |
| 18 | [trycua/cua](https://github.com/trycua/cua) | 1241 | 35.6k | icon:star 新上榜 |
| 19 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 1208 | 17.9k | 上期 #9 |
| 20 | [citrolabs/ego-lite](https://github.com/citrolabs/ego-lite) | 1201 | 27.6k | 上期 #18 |

## 2. 本周新上榜

### 2.1 larp

[gamingwithhomie/larp](https://github.com/gamingwithhomie/larp) ｜ 本期 #1 ｜ 周增 10863⭐ ｜ 总星 16.4k ｜ 建于 2026-12

**LarpCity：把 Xbox Series 游戏原生跑在 Windows 上的兼容层，从 VIctory 改出来的分支。**

它从你自己准备的游戏文件启动，不走模拟器，直接调 Windows 的 D3D12 和显卡；启动脚本按显存分档，8–12GB 用 `series-s`，16GB 以上用 `series-x`，第一次进游戏要等顶部着色器编译跑到 100% 才能操作。除了能跑，它还补了一堆主机上没有的东西：键鼠与手柄热切换、DualSense 自适应扳机、DLSS/FSR 与帧生成、11 种界面语言、mods 加载器，以及一个 `nv-profile` 命令直接调 NVIDIA 的着色器堆大小。仓库里不含任何游戏文件，只有兼容层代码。

适合手里有正版游戏、又想在 PC 上把画质和帧率榨干的人。

### 2.2 iDroid

[tiann/iDroid](https://github.com/tiann/iDroid) ｜ 本期 #3 ｜ 周增 5180⭐ ｜ 总星 9.9k ｜ 建于 2026-12

**让 iOS 以一个普通 App 的身份跑在 Android 上，不 root、不刷机、不做 CPU 模拟。**

Android 和 iPhone 都是 arm64，所以它只换内核：一个叫 `ikernel` 的小程序用 seccomp 截下 iOS 的系统调用，代替 XNU 应答；每个 iOS 进程就是 App 沙箱里的一个 Linux 进程。图形上，支持的 GPU 会把 Metal 翻成 Vulkan，跑不动就退回 CPU 渲染，官方说最高能到 120 帧。共享 `.ipa` 文件就能装到 iOS 桌面，App Store 下载的加密包不行。

::: tip 门槛

需要 arm64 且带 LSE 原子指令的处理器、6GB 以上内存（推荐 8GB）、50GB 空闲存储；固件固定为 iPhone 14 的 iOS 27.2.1，首次启动要从 Apple 服务器拉约 11GB。作者标注仍是开发中版本；想在 arm64 Linux 或 Apple Silicon 上跑，也有 Docker 镜像。

:::

### 2.3 LangBot

[langbot-app/LangBot](https://github.com/langbot-app/LangBot) ｜ 本期 #4 ｜ 周增 4398⭐ ｜ 总星 23.8k ｜ 建于 2022-12

**把 AI Agent 塞进各种聊天软件的多平台机器人框架。**

Discord、Telegram、Slack、LINE、QQ、微信、企业微信、飞书、钉钉都有官方适配，社区还补了 KOOK、Matrix 这些。后台是一个 Web 控制台，能在画布上编排工作流、接知识库做问答、装插件，也能把 Dify、n8n 里搭好的流程接过来。部署从一行安装脚本到 Docker Compose、Kubernetes 都有，不想自己运维可以用它的云版本。

适合给社群做答疑机器人，或者把内部文档问答搬进 Slack、飞书。

![LangBot 的后台界面，工作流编辑、调试对话与监控](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/4-langbot-overview.png)

### 2.4 Game-Anything

[HKUDS/Game-Anything](https://github.com/HKUDS/Game-Anything) ｜ 本期 #5 ｜ 周增 4160⭐ ｜ 总星 6.5k ｜ 建于 2026-12

**让 coding agent 把任何知识点做成能玩的浏览器游戏。**

思路是边玩边学：你说想学什么，agent 用仓库里的 `ga` 工具链把规则写进游戏——排序算法变成仓库调度，和弦功能变成街头乐队，法庭证据规则变成 objection 小游戏。仓库自带 16 个成品游戏和一套模板，12 月 13 日又补了 84 个离线美术素材，做出来的作品能导出成单个文件，老师发给学生离线就能玩。同一批游戏还是 agent 的训练环境，可以拿来跑强化学习。

给课堂做材料，或者自己想换个方式啃概念，都用得上。

![Game-Anything 从需求到发布的流程](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/5-game-anything-workflow.webp)

### 2.5 WSM

[mxhm11cr/WSM](https://github.com/mxhm11cr/WSM) ｜ 本期 #6 ｜ 周增 3554⭐ ｜ 总星 7.2k ｜ 建于 2026-12

**Windows Subsystem for macOS：像 WSL 一样，把 macOS 应用单独开到 Windows 桌面上。**

后台跑一个虚拟化的 macOS 运行时，前台每个 Mac 应用都是独立窗口，有自己的任务栏图标和真实菜单栏，还能共享剪贴板、访问 Windows 盘符；空闲时运行时会挂起。它带 38 个内置系统应用，也支持直接打开 `.dmg`、`.pkg`，Xcode 和 iOS 模拟器是重点照顾的场景。x64 走硬件虚拟化，Windows on ARM 则靠软件模拟，会慢不少。

作者标了仍在开发中：AMD 和 ARM64 的真机验证还有限，跑 iOS 模拟器建议整机 16GB 内存起。

![Xcode 在 Windows 桌面上的样子](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/6-wsm-xcode.png)

### 2.6 context-mode

[mksglu/context-mode](https://github.com/mksglu/context-mode) ｜ 本期 #8 ｜ 周增 2853⭐ ｜ 总星 37.7k ｜ 建于 2026-02

**给 11 种 coding agent 用的本地插件，把工具输出挡在上下文窗口之外。**

agent 读文件、跑命令、抓网页的结果先进本地沙箱，全文落到 SQLite 索引里，只把它要的那一段返回。它给的数据是：36 组 10KB 以上原始输出的中位数省掉 99.4% 的字节；一次完整调试会话从 281KB 压到 3.2KB。还有一个 Code Mode——让 agent 写脚本去查，只把脚本打印的结果送回上下文。索引存在 `~/.context-mode`，零遥测，装完可以离线用。

适合天天和上下文上限、压缩时机较劲的人。

![Context Mode 的定位与省流数据](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/8-context-mode-hero.png)

### 2.7 openworker

[andrewyng/openworker](https://github.com/andrewyng/openworker) ｜ 本期 #9 ｜ 周增 2605⭐ ｜ 总星 23.3k ｜ 建于 2026-07

**挂在 andrewyng 账号下的桌面 AI 同事：一个 App，外加一套 agent harness SDK。**

桌面端能读本地文件夹、连 GitHub / Slack / 日历，把会议记录整理成一页 brief、审代码依赖、跑定时周报；模型可以自带 key，也可以走 Ollama 这类本地服务。它对权限做得比较重：危险操作永远要人批，一次批准可以升级成常驻规则，每次工具调用都记下是谁批的、为什么批，命令还能关进 NVIDIA OpenShell 沙箱里跑。SDK 用 TypeScript，底层是 Rust 引擎，可以嵌进自己的桌面或 Web 应用。

想给团队配一个能干活的 agent、又不放心让它乱动文件的人，可以看看。

![OpenWorker 桌面端的工作方式](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/9-openworker-flow.png)

### 2.8 vodka

[skuza-oss/vodka](https://github.com/skuza-oss/vodka) ｜ 本期 #10 ｜ 周增 2006⭐ ｜ 总星 5.4k ｜ 建于 2026-12

**从 larp 分出来的另一个 Xbox 兼容层分支，主打帧率和省心。**

同样是自备游戏文件，但力气花在「装上就能玩」：带图形化启动器，一键下载 D3D12、DLSS、Streamline、FSR、SDL3 这些运行时；PC Setup 页逐项检查页面文件、双显卡分配、硬件加速 GPU 调度、驱动版本和显存设置，能一键修的直接修掉，还支持从 LarpCity 导入存档。RTX 是主要测试平台，RDNA 2 以上算实验性支持，缺 mesh shader 的老卡可能出现物件丢失。

同源的另一个分支这周排第 1，两边选一个折腾就行。

### 2.9 Reims-Go

[Nwflower/Reims-Go](https://github.com/Nwflower/Reims-Go) ｜ 本期 #14 ｜ 周增 1437⭐ ｜ 总星 4k ｜ 建于 2026-12

**给 reims-vgpu 套的 Windows 图形界面，把 macOS 虚拟机做成点几下就能用的东西。**

装运行时、下载 macOS、建虚拟机、日常开关机都在一个窗口里完成；GPU 加速走 Metal 到 Vulkan 的翻译，让 macOS 里的图形应用吃上 Windows 的独显。和系统打通的部分也做了：剪贴板、共享文件夹、拖拽传文件、中文输入法，SSH 与 VS Code Remote 也能连。安装过程不用敲命令，Recovery 里点一下就开始装。

要求 64 位 Windows 10/11、BIOS 开虚拟化、支持 Vulkan 的独显（推荐 RTX）、16GB 内存和系统盘外 150GB 空间，属于硬件够再上的项目。

![Reims-Go 的虚拟机与引擎界面](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261213/14-reims-go-hero.webp)

### 2.10 mcpfs

[openai/mcpfs](https://github.com/openai/mcpfs) ｜ 本期 #15 ｜ 周增 1325⭐ ｜ 总星 3.9k ｜ 建于 2026-12

**OpenAI 放出的开发演示：把一个或多个 MCP server 挂成只读文件系统。**

挂载之后，MCP 的资源和技能文件就是普通文件，`ls`、`cat` 直接看；每个工具变成一条带命名参数或 JSON 入参的 shell 命令，加 `--help` 还能当手册查。本地用 FUSE 挂，虚拟机里走 vhost-user virtio-fs 共享给 Linux 客户机。多个 server 可以合并挂载，重名工具会带上 server 前缀区分。

作者写得很清楚：这是 demo，没到生产可用。挂载时就会把 server 的目录全拉一遍，慢的或坏的 server 会拖住整个挂载；也只该接自己信任的 server。

### 2.11 sheeridVerify

[JenkinWoo/sheeridVerify](https://github.com/JenkinWoo/sheeridVerify) ｜ 本期 #17 ｜ 周增 1251⭐ ｜ 总星 6.2k ｜ 建于 2026-11

**把 SheerID 验证流程拆开演示的 Node.js 工作台，定位是教学与研究。**

它提供本地 Web 页面、任务队列、浏览器表单操作和状态轮询：填进验证链接和资料后，任务按并发上限排队，默认每 5 秒查一次结果，需要填表时用 Camoufox 驱动浏览器，需要交材料时按原样上传原始文件。工作台本身有访问密码、会话 Cookie、来源检查和写请求令牌，学校、邮箱后缀这些配置每次启动任务时从本地配置读取。

::: warning 边界

README 反复强调只能用于教学、研究和获得授权的流程测试，不得伪造身份、学籍或材料；工具只搬运你自己有权使用的资料，交互式真人验证仍需本人完成。这类项目天然贴着平台规则的红线，动手前先确认授权和当地法规。

:::

### 2.12 cua

[trycua/cua](https://github.com/trycua/cua) ｜ 本期 #18 ｜ 周增 1241⭐ ｜ 总星 35.6k ｜ 建于 2025-01

**给 computer-use agent 准备的一整套「电脑」：桌面、驱动、虚拟机和评测。**

Cua Spaces 把 macOS、Linux 桌面做成一个个 Space 交给 agent，已登录的 Chrome、Slack 可以「传送」进去，人和 agent 各有一个光标同屏干活；Cua Driver 负责在 macOS、Windows、Linux 上操作原生应用，可以通过 CLI、MCP 或 SDK 接；Lume 在 Apple Silicon 上开 macOS / Linux 虚拟机；Cua Bench 用来出题、评测、导出轨迹。个人用 Spaces 免费，Pro 每月 18 美元。

想认真做浏览器之外那部分桌面自动化的人，这套拼图比较完整。

## 3. 本期观察

**兼容层与虚拟化占了新面孔的一半。** 12 个新项目里，larp 和 vodka 把 Xbox Series 游戏跑在 Windows，WSM 把 macOS 应用开成 Windows 窗口，Reims-Go 直接开 macOS 虚拟机，iDroid 把 iOS 塞进 Android 的普通 App 里。五个项目、三个方向，底层是同一件事：换掉内核或图形栈，让另一套系统的用户态代码跑在现有硬件上。上期第 10 名的 VIctory 是这条线的源头之一，这周它的改版 LarpCity 排到第 1，从 LarpCity 又分出去的 VODKA 排第 10。

```mermaid
graph LR
    A[VIctory] --> B[LarpCity]
    B --> C[VODKA]
    A --> D[上期 #10]
    B --> E[本期 #1]
    C --> F[本期 #10]
```

**头部更集中，中段更薄。** 前三名合计从 ~~17986~~ 25858，占全榜比例从 26% 抬到 41%；榜首从 ~~6925~~ 10863。但第 10 名门槛从 ~~3428~~ 2006，第 20 名从 ~~1622~~ 1201，全榜周增总量从 6.86 万降到 6.25 万。这一期不是整体升温，而是少数新库吸走了大部分注意力。

**建库到上榜的时间继续压缩。** 12 个新面孔里 7 个建库不到两周：vodka 一天、iDroid 两天、Game-Anything 五天、larp 和 mcpfs 六天、WSM 与 Reims-Go 九天。上期还在的 dsh-Go、rust-anything、portwatch-vi 这周全都不见了，榜单的记忆只有一周。

**官方实验品和小工具一起上榜。** openai/mcpfs 明确写着「开发者演示、别用于生产」，一周 1325⭐ 排到第 15；上期的 google-labs-code/stitch-skills 这周还在第 19。另一边，独立开发者靠一个具体痛点也能挤进来：context-mode 治上下文膨胀，unslop 治 AI 味界面。中间那种大而全的平台，反而少见。

## 4. 数据说明

本期数据取自 OpenGithubs 维护的 GitHub 周榜，统计窗口是 2026.12.08 到 2026.12.13，每周一更新，取这一周新增 star 最多的 20 个项目。表里的「上期 #N」是跟 2026.12.01–12.06 那一期比出来的名次，没有名次的才是本期新上榜。

榜单按周增星排序，天然偏爱基数小的新库：刚建两天的项目，几千星就能进前三；几十万星的老项目一周涨两千，可能连榜都上不了。总星是发布时点的快照，原榜用 k 做了约数，看量级即可。另外，同源项目分叉后会各自计数，这期 larp 与 vodka 就属于同一支，占两个席位不等于两个独立方向。

各项目的介绍来自仓库自己的 README，配图取自 README 里的示意图。iDroid 的演示图托管在视频站，没能取到；larp、vodka、mcpfs、sheeridVerify 的 README 没有合适的横向截图，cua 只有竖版卡片图，这几项就没有配图。榜单与历史归档见文末脚注[^rank][^archive]。

[^rank]: GitHub 周榜：https://github.com/OpenGithubs/github-weekly-rank

[^archive]: 历史归档按 `年/月/20261207.md` 这样的路径存放，上一期：https://github.com/OpenGithubs/github-weekly-rank/blob/main/2026/12/20261207.md
