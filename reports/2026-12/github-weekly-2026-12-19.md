# GitHub 热门项目周报 — 最近一周

**时间窗口：** 2026-12-13 至 2026-12-19（GitHub Trending `since=weekly`）
**查证时间：** 2026-12-19 08:00 CST（Asia/Shanghai）
**口径说明：** 排名以 GitHub 官方 Trending 周榜展示顺序为准；本周增星数与总星数直接取自官方榜单页面本身（页面渲染的 "N stars this week"，2026-12-18 23:58 至 23:59 UTC 通过浏览器实读，项目名与说明另经页面文本抓取交叉核对）。同一项目在不同榜单的数字有小幅差异（抓取时刻不同，数字实时变动）：Decepticon 全站总星 19,970 / Python 榜 19,971，Hentai-Park 全站 19,870 / TS 榜 19,872，Argus 全站 26,081 / Rust 榜 26,082，magnitude 全站 22,328 / Rust 榜 22,330，cinetic 全站本周 +1,093 / TS 榜 +1,599；各节用该榜单自身的数字。

---

## 本周总览

这一周的主线是 **Agent 技能与插件全面刷榜，红队 Agent 登顶全站**。

1. **全站前五换了四席** — 上周前五（magnitude、basalt、openui、Strata、openworker）全部跌出前五，magnitude 退到全站第 10；新登顶的是 BitterSecurity/Decepticon（上周 Python 榜第二），其后是成人内容聚合客户端 twobirdsfly/Hentai-Park、mksglu/context-mode（上周 JS 榜第二）、openai/plugins 和 langbot-app/LangBot（上周 Python 榜第四）。
2. **本周实际增星最多仍是 orca** — stablyai/orca 本周 +19,640 星，总星 194,440，但它在 TS 榜只排第 4；增星第二、第三的是 Hentai-Park（+13,305）和 Ray-lea/Argus（+11,560），heygen-com/hyperframes 以 +11,441 排 TS 榜第 12，官方排序再次证明不是纯增星排序。
3. **技能/插件成为各榜共同主题** — openai/plugins（全站第 4）、google-gemini/gemini-skills、forcedotcom/sf-skills、KKKKhazix/khazix-skills、openai/skills、cloudflare/security-audit-skill、amElnagdy/delegate-skills 同时出现在各语言榜前列，Agent 生态从「框架」转向「可安装的技能包」。
4. **本地推理热度回落但未退场** — magnitude 本周仍 +5,835 星、总星 22,328（上周 17,557），Rust 榜退到第三；basalt、Strata 跌出全站前 12；Rust 榜新第一是 Windows 任务管理器 Argus（+11,560）。
5. **Go 榜由冷转热，Java 榜依旧冷清** — 上周 Go 榜第一一周仅 +235 星，本周 BaaRai/ARTEX 一周 +8,634 星登顶；Java 榜第一 microg/GmsCore 本周仅 +129 星，前五中实际增星最多的是 termux-app（+606）。

---

## 1. 全站总榜 Top 5

| # | 项目 | 语言 | 说明 |
|---|------|------|------|
| 1 | BitterSecurity/Decepticon | Python | 面向红队的自主黑客 Agent。本周新增 8,324 星，总星 19,970 |
| 2 | twobirdsfly/Hentai-Park | TypeScript | 跨平台成人内容聚合客户端：图集、视频、音声、小说与游戏资源，聚合搜索、订阅追更、离线下载与隐私保护。本周新增 13,305 星，总星 19,870 |
| 3 | mksglu/context-mode | JavaScript | 免费本地插件：把工具输出挡在编码 Agent 的上下文窗口之外，沙箱 + SQLite 全文搜索，号称上下文占用减少 99%。本周新增 6,461 星，总星 42,505 |
| 4 | openai/plugins | JavaScript | OpenAI 官方插件合集。本周新增 2,209 星，总星 11,991 |
| 5 | langbot-app/LangBot | Python | 在聊天里干活的 AI Agent：工作流、Agent、知识库编排、插件系统，支持 Discord / Slack / Telegram / 微信等。本周新增 4,378 星，总星 25,829 |

紧随其后：Ray-lea/Argus（本周 +11,560）、zed-industries/gpui（本周 +3,244）、shanraisshan/claude-code-best-practice（本周 +2,256，总星 73,545）、PathOfBuildingCommunity/PathOfBuilding-PoE2（本周 +307）、magnitudedev/magnitude（上周全站第一，本周第十，+5,835）、koala73/worldmonitor（本周 +3,418，总星 95,590）、NousResearch/hermes-agent（本周 +4,257，总星 274,265）。

项目链接：
- https://github.com/BitterSecurity/Decepticon
- https://github.com/twobirdsfly/Hentai-Park
- https://github.com/mksglu/context-mode
- https://github.com/openai/plugins
- https://github.com/langbot-app/LangBot

---

## 2. Python / AI 与数据 Top 5

1. **BitterSecurity/Decepticon** — 面向红队的自主黑客 Agent（上周 Python 榜第二，本周登顶 Python 榜与全站）。本周新增 8,324 星，总星 19,971
   https://github.com/BitterSecurity/Decepticon
2. **langbot-app/LangBot** — 在聊天里干活的 AI Agent：工作流、Agent、知识库编排、插件系统，支持 Discord / Slack / Telegram / 微信 / 飞书 / 钉钉等（上周第四）。本周新增 4,378 星，总星 25,829
   https://github.com/langbot-app/LangBot
3. **NousResearch/hermes-agent** — 「与你一起成长的 Agent」。本周新增 4,257 星，总星 274,265
   https://github.com/NousResearch/hermes-agent
4. **shiyu-coder/Kronos** — 金融市场语言的基础模型：把 K 线等市场数据当作语言来建模。本周新增 1,358 星，总星 50,145
   https://github.com/shiyu-coder/Kronos
5. **google-gemini/gemini-skills** — 面向 Gemini API、SDK 与模型/Agent 交互的官方技能包。本周新增 570 星，总星 6,566
   https://github.com/google-gemini/gemini-skills

后面值得注意：forcedotcom/sf-skills（Salesforce 的 Agent 技能合集，本周 +506）、future-agi/future-agi（评估与改进 AI Agent 的开源平台，本周 +684）、KKKKhazix/khazix-skills（中文 AI Skills 合集，本周 +952）、RinDig/icm-architect（用文件夹结构设计 Agent 系统的技能，本周 +2,355）、hindsightai/hindsight（会学习的 Agent 记忆，本周 +6,103，是 Python 榜实际增星第二多）、openai/skills（Codex 技能目录，本周 +1,025）、commaai/openpilot（机器人操作系统，升级 300+ 车型的辅助驾驶，本周 +1,275）。上周 Python 榜第一 andrewyng/openworker、第三 jundot/omlx、第五 unslothai/unsloth 本周跌出前五（unsloth 仍在榜单后段）。

---

## 3. TypeScript / 前端与 Agent 工具 Top 5

1. **twobirdsfly/Hentai-Park** — 跨平台成人内容聚合客户端：聚合搜索、排行榜、阅读播放、订阅追更、离线下载与隐私保护（本周 TS 榜实际增星第二多）。本周新增 13,305 星，总星 19,872
   https://github.com/twobirdsfly/Hentai-Park
2. **koala73/worldmonitor** — 开源实时全球情报仪表盘，附 REST API 与 MCP 服务器：地缘冲突、航运咽喉、市场与国家风险（上周在「值得注意」里）。本周新增 3,418 星，总星 95,590
   https://github.com/koala73/worldmonitor
3. **Leonxlnx/cinetic** — 用代码做电影级发布影片与动态设计，由编码 Agent 导演。本周新增 1,599 星，总星 3,990
   https://github.com/Leonxlnx/cinetic
4. **stablyai/orca** — 统一管理一队编程 Agent 的平台，用自己的订阅运行，支持桌面、移动与远程运行时（本周实际增星最多，+19,640；连续第二周 TS 榜第四）。本周新增 19,640 星，总星 194,440
   https://github.com/stablyai/orca
5. **MiniMax-AI/minimax-code** — MiniMax 的编码 Agent：在成本与注意力约束下交付智能。本周新增 940 星，总星 3,895
   https://github.com/MiniMax-AI/minimax-code

后面值得注意：monid-ai/monid（Agent 工具的 OpenRouter，本周 +605）、PurpleDoubleD/locally-uncensored（上周 TS 榜第五，本周第七，+2,708）、KeygraphHQ/shannon（AI 渗透测试，本周 +1,898）、garrytan/gstack（让 Agent 写的代码可信：审查、QA 与破坏性命令防护，本周 +1,392）、ArnasDon/wacrm（上周 TS 榜第三，本周第十，+692）、davidondrej/cloudroom（任意 harness 的云端 Agent，本周 +341）、heygen-com/hyperframes（开源 AI 视频编辑器，本周 +11,441，TS 榜第 12）。上周 TS 榜第一 thesysdev/openui、第二 Infisical/infisical 本周跌出前五。

---

## 4. JavaScript Top 5

1. **mksglu/context-mode** — 免费本地插件：把工具输出挡在编码 Agent 的上下文窗口之外，沙箱 + SQLite 全文搜索，号称上下文占用减少 99%，零遥测（上周 JS 榜第二，本周登顶 JS 榜、全站第三）。本周新增 6,461 星，总星 42,505
   https://github.com/mksglu/context-mode
2. **openai/plugins** — OpenAI 官方插件合集。本周新增 2,209 星，总星 11,991
   https://github.com/openai/plugins
3. **DietrichGebert/ponytail** — 让 AI Agent 像团队里最懒的资深开发者那样思考：最好的代码是不用写的代码。本周新增 7,133 星，总星 216,016
   https://github.com/DietrichGebert/ponytail
4. **tt-a1i/archify** — 把想法、计划或代码库变成可交互图表或一页答案：10 种图表类型、架构诊断、故事视频与 PR 漫游（上周 JS 榜第三）。本周新增 4,605 星，总星 112,151
   https://github.com/tt-a1i/archify
5. **cloudflare/security-audit-skill** — 编码 Agent 的多阶段安全审计技能：独立验证、机器可读的审计发现。本周新增 4,492 星，总星 88,796
   https://github.com/cloudflare/security-audit-skill

后面值得注意：amElnagdy/delegate-skills（把编码任务委托给另一个 Agent CLI 的技能，本周 +135）、serhii-londar/open-source-mac-os-apps（macOS 开源应用清单，本周 +436）、is-a-dev/register（免费 .is-a.dev 子域名，本周 +143）、juliangarnier/anime（JavaScript 动画引擎，本周 +429）、mozilla-firefox/firefox（本周 +91）、maboloshi/github-chinese（GitHub 汉化插件，本周 +941）。上周 JS 榜第一 jackwener/OpenCLI、第五 affaan-m/ECC 本周跌出前五。

---

## 5. Rust / 系统工具 Top 5

1. **Ray-lea/Argus** — 现代 Windows 任务管理器，Rust + GPUI Kit 编写（本周 Rust 榜实际增星最多）。本周新增 11,560 星，总星 26,082
   https://github.com/Ray-lea/Argus
2. **zed-industries/gpui** — GPU 加速的 Rust UI 框架，融合即时与保留两种模式。本周新增 3,244 星，总星 7,760
   https://github.com/zed-industries/gpui
3. **magnitudedev/magnitude** — 开源推理引擎：把模型铺到 GPU、内存和 SSD 上，在普通 Mac 和 PC 上跑（上周 Rust 榜与全站双第一，本周 Rust 第三、全站第十）。本周新增 5,835 星，总星 22,330
   https://github.com/magnitudedev/magnitude
4. **horizon-rust/horizon** — 用 Rust 重写的 Minecraft 26.3。本周新增 3,221 星，总星 15,250
   https://github.com/horizon-rust/horizon
5. **AlexsJones/llmfit** — 数百个模型与服务商，一条命令找出能在你的硬件上跑的 LLM。本周新增 1,757 星，总星 41,554
   https://github.com/AlexsJones/llmfit

后面值得注意：flectar/mail（上周「值得注意」里，本周第六，+1,178）、openai/codex（终端里的编码 Agent，本周 +1,223）、longbridge/gpui-kit（GPUI 跨平台桌面组件库，本周 +1,068）、cube-js/cube（AI、BI 与嵌入式分析的语义层，本周 +81）、GeorgeXie2333/usque-app（非官方 Cloudflare WARP 客户端，本周 +949）。上周 Rust 榜第二 dmtrKovalenko/fframes、第五 rustdesk/rustdesk 本周跌出前五。

---

## 6. Go / 云原生与 AI 服务 Top 5

*与上周完全不同的前五，且整体由冷转热：上周 Go 榜第一 flux2 一周仅 +235 星，本周第一 ARTEX 一周 +8,634 星*

1. **BaaRai/ARTEX** — AI 自主渗透测试系统：自托管、模型无关、证据支撑的审计发现（Autumn-27/ARTEX 的社区延续，AGPL-3.0）。本周新增 8,634 星，总星 46,163
   https://github.com/BaaRai/ARTEX
2. **HelixDB/helix-foundry** — 连接公司数据，让 Agent 在其上起草本体（ontology），再载入 HelixDB 成为可探索、可提问的图。本周新增 324 星，总星 2,718
   https://github.com/HelixDB/helix-foundry
3. **weave-os/router** — Agent 系统的模型路由器：50ms 内把每个提示路由到合适的模型，号称只换端点即可省 40–70% 成本。本周新增 710 星，总星 6,515
   https://github.com/weave-os/router
4. **gofiber/fiber** — 受 Express 启发的 Go Web 框架。本周新增 535 星，总星 41,094
   https://github.com/gofiber/fiber
5. **abhinavxd/libredesk** — 开源自托管客服台，单二进制，Intercom / Zendesk / Chatwoot 的轻量替代。本周新增 2,122 星，总星 5,443
   https://github.com/abhinavxd/libredesk

后面值得注意：sundowndev/phoneinfoga（电话号码信息收集框架，本周 +182）、aquasecurity/trivy（容器与代码漏洞扫描，本周 +603）、pocket-id/pocket-id（支持 passkey 的 OIDC/OAuth 2.0 提供商，本周 +396）、d2lang/d2（文本转图表的脚本语言，本周 +160）、vshulcz/deja-vu（编码 Agent 的零云端本地记忆，本周 +164）、superplanehq/superplane（构建自有软件工厂的工作流引擎，本周 +239）。上周 Go 榜前五（flux2、rancher、gopeed、awesome-go、istio）本周全部跌出前五。

---

## 7. Java / Android 与逆向 Top 5

*与上周完全不同的前五，整体依旧冷清：第一名一周仅增 129 星*

1. **microg/GmsCore** — Google Play 服务的自由实现。本周新增 129 星，总星 15,801
   https://github.com/microg/GmsCore
2. **hxreborn/morphe-patches** — 面向 Viber、BeReal、MovieBox、Proton 应用、TeraBox 等 200+ 应用的 Android 补丁：AMOLED 主题、去广告与高级版解锁。本周新增 145 星，总星 773
   https://github.com/hxreborn/morphe-patches
3. **zalexdev/strykerapp** — 在安卓设备上做渗透测试的工具。本周新增 172 星，总星 2,462
   https://github.com/zalexdev/strykerapp
4. **PaperMC/Paper** — 高性能 Minecraft 服务器，修复游戏玩法与机制不一致（上周在「值得注意」里）。本周新增 38 星，总星 12,909
   https://github.com/PaperMC/Paper
5. **termux/termux-app** — 安卓终端模拟器，可用软件包扩展（本周 Java 榜实际增星最多）。本周新增 606 星，总星 67,347
   https://github.com/termux/termux-app

后面值得注意：unitycatalog/unitycatalog（数据与 AI 的开放多模态目录，本周 +181）、OpenRefine/OpenRefine（处理脏数据的工具，本周 +66）、camunda/camunda（Agent 编排平台，本周 +13）、iluwatar/java-design-patterns（本周 +92）、keycloak/keycloak（开源身份与访问管理，本周 +116）、ghorbelhamdi/buddy-android（悬浮气泡里的安卓 AI 助手，本周 +115）。上周 Java 榜前五（cassandra、libgdx、DevOps-Projects、Telegram-Android、elasticsearch）本周全部跌出前五。

---

## 值得 Xtop 亲自试的 4 个

结合你之前 Star 过的方向（AI/Agent 工具、本地模型、MCP）和你在做的项目：

1. **shiyu-coder/Kronos** — 把金融市场数据当语言建模的基础模型；和你的交易平台、加密货币与美股行情分析直接相关，看看它对 K 线序列的建模方式
2. **AlexsJones/llmfit** — 一条命令找出能在你的硬件上跑的 LLM；和你之前看的 DIY 本地 LLM 方案是同一条线，先用它核对 32B 模型在目标配置上的适配情况
3. **mksglu/context-mode** — 把工具输出挡在 Agent 上下文之外、号称减少 99% 上下文占用的本地插件，上周在推荐里、本周冲到全站第三；和你给交易平台加 Agent 功能时「别让 Agent 被工具输出淹没」的思路一致
4. **google-gemini/gemini-skills** — Gemini API 与 Agent 交互的官方技能包；你 Phase 3 正在用 Gemini/DeepSeek API，这个正好对照你手写请求的方式

---

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜（python / typescript / javascript / rust / go / java），查证于 2026-12-19 08:00 CST；本周增星数与总星数直接取自官方榜单页面本身（"N stars this week"，2026-12-18 23:58–23:59 UTC 浏览器实读），项目名与说明经页面文本抓取交叉核对
- 与上期（2026-12-12）对比：全站前五换了四席（仅 Decepticon、context-mode、LangBot 是上周各语言榜前五升上来的）；Python 榜前五保留 Decepticon、LangBot 两席；TypeScript 榜前五仅 orca 留下（连续第二周第四）；JavaScript 榜前五保留 context-mode、archify 两席；Rust 榜 magnitude 从第一退到第三，其余四席换人；Go、Java 两榜前五全部换人，Go 由冷转热、Java 依旧冷清；主题从「本地推理接管全站 + Go/Java 两榜冷清」变为「Agent 技能与插件刷榜 + 红队 Agent 登顶」

*说明：项目自述的性能数字（如上下文缩减、成本节省、推理速度）均为项目方自家基准，未经第三方复现，导入前建议用自己的工作负载重测。*
