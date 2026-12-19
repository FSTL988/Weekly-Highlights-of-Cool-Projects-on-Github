# GitHub 热门项目周报 — 最近一周

**时间窗口：** 2026-12-06 至 2026-12-12（GitHub Trending `since=weekly`）
**查证时间：** 2026-12-12 08:00 CST（Asia/Shanghai）
**口径说明：** 排名以 GitHub 官方 Trending 周榜展示顺序为准；本周增星数直接取自官方榜单页面本身（页面渲染的 "N stars this week"，2026-12-12 00:00 UTC 前后通过浏览器实读）；总星数取自官方榜单页面，抽查与 GitHub API 一致（openworker 23,199、basalt 6,102；Strata 页面 60,671、API 60,673，相差 2 星为实时变动）。同一项目在不同榜单的“本周增星”有小幅差异（抓取时刻不同，数字实时变动）：magnitude 全站 7,587 / Rust 榜 6,347，openui 全站 5,928 / TS 榜 5,893，openworker 全站 2,919 / Python 榜 2,909；各节用该榜单自身的数字。第三方汇总 gittrend.io Week 50（2026 年 12 月 7 日至 13 日，2026-12-11 23:33 UTC 发布，窗口尚未跑满）增星数普遍低于官方口径（如 orca +12.6k，而官方页面为 +18,651），仅作交叉核对。

---

## 本周总览

这一周的主线是 **本地推理接管全站：大模型跑在消费级硬件上**。

1. **全站前五再次全部换人** — 上周前五（formal-math、heretic、Claude-BugHunter、autoclip、last30days-skill）一个不剩；新登顶的是 magnitudedev/magnitude（上周 Rust 榜第一），本地推理三强 magnitude、basalt、Strata 包揽全站前四中的三席。
2. **本周实际增星最多仍是 orca** — stablyai/orca 本周 +18,651 星，总星 175,739，但它在 TS 榜只排第 4、全站第 12，官方排序再次证明不是纯增星排序。
3. **magnitude 一周翻了近一倍** — 上周总星 9,730（Rust 榜第一，+705），本周总星 17,557，全站登顶；Strata 空降全站第四（+9,831，总星 60,671），basalt 全站第二（+3,232）。
4. **Python 榜前五全部换人** — Andrew Ng 团队的 andrewyng/openworker 新登顶；上周 Python 前五全部跌出，heretic、Claude-BugHunter 等上周热门本周未进任何榜单前五。
5. **Go、Java 两榜极冷清** — Go 榜第一 flux2 本周仅 +235 星，Java 榜第一 cassandra 仅 +19 星；两榜前五全是老牌项目回潮，实际增星最多的是 awesome-go（+1,617）和 elasticsearch（+663）。

---

## 1. 全站总榜 Top 5

| # | 项目 | 语言 | 说明 |
|---|------|------|------|
| 1 | magnitudedev/magnitude | Rust | 开源推理引擎：把模型铺到 GPU、内存和 SSD 上跑。本周新增 7,587 星，总星 17,557 |
| 2 | jesdga95/basalt | C++ | 针对 NVIDIA Blackwell 优化的本地推理引擎。本周新增 3,232 星，总星 6,102 |
| 3 | thesysdev/openui | TypeScript | 生成式 UI 开放标准。本周新增 5,928 星，总星 22,767 |
| 4 | Niko1221/Strata | C++ | 消费级硬件上跑大模型：一键安装，支持 Intel、AMD、NVIDIA、Apple。本周新增 9,831 星，总星 60,671 |
| 5 | andrewyng/openworker | Python | Andrew Ng 团队的桌面 AI 助手 + Agent harness SDK。本周新增 2,919 星，总星 23,199 |

紧随其后：stablyai/orca（本周 +18,651，是本周实际增星最多的项目，总星 175,739）、BitterSecurity/Decepticon（本周 +3,337）、Infisical/infisical（本周 +2,610）、jundot/omlx（本周 +1,179）、langbot-app/LangBot（本周 +1,916）、ArnasDon/wacrm（本周 +1,372）、VoltAgent/awesome-design-md（第三方口径本周约 +2.9k）。

项目链接：
- https://github.com/magnitudedev/magnitude
- https://github.com/jesdga95/basalt
- https://github.com/thesysdev/openui
- https://github.com/Niko1221/Strata
- https://github.com/andrewyng/openworker

---

## 2. Python / AI 与数据 Top 5

1. **andrewyng/openworker** — Andrew Ng 团队的桌面 AI 助手：日常工作的 AI 协作者，可自带模型或本地 Ollama 运行；另有 Agent harness SDK 供开发者构建自己的 Agent 应用。本周新增 2,909 星，总星 23,199
   https://github.com/andrewyng/openworker
2. **BitterSecurity/Decepticon** — 面向红队的自主黑客 Agent。本周新增 3,337 星，总星 11,032
   https://github.com/BitterSecurity/Decepticon
3. **jundot/omlx** — Apple Silicon 上的 LLM 推理服务器：连续批处理 + SSD 缓存，macOS 菜单栏管理。本周新增 1,179 星，总星 25,479
   https://github.com/jundot/omlx
4. **langbot-app/LangBot** — 在聊天里干活的 AI Agent：工作流、Agent、知识库编排、插件系统，支持 Discord / Slack / Telegram / 微信等。本周新增 1,916 星，总星 23,014
   https://github.com/langbot-app/LangBot
5. **unslothai/unsloth** — 本地运行和训练 LLM 与扩散模型的 UI：支持 GGUF、MLX、Qwen4、DeepSeek-V4.1 等。本周新增 2,496 星，总星 83,405
   https://github.com/unslothai/unsloth

后面值得注意：hindsightai/hindsight（Agent 记忆，第三方口径本周 +4.5k，总星约 70.4k）、microsoft/agent-framework（构建、编排和部署 AI Agent 的框架）、karpathy/autoresearch（单 GPU 上自动跑研究的 Agent）、google-gemini/gemini-skills、RinDig/icm-architect（第三方口径本周 +3.6k）、figma/mcp-server-guide、forcedotcom/sf-skills（Salesforce 的 Agent 技能合集）。另据第三方口径，microsoft/FreeHand（本周约 +6.2k）是 Python 方向本周增星最多的项目之一，但未进官方 Python 榜前 16。

---

## 3. TypeScript / 前端与 Agent 工具 Top 5

1. **thesysdev/openui** — 生成式 UI 开放标准（上周仅在“值得注意”里，本周冲到 TS 榜第一、全站第三）。本周新增 5,893 星，总星 22,767
   https://github.com/thesysdev/openui
2. **Infisical/infisical** — 开源密钥、证书、访问权限与 AI Agent 安全平台。本周新增 2,610 星，总星 33,769
   https://github.com/Infisical/infisical
3. **ArnasDon/wacrm** — 可自托管的 WhatsApp CRM 模板：共享收件箱、联系人、销售管道、广播、无代码自动化。本周新增 1,372 星，总星 4,397
   https://github.com/ArnasDon/wacrm
4. **stablyai/orca** — 统一管理一队编程 Agent 的平台，用自己的订阅运行（本周实际增星最多，+18,651）。本周新增 18,651 星，总星 175,739
   https://github.com/stablyai/orca
5. **PurpleDoubleD/locally-uncensored** — 桌面一体式本地 AI 工作室：聊天、图片与视频生成、编码 Agent 合一，免费开源，无需 Docker、终端或云端。本周新增 2,244 星，总星 7,981
   https://github.com/PurpleDoubleD/locally-uncensored

后面值得注意：cursor/plugins（上周 TS 榜第五，本周跌出前五）、honojs/hono、ahmedkhaleel2004/gitdiagram（把任意 GitHub 代码库可视化成架构图）、ruvnet/ruflo（多玩家 Agent harness）、koala73/worldmonitor（开源实时全球情报仪表盘）。按第三方口径增星排：pingdotgg/t3code（本周约 +4.7k）未进官方前五。

---

## 4. JavaScript Top 5

1. **jackwener/OpenCLI** — 让任意网站变成你的 CLI：为 AI Agent 自动化已登录的 Chrome，170+ 内置站点适配器 + 通用浏览器原语。本周新增 1,540 星，总星 33,165
   https://github.com/jackwener/OpenCLI
2. **mksglu/context-mode** — 免费本地插件：把工具输出挡在编码 Agent 的上下文窗口之外，沙箱 + SQLite 全文搜索，号称上下文占用减少 99%。本周新增 1,091 星，总星 36,772
   https://github.com/mksglu/context-mode
3. **tt-a1i/archify** — 把想法、计划或代码库变成可交互图表或一页答案：10 种图表类型、架构诊断、故事视频与 PR 漫游，Claude Code 等的 Agent Skill。本周新增 4,584 星，总星 107,930
   https://github.com/tt-a1i/archify
4. **prettier/prettier** — 固执己见的代码格式化工具。本周新增 351 星，总星 52,809
   https://github.com/prettier/prettier
5. **affaan-m/ECC** — Agent harness 性能优化系统：技能、直觉、记忆、安全与研究优先开发（本周 JS 榜实际增星最多）。本周新增 5,302 星，总星 321,347
   https://github.com/affaan-m/ECC

后面值得注意：DietrichGebert/ponytail（上周 JS 榜实际增星最多，本周第三方口径约 +2.6k，总星约 209.0k）、coreyhaines31/marketingskills（Claude Code 营销技能包）、eslint/eslint、chartjs/Chart.js（上周 JS 榜第二）。

---

## 5. Rust / 系统工具 Top 5

*magnitude 蝉联 Rust 榜第一；rustdesk 连续第二周第五*

1. **magnitudedev/magnitude** — 开源推理引擎：把模型铺到 GPU、内存和 SSD 上，在普通 Mac 和 PC 上跑，支持 Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU（上周 Rust 榜第一，本周冲到全站第一）。本周新增 6,347 星，总星 17,557
   https://github.com/magnitudedev/magnitude
2. **dmtrKovalenko/fframes** — 真正快速的程序化视频渲染框架。本周新增 1,789 星，总星 6,777
   https://github.com/dmtrKovalenko/fframes
3. **laravel/rust-framework** — Laravel 的 Rust 实现：面向雄心勃勃应用的全栈 Web 框架。本周新增 349 星，总星 1,287
   https://github.com/laravel/rust-framework
4. **grapedjuice/ytm-rs** — 快速原生 YouTube Music 桌面应用：Windows、macOS、Linux，Rust 编写，无 Electron，同步卡拉 OK 歌词、30 个主题。本周新增 1,507 星，总星 4,310
   https://github.com/grapedjuice/ytm-rs
5. **rustdesk/rustdesk** — 开源远程桌面应用，自托管的 TeamViewer 替代品（连续第二周第五）。本周新增 1,575 星，总星 134,684
   https://github.com/rustdesk/rustdesk

后面值得注意：flectar/mail（从零为速度打造的原生邮件客户端）、trycua/cua（computer-use 2.0 开源驱动与沙箱）、google/comprehensive-rust（Google Android 团队用的 Rust 课程）、zed-industries/gpui（GPU 加速的 Rust UI 框架）、vectordotdev/vector。

---

## 6. Go / 云原生与 AI 服务 Top 5

*与上周完全不同的前五：上周前五（agentmesh、gortex、tailcat、grafana、netdata）全部跌出；本周 Go 榜整体偏冷，第一名一周仅增 235 星*

1. **fluxcd/flux2** — 面向 Kubernetes 的开放可扩展持续交付方案，GitOps 工具集驱动。本周新增 235 星，总星 8,791
   https://github.com/fluxcd/flux2
2. **rancher/rancher** — 完整的容器管理平台。本周新增 350 星，总星 26,437
   https://github.com/rancher/rancher
3. **GopeedLab/gopeed** — 快速现代下载器：HTTP、BitTorrent、Magnet、HLS、FTP、ed2k，跨平台，Go + Flutter。本周新增 984 星，总星 29,668
   https://github.com/GopeedLab/gopeed
4. **avelino/awesome-go** — Go 框架、库与软件精选清单（本周 Go 榜实际增星最多）。本周新增 1,617 星，总星 199,036
   https://github.com/avelino/awesome-go
5. **istio/istio** — 连接、保护、控制与观测服务。本周新增 39 星，总星 38,582
   https://github.com/istio/istio

后面值得注意：ollama/ollama、helm/helm、grafana/loki、goharbor/harbor、derailed/k9s、syncthing/syncthing、hashicorp/terraform、FiloSottile/age——本周 Go 榜前五之外基本是云原生老牌项目回潮。

---

## 7. Java / Android 与逆向 Top 5

*与上周完全不同的前五：上周前五（kafka、Telegram-Android、PixelBoard、exteraGram、spring-ai-alibaba）中仅 Telegram-Android 留在前五，从第二跌到第四；kafka 跌到第八；本周 Java 榜整体最冷，第一名一周仅增 19 星*

1. **apache/cassandra** — 开源事务型分布式数据库：线性扩展、久经考验的容错。本周新增 19 星，总星 10,190
   https://github.com/apache/cassandra
2. **libgdx/libgdx** — 桌面 / Android / HTML5 / iOS Java 游戏开发框架。本周新增 35 星，总星 25,607
   https://github.com/libgdx/libgdx
3. **NotHarshhaa/DevOps-Projects** — 从入门到进阶的真实 DevOps 项目：AWS、Kubernetes、Docker、CI/CD、Terraform、Jenkins 等，带步骤教学。本周新增 79 星，总星 5,745
   https://github.com/NotHarshhaa/DevOps-Projects
4. **TelegramMessenger/Telegram-Android** — Telegram 安卓版源码（上周 Java 榜第二）。本周新增 122 星，总星 30,626
   https://github.com/TelegramMessenger/Telegram-Android
5. **elastic/elasticsearch** — 免费开源的分布式 RESTful 搜索引擎（本周 Java 榜实际增星最多）。本周新增 663 星，总星 79,488
   https://github.com/elastic/elasticsearch

后面值得注意：SeleniumHQ/selenium（上周 Java 榜前五之外，本周第六）、apache/kafka（上周 Java 榜第一，本周第八）、PaperMC/Paper、halo-dev/halo、TeamNewPipe/NewPipe、ghorbelhamdi/buddy-android（本周 +65 星）。

---

## 值得 Xtop 亲自试的 4 个

结合你之前 Star 过的方向（AI/Agent 工具、本地模型、MCP）和你在做的项目：

1. **magnitudedev/magnitude** — 把模型铺到 GPU、内存和 SSD 上跑的本地推理引擎；和你之前看的 DIY 本地 LLM 方案直接相关，上周 Rust 第一、本周全站第一，看看它怎么在普通电脑上跑大模型
2. **jesdga95/basalt** — 针对 NVIDIA Blackwell 优化的本地推理引擎；如果你以后换带 Blackwell 架构显卡的机器，这个值得对照 magnitude 一起看
3. **mksglu/context-mode** — 把工具输出挡在 Agent 上下文之外、号称减少 99% 上下文占用的本地插件；和你给交易平台加 Agent 功能时“别让 Agent 被工具输出淹没”的思路是同一条线
4. **affaan-m/ECC** — Agent harness 性能优化系统，本周 JS 榜实际增星最多（+5,302）；技能、记忆与研究优先开发那套做法，可以对照你交易平台里 Agent 的技能设计

---

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜（python / typescript / javascript / rust / go / java），查证于 2026-12-12 08:00 CST；本周增星数直接取自官方榜单页面本身（"N stars this week"）；总星数来自官方榜单页面，抽查与 GitHub API 一致
- 第三方周榜汇总：gittrend.io/weekly/2026-W50（Week 50，2026 年 12 月 7 日至 13 日，2026-12-11 23:33 UTC 发布，窗口尚未跑满），按增星排序，增星数普遍低于官方页面口径，仅作交叉核对
- 与上期（2026-12-05）对比：全站前五再次全部换人；Python 榜前五全部换人（openworker 新登顶）；TypeScript 榜前五换了四席（仅 orca 留在前五，从第二跌到第四）；JavaScript 榜前五全部换人；Rust 榜 magnitude 蝉联第一、rustdesk 连续第二周第五，其余三席换人；Go、Java 两榜前五全部换人且整体偏冷；主题从“全站大换血 + 技能挑剔化 + Antigravity 生态冒头”变为“本地推理接管全站 + Go/Java 两榜冷清”

*说明：项目自述的性能数字（如上下文缩减、推理速度）均为项目方自家基准，未经第三方复现，导入前建议用自己的工作负载重测。*
