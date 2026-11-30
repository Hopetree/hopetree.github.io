# GitHub 周榜解读 · 2026.11.24–11.29

这一期（2026.11.24–11.29）的热度整体退了一档：20 个席位合计周增 59186⭐，只有上期 13.5 万的四成多。换手 8 席，新面孔里《GTA 6》一个话题就占了两个。

## 1. 本期速览

- **榜首没换，量掉了一半**：[ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) 连续第二周第一，周增从上期的 ~~23790~~ 9957⭐。
- **换手 8 席**：8 进 8 出，比上期的 11 个少三个；留榜的 12 个项目里有 7 个名次反而上升。
- **新面孔里跑得最快的是追《GTA 6》的站点**：[4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) 建仓不到一周，周增 2710⭐ 排到第 8。

| 排名 | 项目 | 周增⭐ | 总星 | 状态 |
|:---:|:---|---:|:---:|:---|
| 1 | [ccch1mneyyy/dsh-Go](https://github.com/ccch1mneyyy/dsh-Go) | 9957 | 32.6k | 上期 #1 |
| 2 | [erkamyaman/rust-anything](https://github.com/erkamyaman/rust-anything) | 6829 | 10.1k | 上期 #8 |
| 3 | [heydamir/unslop](https://github.com/heydamir/unslop) | 6209 | 22.2k | 上期 #4 |
| 4 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 5717 | 16.8k | 上期 #9 |
| 5 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 4390 | 13.2k | 上期 #14 |
| 6 | [kunkundi/crossdesk](https://github.com/kunkundi/crossdesk) | 3366 | 8.4k | 上期 #19 |
| 7 | [facebook/astryx](https://github.com/facebook/astryx) | 2791 | 33.3k | 上期 #3 |
| 8 | [4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) | 2710 | 5.5k | icon:star 新上榜 |
| 9 | [cursor/plugins](https://github.com/cursor/plugins) | 2247 | 19.7k | 上期 #12 |
| 10 | [Marvisak/VIctory](https://github.com/Marvisak/VIctory) | 2031 | 13.2k | icon:star 新上榜 |
| 11 | [anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) | 2021 | 9.4k | icon:star 新上榜 |
| 12 | [dream-num/univer](https://github.com/dream-num/univer) | 1532 | 31.9k | 上期 #5 |
| 13 | [baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) | 1500 | 32.8k | icon:star 新上榜 |
| 14 | [DuarteSantos8/openGym](https://github.com/DuarteSantos8/openGym) | 1318 | 24.2k | 上期 #13 |
| 15 | [vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) | 1194 | 36.5k | icon:star 新上榜 |
| 16 | [wheresryan22/anatomy](https://github.com/wheresryan22/anatomy) | 1126 | 29.4k | 上期 #17 |
| 17 | [EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) | 1114 | 4.2k | icon:star 新上榜 |
| 18 | [patch-gg/pixelfx](https://github.com/patch-gg/pixelfx) | 1110 | 9.4k | 上期 #18 |
| 19 | [Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) | 1019 | 36.4k | icon:star 新上榜 |
| 20 | [guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) | 1005 | 28.8k | icon:star 新上榜 |

## 2. 本周新上榜

### 2.1 portwatch-vi

[4lwayz/portwatch-vi](https://github.com/4lwayz/portwatch-vi) ｜ 本期 #8 ｜ 周增 2710⭐ ｜ 总星 5.5k ｜ 建于 2026-11

**把「《GTA 6》到底能不能在 PC 上跑」做成了一块每 3 小时刷新一次的实时看板。**

首页是一条总进度条，指向目前最接近成功的那条线，下面每个项目一张卡片：自己的进度条、里程碑阶梯（可执行文件跑起来 25、出第一帧 40、进主菜单 55、进入游戏世界 70、30 FPS 85、稳定 100）、基础工作的拆解占 0–25%，再写清楚已经能跑什么、卡在哪一步。数据靠一个 scout 脚本刷：星数、提交、最近七天的活动，仓库 404 或 451（DMCA 屏蔽）都会被标出来；新项目从 GitHub / GitLab 搜索、Hacker News、Bluesky、Mastodon、Lemmy 里捞，同时盯着 Take-Two 和 Rockstar 的 DMCA 记录。站点本身是纯静态的 GitHub Pages，另带一个到「缺失的可执行文件」预期发布时间的倒计时，和一页假下载警告。

::: tip 边界

这里追踪的是社区对泄露的 Xbox 版构建所做的重编译与模拟尝试。站点不托管、也不链接任何游戏文件、密钥或可执行文件，只做状态统计。

:::

### 2.2 VIctory

[Marvisak/VIctory](https://github.com/Marvisak/VIctory) ｜ 本期 #10 ｜ 周增 2031⭐ ｜ 总星 13.2k ｜ 建于 2026-11

**用一个 Rust 写的平台替身，把《GTA 6》的 Xbox 版代码原样跑在 Windows 上——眼下 1 帧每秒。**

游戏主机的 x86-64 代码一行不改，直接跑在 VIctory 自己的进程里，它补的是底下那层：加载器、运行时服务、文件与流式读取、手柄输入、音频、D3D12 绘制，以及把主机的 GPU 代码重新编译成 DXIL——24387 个着色器程序里已经翻完两万四千多个，剩下不到 300 个。

仓库自己标注的进度截至 2026-11-25：开机、菜单 30 fps、过场动画、读进世界，一路能走到序章，画面是完整显示的；世界里只有 0.9–1.0 秒一帧，光追阴影和间接光还没做。测试只有一台机器，Windows 11 加 RX 6700 XT 12GB，进世界要吃掉约 33GB 的 Windows 提交内存和 10GB 显存。GPL-3.0。

离「能玩」还很远，它更像一份公开的移植工程笔记。

### 2.3 ai-pose-gallery-zh

[anhao/ai-pose-gallery-zh](https://github.com/anhao/ai-pose-gallery-zh) ｜ 本期 #11 ｜ 周增 2021⭐ ｜ 总星 9.4k ｜ 建于 2026-10

**把日文的 AI 绘画姿势、服装、人像三个参考库翻成中文合成一个站，再配一个三合一角色合成台。**

1439 组姿势（素体白模和深度图各一张）、3224 套服装、1499 位人像，合起来 6162 条中文元数据、12022 张图，纯静态托管，能离线浏览。合成台里挑「人像 + 服装 + 姿势」拼成配方，导出 1800×1200 的参考拼图，12 种画风预设自动组装中英文提示词，出图直接接 Gemini、GPT Image、通义万相、豆包和本地 ComfyUI 五家。

同一份代码还能当 ComfyUI 自定义节点用：克隆进 `custom_nodes`，画布右键菜单里多出四个节点，直接吐姿势图、服装图、人像图和三合一拼图，附带组装好的提示词。

![中文版三合一角色合成台](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261129/11-ai-pose-gallery-zh-preview.jpg)

::: warning 分级

图库里有 18+ 的素体与内衣参考，默认用「安全模式」隐藏；素材版权归原作者，仓库只做翻译与整理，README 明确禁止打包倒卖。

:::

### 2.4 Unlimited-OCR

[baidu/Unlimited-OCR](https://github.com/baidu/Unlimited-OCR) ｜ 本期 #13 ｜ 周增 1500⭐ ｜ 总星 32.8k ｜ 建于 2026-06

**百度把 OCR 往「无限长文档」推的一步：让解码开销不随页数增长。**

10 月底发布的 Unlimited OCR 2 用了一个叫 SR-SWA 的稀疏参考滑动窗口注意力，把超长序列里的文本-视觉交互压到固定大小的工作参考（比如 512 token），于是每步解码的延迟和显存基本恒定，不再随文档变长二次膨胀。官方的说法是在几十页的 MPDocBench 和上百页的 MarathonDocBench 上都拿到了 SOTA，11 月中已经上了百度智能云。

推理支持 Transformers 直跑和 SGLang 服务化，后者是推荐路线；官方测试环境是 NVIDIA A800-80GB，权重在 Hugging Face 和 ModelScope 都能拿到，vLLM 也接了。

![Unlimited OCR 2 概览](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261129/13-unlimited-ocr-overview.png)

### 2.5 vorssaint-utils

[vorssaint/vorssaint-utils](https://github.com/vorssaint/vorssaint-utils) ｜ 本期 #15 ｜ 周增 1194⭐ ｜ 总星 36.5k ｜ 建于 2026-06

**一个菜单栏图标，顶掉一串 Mac 上通常要分开买的付费小工具，而且可以只装要用的那几个。**

分应用音量（能推到 100% 以上）、真正的系统监控（温度、占用、内存压力）、窗口吸附、Dock 预览、剪贴板历史、文本片段、文件暂存架、卸载器、应用切换器，都收在同一个面板里。安装时按预设挑或者逐个勾，卸掉的功能会停止加载并从界面消失，重装还能恢复原来的设置。

要 macOS 14 以上加 Apple Silicon，免账号、无遥测、无订阅。设置能导出到另一台 Mac，也能放进 dotfiles。

![Vorssaint 的功能中心](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261129/15-vorssaint-utils-features-hub.png)

### 2.6 fast-anything

[EL4CTEO/fast-anything](https://github.com/EL4CTEO/fast-anything) ｜ 本期 #17 ｜ 周增 1114⭐ ｜ 总星 4.2k ｜ 建于 2026-11

**不重写整个项目，只把最慢的那 5% 交给编码 Agent 翻成 Rust，然后证明行为没变。**

一条 `fast-anything go --agent claude -- python app.py` 串起整套流程：`scan` 先剖析并按耗时和可移植性排队，`port` 录下真实调用、生成只放这个函数的 Rust crate 和任务说明，`verify` 把最多 500 条录制连边界用例（NaN、±inf、-0.0、空输入、非 ASCII）一起回放比对。每第 5 条调用不对 Agent 公开，免得它针对看到的样本做特判；全部对上才启用，单次更慢的端口也不启用。

Python、JS/TS、Ruby、Java、Kotlin、Go、PHP、C/C++、C#、R 都支持，Android 只剖析不改写。示例里 Python 的模糊去重从 4.91 秒降到 42 毫秒，C 的 mandelbrot 从 431 毫秒降到 127 毫秒。

![fast-anything 运行演示](https://cdn.jsdelivr.net/gh/Hopetree/blog-img@main/2026/gh-weekly-rank/20261129/17-fast-anything-demo.gif)

### 2.7 Open-Generative-AI

[Anil-matcha/Open-Generative-AI](https://github.com/Anil-matcha/Open-Generative-AI) ｜ 本期 #19 ｜ 周增 1019⭐ ｜ 总星 36.4k ｜ 建于 2023-05

**一个能自己部署的 AI 图像与视频工作台：14 个 studio、600 多个模型，自带 API key 就能跑。**

Next.js 单仓，共享一套 studio 组件库，可以当网页跑、用 Electron 装成桌面应用，或者 Docker 自托管。图像、视频、音频、唇形同步、Cinema、剪辑、工作流这些模块都在同一套界面里，模型走 Muapi（Flux、Nano Banana、Kling、Sora、Veo、Seedream 之类）。首次使用要填 Muapi 的 key，只存在浏览器 localStorage；只用本地模型的话可以跳过这一步。

仓库建于 2023 年，这次是旧项目重新上榜。它对外的卖点是「无内容过滤 + 自托管 + 不订阅」，这三样凑在一起，需求端一直有人接着。

### 2.8 watermarks-remover

[guillaumemeyer/watermarks-remover](https://github.com/guillaumemeyer/watermarks-remover) ｜ 本期 #20 ｜ 周增 1005⭐ ｜ 总星 28.8k ｜ 建于 2026-08

**给 Agent 的一个技能：把 AI 生成的痕迹从你自己拥有版权的内容里洗掉，文本和文件两条线都管。**

处理分三层。A 层用确定性脚本清不可见 Unicode——零宽字符、异体空格、双向控制符、tag 字符；B 层对付统计式文本水印（token 采样那一类，比如 SynthID-Text 和 Kirchenbauer 绿名单），靠 Agent 改写配合可选的 `rewrite_text.py`；文件层剥 C2PA、EXIF、XMP 和文档属性，覆盖 PNG、JPEG、WebP、AVIF、HEIC、PDF、DOCX、XLSX、PPTX、EPUB、MP4、MP3、FLAC 一长串格式。

技能本身不含代码，通过 HTTP 调本地一个只依赖标准库的 Python 服务（默认 `127.0.0.1:8765`），一条 `install_skill.py` 装进 Claude Code、Codex、Cursor 或 Cowork。作者把范围写得很清楚：只处理你自己拥有的内容；B 层是概率性的改写，不保证每个检测器都认。

## 3. 本期观察

**这一期是回落周。** 20 名合计周增 59186⭐，上期是 134750⭐，只剩四成多；前十名占 78.1%，头部四席占 48.5%，比上期的 58.7% 还散了些。入榜门槛从 ~~1864~~ 1005 星——上周要近两千星才能垫底，这周一千星就够。

**榜单的一小半在服务编码 Agent。** watermarks-remover 是 Agent 技能，fast-anything 是 Claude Code 插件加 MCP server，ai-pose-gallery-zh 带 ComfyUI 节点和五家生图 API 直连；再加上留榜的 dsh-Go、unslop、stitch-skills、cursor/plugins、anatomy，二十个位置里明确的就有七个，Open-Generative-AI 也自带 MCP 与 CLI。这周新项目的默认形态不太像应用，更像给某个 Agent 加的一层能力。

**《GTA 6》从单个项目长成了一个话题。** 上周 Leonida 两天涨 2.4 万星然后仓库消失；这周换成两个互不相同的形态：PortWatch VI 只做追踪和评分，VIctory 真在写移植。它们绕不开同一件事——泄露的主机版构建，也绕不开同一家公司。榜单给得了热度，热度之后的事不归它管。

**「重写」被拆成了两派。** 上周的 rust-anything 主张一块块把整个应用换成 Rust，这周的 fast-anything 反过来只换最慢的 5%；两边最关键的手法却一样：录下真实调用，逐条比对，对不上就不启用。同一周里两个仓库从正反两面回答同一个问题。

## 4. 数据说明

榜单来自 OpenGithubs 维护的 GitHub 周榜，本期的统计窗口是 2026.11.24–11.29，每周更新一期。排名按这一周的星标增量排序，不是总星，也不是活跃度。

这种口径天然偏爱刚发布、刚踩中热点的项目：老项目再稳，一周也难涨几千星；新项目撞上话题，三四天就能进前十。表里的总星是发布时点的快照，按 k 取整过，所以 32.6k 和 32.8k 看着挨着，实际差着两百多颗。

状态列对比的是上一期（2026.11.18–11.23）。项目介绍来自各仓库自己的 README，README 里没写的东西，这里没有补。

[^src]: 榜单出处：<https://github.com/OpenGithubs/github-weekly-rank>，本期归档 `2026/11/20261130.md`，上一期为 `2026/11/20261124.md`。
