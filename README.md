# Weekly Highlights

> 🌐 在线阅读（中文 / English / Français / 日本語 / 한국어 / Español，六种语言）：https://fstl988.github.io/Weekly-Highlights-of-Cool-Projects-on-Github/
>
> 英文版 README：[README_EN.md](README_EN.md)

每周 GitHub 热门项目精选。来源是 GitHub Trending 官方周榜（`since=weekly`）及各语言子榜，按领域整理成清单；每周六早上 8 点更新一期，完整周报见 `reports/<年月>/`。

> 说明：这里是项目清单版 — 项目以链接形式收录，不把上游仓库的代码本体复制进来。点击项目名即可跳转到原仓库。

## 最新一期：2026-12-05（2026-11-29 至 2026-12-05）

- 完整周报：[reports/2026-12/github-weekly-2026-12-05.md](reports/2026-12/github-weekly-2026-12-05.md)

本周主线：全站大换血，上周的头部几乎全部让位，新面孔接管了六个榜单中的五个。
1. 全站前五全部换人 — Anthropic 的 anthropics/formal-math 新登顶，p-e-w/heretic 紧随其后；本周实际增星最多的是 stablyai/orca（+14,192），全站却只排第 11。
2. Claude-BugHunter 从 Python 榜第 12 冲到全站第三 — 本周 +10,237 星，总星 35,286。
3. Rust、Go、Java 三榜前五全部换血 — magnitudedev/magnitude、google/agentmesh、apache/kafka 各自新登顶。
4. 技能热潮进入“挑剔”阶段 — heretic（无训练改模型）和 ponytail（让 Agent 像最懒的资深工程师一样思考）都在让 Agent 少犯蠢、少写废代码。
5. Antigravity 生态冒头 — Antigravity-Manager 冲到 Rust 榜第二，antigravity-context-viewer 空降 JS 榜第三。

### 全站总榜 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [anthropics/formal-math](https://github.com/anthropics/formal-math) | Anthropic 的形式化数学项目 |
| 2 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | 无训练修改语言模型：去审查、去“AI 腔”、降谄媚 |
| 3 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Claude Code 猎 bug 技能包：85 个技能、681 个已披露漏洞模式 |
| 4 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 开源 OpusClip 替代品：本地优先 AI 剪辑 + MCP 服务器 |
| 5 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、HN 等平台调研任意话题的 Agent 技能 |

### Python / AI 与数据 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | 无训练修改语言模型：去审查、去“AI 腔”、降谄媚 |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | Claude Code 猎 bug 技能包，85 个技能 + 681 个已披露漏洞模式 |
| 3 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | 开源 OpusClip 替代品：本地优先 AI 剪辑 + MCP 服务器 |
| 4 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | 跨 Reddit、X、YouTube、HN 等平台调研任意话题的 Agent 技能 |
| 5 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | “让所有软件都变成 Agent-Native” 的 CLI 工具集 |

### TypeScript / 前端与 Agent 工具 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | 为 Stitch MCP 服务器设计的 Agent Skills 库 |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | 统一管理一队编程 Agent 的平台，用自己的订阅运行 |
| 3 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | 下一代知识库：Notion + Miro 二合一 |
| 4 | [yc-software/qm](https://github.com/yc-software/qm) | 面向团队的多人 Agent harness |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | Cursor 插件规范和官方插件 |

### JavaScript Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) | 基于 Socket 的 WhatsApp Web TS/JavaScript API |
| 2 | [chartjs/Chart.js](https://github.com/chartjs/Chart.js) | 用 canvas 的简单 HTML5 图表库 |
| 3 | [elviscjn-cjn/antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) | Antigravity 上下文查看器：上下文监控、模型额度、自动切号 |
| 4 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | JavaScript 3D 库 |
| 5 | [greensock/GSAP](https://github.com/greensock/GSAP) | 高性能 JavaScript 动画平台 |

### Rust / 系统工具 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | 开源推理引擎：把模型铺到 GPU、内存和 SSD 上跑 |
| 2 | [lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | Antigravity 账号管理与切换工具 |
| 3 | [starship/starship](https://github.com/starship/starship) | 极简、极快、可无限定制的 Shell 提示符 |
| 4 | [sharkdp/bat](https://github.com/sharkdp/bat) | 带翅膀的 cat(1) 克隆 |
| 5 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | 开源远程桌面应用，自托管的 TeamViewer 替代品 |

### Go / 云原生与 AI 服务 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [google/agentmesh](https://github.com/google/agentmesh) | Google 的 Agent Mesh |
| 2 | [zzet/gortex](https://github.com/zzet/gortex) | 高性能代码智能引擎：257 种语言、图结构、100% 本地 |
| 3 | [tailscale/tailcat](https://github.com/tailscale/tailcat) | 像 netcat，但跑在 Tailscale 数据平面上 |
| 4 | [grafana/grafana](https://github.com/grafana/grafana) | 开放可组合的可观测性与数据可视化平台 |
| 5 | [netdata/netdata](https://github.com/netdata/netdata) | 全栈可观测性：指标、日志、追踪、流量、拓扑 |

### Java / Android 与逆向 Top 5

| # | 项目 | 说明 |
|---|------|------|
| 1 | [apache/kafka](https://github.com/apache/kafka) | Apache Kafka 分布式事件流平台 |
| 2 | [TelegramMessenger/Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android) | Telegram 安卓版源码 |
| 3 | [Akshayykadam/PixelBoard](https://github.com/Akshayykadam/PixelBoard) | 在任意安卓手机上解锁 Pixel 的 Gemini 语音听写与 AI 写作工具 |
| 4 | [exteraSquad/exteraGram](https://github.com/exteraSquad/exteraGram) | 基于安卓源码、带新功能的 Telegram 客户端 |
| 5 | [alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba) | 面向 Java 开发者的 Agentic AI 框架 |

## 往期周报

| 日期 | 完整周报 |
|------|----------|
| 2026-12-05 | [reports/2026-12/github-weekly-2026-12-05.md](reports/2026-12/github-weekly-2026-12-05.md) |
| 2026-11-28 | [reports/2026-11/github-weekly-2026-11-28.md](reports/2026-11/github-weekly-2026-11-28.md) |
| 2026-11-21 | [reports/2026-11/github-weekly-2026-11-21.md](reports/2026-11/github-weekly-2026-11-21.md) |
| 2026-11-14 | [reports/2026-11/github-weekly-2026-11-14.md](reports/2026-11/github-weekly-2026-11-14.md) |
| 2026-11-07 | [reports/2026-11/github-weekly-2026-11-07.md](reports/2026-11/github-weekly-2026-11-07.md) |
| 2026-10-31 | [reports/2026-10/github-weekly-2026-10-31.md](reports/2026-10/github-weekly-2026-10-31.md) |
| 2026-10-24 | [reports/2026-10/github-weekly-2026-10-24.md](reports/2026-10/github-weekly-2026-10-24.md) |

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜
- 排名以官方周榜展示顺序为准；星数/增星来自第三方汇总站快照，不同来源因抓取时间不同会有差异
- 项目自述的性能数字均为项目方自家基准，未经第三方复现
