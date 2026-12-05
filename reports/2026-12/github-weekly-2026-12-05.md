# GitHub 热门项目周报 — 最近一周

**时间窗口：** 2026-11-29 至 2026-12-05（GitHub Trending `since=weekly`）
**查证时间：** 2026-12-05 08:00 CST（Asia/Shanghai）
**口径说明：** 排名以 GitHub 官方 Trending 周榜展示顺序为准；本周增星数直接取自官方榜单页面本身（页面渲染的 "N stars this week"，2026-12-05 00:00 UTC 前后抓取）；总星数取自 GitHub API 实时查询（2026-12-05 00:05 UTC 前后）。官方榜单的展示顺序并不完全按增星数排序；第三方汇总站（gittrend.io Week 49，2026-12-04 23:09 UTC）因统计窗口为 11 月 30 日至 12 月 6 日且尚未跑满一周，增星数普遍低于官方页面口径，两处数字不一致时以官方页面为准。

---

## 本周总览

这一周的主线是 **全站大换血：上周的头部几乎全部让位，新面孔接管了六个榜单中的五个**。

1. **全站前五全部换人** — 上周前三（plannotator、stitch-skills、modern-web-guidance-src）全部跌出全站前五；新登顶的是 Anthropic 的 anthropics/formal-math（Lean 形式化数学），p-e-w/heretic 紧随其后。本周实际增星最多的是 stablyai/orca（官方口径 +14,192），但它在全站只排第 11——官方排序再次证明不是纯增星排序。
2. **Claude-BugHunter 从 Python 榜第 12 冲到全站第三** — 上周它以约 +12k 星成为 Python 榜实际增星最多却只排第 12；本周 +10,237 星，总星 35,286，安全技能包的热度没有退。
3. **Rust、Go、Java 三榜前五全部换血** — Rust 榜新登顶 magnitudedev/magnitude（把模型铺到 GPU、内存和 SSD 上跑的本地推理引擎）；Go 榜新登顶 google/agentmesh（Google 的 Agent Mesh）；Java 榜新登顶 apache/kafka，老牌项目回潮。Rust 榜上周前五（agent-browser、buzz、omnigraph、airgorah、zapfast）一个不剩。
4. **技能热潮进入“挑剔”阶段** — p-e-w/heretic（无训练改模型：去审查、去“AI 腔”、降谄媚）和 DietrichGebert/ponytail（让 Agent 像最懒的资深工程师一样思考，本周 JS 榜实际增星最多，+5,118）都在做同一件事：不是给 Agent 加更多能力，而是让它少犯蠢、少写废代码。
5. **Antigravity 生态冒头** — Google 的 Agent-first IDE Antigravity 带动了一波周边：lbjlaq/Antigravity-Manager 冲到 Rust 榜第二（账号管理与切换），elviscjn-cjn/antigravity-context-viewer 空降 JS 榜第三（上下文与模型额度监控）。

---

## 1. 全站总榜 Top 5

| # | 项目 | 语言 | 说明 |
|---|------|------|------|
| 1 | anthropics/formal-math | Lean | Anthropic 的形式化数学项目。本周新增 757 星，总星 1,912 |
| 2 | p-e-w/heretic | Python | 无训练修改语言模型：去审查、去“AI 腔”、降谄媚。本周新增 2,043 星，总星 45,487 |
| 3 | elementalsouls/Claude-BugHunter | Python | Claude Code 猎 bug 技能包：85 个技能、681 个已披露漏洞模式。本周新增 10,237 星，总星 35,286 |
| 4 | zhouxiaoka/autoclip | Python | 开源 OpusClip 替代品：本地优先 AI 剪辑 + MCP 服务器。本周新增 4,778 星，总星 22,075 |
| 5 | mvanhorn/last30days-skill | Python | 跨 Reddit、X、YouTube、HN 等平台调研任意话题的 Agent 技能。本周新增 4,623 星，总星 80,676 |

紧随其后：stablyai/orca（本周 +14,192，是本周实际增星最多的项目，总星 156,441）、obra/superpowers（本周 +6,302，总星 332,835）、cathrynlavery/diagram-design（本周 +4,878）、HKUDS/CLI-Anything（本周 +4,253）、VoltAgent/awesome-design-md（本周 +3,096）、google-labs-code/stitch-skills（本周 +2,852）、n8n-io/nod（本周 +2,652，总星 6,772）。

项目链接：
- https://github.com/anthropics/formal-math
- https://github.com/p-e-w/heretic
- https://github.com/elementalsouls/Claude-BugHunter
- https://github.com/zhouxiaoka/autoclip
- https://github.com/mvanhorn/last30days-skill

---

## 2. Python / AI 与数据 Top 5

1. **p-e-w/heretic** — 无训练修改语言模型：去审查、去“AI 腔”、降谄媚。本周新增 2,043 星，总星 45,487
   https://github.com/p-e-w/heretic
2. **elementalsouls/Claude-BugHunter** — Claude Code 猎 bug 技能包，85 个技能 + 681 个已披露漏洞模式（上周 Python 榜第 12，本周冲到全站第三）。本周新增 10,237 星，总星 35,286
   https://github.com/elementalsouls/Claude-BugHunter
3. **zhouxiaoka/autoclip** — 开源 OpusClip 替代品：本地优先 AI 剪辑 + MCP 服务器，一键把长视频剪成短视频（上周已在榜）。本周新增 4,778 星，总星 22,075
   https://github.com/zhouxiaoka/autoclip
4. **mvanhorn/last30days-skill** — 跨 Reddit、X、YouTube、HN 等平台调研任意话题的 Agent 技能（上周 Python 榜第一）。本周新增 4,623 星，总星 80,676
   https://github.com/mvanhorn/last30days-skill
5. **HKUDS/CLI-Anything** — “让所有软件都变成 Agent-Native” 的 CLI 工具集（连续第三周在榜）。本周新增 4,253 星，总星 70,975
   https://github.com/HKUDS/CLI-Anything

后面值得注意：CloakHQ/CloakBrowser（通过全部反机器人检测的隐形 Chromium，本周 +2,356）、majidmanzarpour/threejs-game-skills（用 Agent 技能做 Three.js 浏览器游戏，本周 +475）、jingyaogong/minimind（两小时从 0 训出 64M 大模型，连续在榜）、google-gemini/gemini-skills、anthropics/claude-plugins-official。

---

## 3. TypeScript / 前端与 Agent 工具 Top 5

1. **google-labs-code/stitch-skills** — 为 Stitch MCP 服务器设计的 Agent Skills 库（上周全站第二）。本周新增 2,852 星，总星 16,470
   https://github.com/google-labs-code/stitch-skills
2. **stablyai/orca** — 统一管理一队编程 Agent 的平台，用自己的订阅运行（本周实际增星最多，+14,192）。本周新增 14,192 星，总星 156,441
   https://github.com/stablyai/orca
3. **toeverything/AFFiNE** — 下一代知识库：Notion + Miro 二合一，隐私优先、开源可定制。本周新增 3,284 星，总星 82,390
   https://github.com/toeverything/AFFiNE
4. **yc-software/qm** — 面向团队的多人 Agent harness。本周新增 436 星，总星 16,260
   https://github.com/yc-software/qm
5. **cursor/plugins** — Cursor 插件规范和官方插件。本周新增 1,666 星，总星 21,645
   https://github.com/cursor/plugins

后面值得注意：n8n-io/nod（本周 +2,652，总星 6,772，上周全站第四）、thesysdev/openui（生成式 UI 开放标准，本周 +1,168）、hieunc229/mailflare（开源邮件与 Workspace，本周 +841）、firecrawl/firecrawl、deepseek-ai/deepseek-harness。按增星排：pingdotgg/t3code（本周约 +3.5k）未进官方前五。

---

## 4. JavaScript Top 5

1. **WhiskeySockets/Baileys** — 基于 Socket 的 WhatsApp Web TS/JavaScript API。本周新增 96 星，总星 11,848
   https://github.com/WhiskeySockets/Baileys
2. **chartjs/Chart.js** — 用 canvas 的简单 HTML5 图表库。本周新增 46 星，总星 67,859
   https://github.com/chartjs/Chart.js
3. **elviscjn-cjn/antigravity-context-viewer** — Antigravity 上下文查看器：上下文监控、模型额度、自动切号、速度对比。本周新增 980 星，总星 2,527
   https://github.com/elviscjn-cjn/antigravity-context-viewer
4. **mrdoob/three.js** — JavaScript 3D 库。本周新增 793 星，总星 120,298
   https://github.com/mrdoob/three.js
5. **greensock/GSAP** — 高性能 JavaScript 动画平台。本周新增 456 星，总星 31,819
   https://github.com/greensock/GSAP

后面值得注意：DietrichGebert/ponytail（官方排名第 6，但本周 +5,118 星，是 JS 榜实际增星最多的项目，总星 204,874）、affaan-m/ECC（上周 JS 榜第五，本周约 +2.3k）、sandeco/reversa（把遗留系统变成 Agent 可执行规约，本周 +158）。

---

## 5. Rust / 系统工具 Top 5

*与上周完全不同的前五：上周前五（agent-browser、buzz、omnigraph、airgorah、zapfast）全部跌出*

1. **magnitudedev/magnitude** — 开源推理引擎：把模型铺到 GPU、内存和 SSD 上，在普通 Mac 和 PC 上跑，支持 Apple Silicon、NVIDIA、AMD、Intel 或纯 CPU。本周新增 705 星，总星 9,730
   https://github.com/magnitudedev/magnitude
2. **lbjlaq/Antigravity-Manager** — Antigravity 账号管理与切换工具，一键无缝切换账号（Tauri v2 + React）。本周新增 661 星，总星 34,934
   https://github.com/lbjlaq/Antigravity-Manager
3. **starship/starship** — 极简、极快、可无限定制的 Shell 提示符。本周新增 267 星，总星 61,172
   https://github.com/starship/starship
4. **sharkdp/bat** — 带翅膀的 cat(1) 克隆。本周新增 324 星，总星 61,773
   https://github.com/sharkdp/bat
5. **rustdesk/rustdesk** — 开源远程桌面应用，自托管的 TeamViewer 替代品（本周 Rust 榜实际增星最多）。本周新增 1,490 星，总星 133,224
   https://github.com/rustdesk/rustdesk

后面值得注意：pydantic/monty（给 AI 代码用的安全 Python 沙箱，Rust 编写，本周 +233）、trycua/cua（computer-use 2.0 开源驱动与沙箱）、jub0t/Concat（开源 CapCut 替代品）。

---

## 6. Go / 云原生与 AI 服务 Top 5

*与上周完全不同的前五：上周前五（open-code-review、arcane、substrate、skillshare、LoopForge）全部跌出*

1. **google/agentmesh** — Google 的 Agent Mesh。本周新增 362 星，总星 1,876
   https://github.com/google/agentmesh
2. **zzet/gortex** — 高性能代码智能引擎：支持 257 种语言、多仓库、图结构，CLI / MCP Server / API 访问，号称给 Agent 省 Token 最高 50 倍，100% 本地。本周新增 698 星，总星 2,804
   https://github.com/zzet/gortex
3. **tailscale/tailcat** — 像 netcat，但跑在 Tailscale 数据平面上，不需要控制平面（本周 Go 榜实际增星最多）。本周新增 1,751 星，总星 11,994
   https://github.com/tailscale/tailcat
4. **grafana/grafana** — 开放可组合的可观测性与数据可视化平台。本周新增 334 星，总星 78,459
   https://github.com/grafana/grafana
5. **netdata/netdata** — 全栈可观测性：指标、日志、追踪、流量、拓扑、基础设施、APM，2000+ 集成。本周新增 143 星，总星 81,781
   https://github.com/netdata/netdata

后面值得注意：avelino/awesome-go（本周 +1,357）、FiloSottile/age（简单现代安全的加密工具，本周 +206）、hashicorp/terraform、charmbracelet/bubbletea。

---

## 7. Java / Android 与逆向 Top 5

*按 GitHub Trending Java 周榜展示顺序；本周 Java 榜同样大换血，上周前五（jdk、morphe-patches、JeecgBoot、selenium、FeurStagram）全部跌出*

1. **apache/kafka** — Apache Kafka 分布式事件流平台。本周新增 129 星，总星 34,409
   https://github.com/apache/kafka
2. **TelegramMessenger/Telegram-Android** — Telegram 安卓版源码。本周新增 102 星，总星 30,530
   https://github.com/TelegramMessenger/Telegram-Android
3. **Akshayykadam/PixelBoard** — 在任意安卓手机上解锁 Pixel 的 Gemini “Rambler” 自然语音听写与 AI 写作工具，无需 root。本周新增 205 星，总星 1,978
   https://github.com/Akshayykadam/PixelBoard
4. **exteraSquad/exteraGram** — 基于安卓源码、带新功能的 Telegram 客户端。本周新增 110 星，总星 1,951
   https://github.com/exteraSquad/exteraGram
5. **alibaba/spring-ai-alibaba** — 面向 Java 开发者的 Agentic AI 框架。本周新增 42 星，总星 11,219
   https://github.com/alibaba/spring-ai-alibaba

后面值得注意：termux/termux-app（本周 +550，是 Java 榜实际增星最多的项目，总星 66,324）、keycloak/keycloak、apache/cassandra、spring-projects/spring-framework、hxreborn/morphe-patches。

---

## 值得 Xtop 亲自试的 4 个

结合你之前 Star 过的方向（AI/Agent 工具、本地模型、MCP）和你在做的项目：

1. **p-e-w/heretic** — 无训练改模型：去审查、去“AI 腔”、降谄媚；思路和你交易平台里“让 Agent 少犯蠢”的方向一致，值得看它怎么做“训练-free”的模型行为修正
2. **magnitudedev/magnitude** — 把模型铺到 GPU、内存和 SSD 上跑的本地推理引擎；和你之前看的 DIY 本地 LLM 方案直接相关，看看它怎么在普通电脑上跑大模型
3. **tailscale/tailcat** — 像 netcat 但走 Tailscale 数据平面；你家里就是 iKuai 软路由 + Tailscale 相关的网络环境，这个小工具可能直接用得上
4. **DietrichGebert/ponytail** — 让 Agent 像“最懒的资深工程师”一样思考：最好的代码是你没写的代码；本周 JS 榜实际增星最多（+5,118），和你给交易平台加 Agent 功能时的“少写废代码”思路是同一条线

---

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜（python / typescript / javascript / rust / go / java），查证于 2026-12-05 08:00 CST；本周增星数直接取自官方榜单页面本身（"N stars this week"）；总星数来自 GitHub API 实时查询（2026-12-05 00:05 UTC 前后）
- 第三方汇总快照：gaojihao.github.io/github-hot/trending-weekly.html（2026-12-05 00:00 UTC 前后抓取），其全站前 14 名顺序与官方榜单完全一致，增星数与官方页面一致
- 第三方周榜汇总：gittrend.io/weekly/2026-W49（Week 49，2026 年 11 月 30 日至 12 月 6 日，2026-12-04 23:09 UTC 发布），按增星排序，因统计窗口尚未跑满一周，增星数普遍低于官方页面口径，仅作交叉核对
- 与上期（2026-11-28）对比：全站前五全部换人；Python 榜前五换了三席（heretic、Claude-BugHunter 新入，last30days-skill 从第一跌到第四）；TypeScript 榜前五换了四席（仅 stitch-skills 留在前五，从上周全站第二变为 TS 榜第一）；JavaScript 榜前五全部换人；Rust、Go、Java 三榜前五全部换人；主题从“头部霸榜 + 个人 Agent 入场”变为“全站大换血 + 技能挑剔化 + Antigravity 生态冒头”

*说明：项目自述的性能数字（如 token 缩减、推理速度）均为项目方自家基准，未经第三方复现，导入前建议用自己的工作负载重测。*
