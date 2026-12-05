# GitHub 热门项目周报 — 最近一周

**时间窗口：** 2026-11-22 至 2026-11-28（GitHub Trending `since=weekly`）
**查证时间：** 2026-11-28 08:00 CST（Asia/Shanghai）
**口径说明：** 排名以 GitHub 官方 Trending 周榜展示顺序为准；本周增星数取自官方榜单页面本身与第三方汇总站快照（2026-11-28 05:33 北京时间），总星数取自官方页面与 GitHub API 实时查询（2026-11-28 00:02 UTC 前后）。官方榜单的展示顺序并不完全按增星数排序；少数项目本周增星在查证来源中未找到，已注明“未查到”，不估算。

---

## 本周总览

这一周的主线是 **上周的头部继续霸榜，同时 Agent 从开发工具走向个人助理**。

1. **全站前三连续第二周不变** — backnotprop/plannotator、google-labs-code/stitch-skills、GoogleChrome/modern-web-guidance-src 守住全站前三；Python 榜前五、Go 榜前五、JavaScript 榜前五、Rust 榜前五与上周完全相同。“人在回路 + 技能”这条主线没有换，只是星数在继续涨：last30days-skill 本周又涨 5,090 星，总星 76,314。
2. **n8n 亲自下场做个人 Agent** — n8n-io/nod 空降全站第四：带自己电脑的开源个人 Agent，追发票、准备会议、取消试用，行动前先问你。Agent 不再只是写代码的工具，开始接手日常杂事。
3. **官方排序不是纯增星排序，再次得到验证** — Python 榜第 12 名的 elementalsouls/Claude-BugHunter 本周约 +12,000 星，是 Python 榜实际增星最多的项目，却只排第 12；TypeScript 榜按增星排第一的是 pingdotgg/t3code（+14k），也没有进官方前五。看榜单时增星数和排名要分开读。
4. **技能继续向新场景扩散** — obsidianmd/obsidian-skills（Obsidian 官方技能库）首次进全站前十五；a2ui 生成式 UI、ardia 浏览器、OpenMausBot 同周在 TS 榜上，技能正在从“编码助手插件”变成“各类应用的标配”。
5. **Java 榜小幅换血，Rust 榜纹丝不动** — MorpheApp/morphe-patches 冲到 Java 榜第二，termux 本周 +568 星是 Java 榜实际增星最多；Rust 榜前五与上周一模一样（agent-browser、buzz、omnigraph、airgorah、zapfast），只是星数各涨了几百。

---

## 1. 全站总榜 Top 5

| # | 项目 | 语言 | 说明 |
|---|------|------|------|
| 1 | backnotprop/plannotator | TypeScript | 让人在 Agent 循环里保持掌控的工作区：塑形、决策、规划、批注、审代码，一键把反馈发给 Agent。本周新增约 1,631 星，总星 15,406（API 实时 15,424） |
| 2 | google-labs-code/stitch-skills | TypeScript | 为 Stitch MCP 服务器设计的 Agent Skills 库，遵循 Agent Skills 开放标准，兼容 Antigravity、Gemini CLI、Claude Code、Cursor。本周新增约 2,619 星，总星 13,560 |
| 3 | GoogleChrome/modern-web-guidance-src | TypeScript | 让编码 Agent 跟上最新 Web 最佳实践。本周新增约 2,209 星，总星 11,438 |
| 4 | n8n-io/nod | TypeScript | 开源个人 Agent，有自己的电脑：追发票、准备会议、取消试用，在真实网站上操作，行动前先确认。本周新增约 1,165 星，总星 4,271 |
| 5 | alibaba/open-code-review | Go | 阿里规模验证的代码评审工具：确定性流水线 + LLM Agent，精确到行的评论，内置多语言规则集（NPE、线程安全、XSS、SQL 注入）。本周新增约 2,284 星，总星 56,879 |

紧随其后：mvanhorn/last30days-skill（本周 +5,090）、kajisho5/ffmpeg-skill（本周 +3,229）、meta/astryx（本周 +2,519）、dream-num/univer（本周 +1,825）、we-promise/sure（本周 +1,430）、tradermonty/claude-trading-skills（本周 +1,381）、ag-ui-protocol/ag-ui（本周 +1,269）、ChromeDevTools/chrome-devtools-mcp（本周 +1,175）、obsidianmd/obsidian-skills（本周 +704）。

项目链接：
- https://github.com/backnotprop/plannotator
- https://github.com/google-labs-code/stitch-skills
- https://github.com/GoogleChrome/modern-web-guidance-src
- https://github.com/n8n-io/nod
- https://github.com/alibaba/open-code-review

---

## 2. Python / AI 与数据 Top 5

1. **mvanhorn/last30days-skill** — 跨 Reddit、X、YouTube、HN、Polymarket 与全网调研任意话题的 Agent 技能，输出有依据的总结。本周新增约 5,090 星，总星 76,314
   https://github.com/mvanhorn/last30days-skill
2. **tradermonty/claude-trading-skills** — 给散户投资者的 Claude Code 交易技能：市场分析、技术图表、经济日历、选股器与交易策略开发。本周新增约 1,381 星，总星 8,716
   https://github.com/tradermonty/claude-trading-skills
3. **kajisho5/ffmpeg-skill** — 给编码 Agent 的本地视频编辑器：42 个 FFmpeg 工具 + 机器可读契约 + MCP 服务器，剪辑、字幕、重构、响度与多平台导出，无云端、无 API Key。本周新增约 3,229 星，总星 11,857
   https://github.com/kajisho5/ffmpeg-skill
4. **ZhuLinsen/daily_stock_analysis** — LLM 驱动的多市场股票智能分析系统：多源行情、实时新闻、决策看板与自动推送，支持零成本定时运行（连续第三周在榜）。本周增星未查到，总星 75,008
   https://github.com/ZhuLinsen/daily_stock_analysis
5. **andrewyng/openworker** — 吴恩达团队的桌面 Agent：日常工作的 AI 协作者 + 构建 Agent 应用的 Harness SDK，审批、审计轨迹与沙箱是默认架构，自带模型、本地优先（连续第二周在榜）。本周增星未查到，总星 19,645
   https://github.com/andrewyng/openworker

后面值得注意：anthropics/skills（本周 +3.4k，连续第六周在榜）、elementalsouls/Claude-BugHunter（本周约 +12k，是 Python 榜实际增星最多的项目，官方排名第 12；82 个猎 bug 技能 + 681 个已披露漏洞模式）、jingyaogong/minimind（两小时从 0 训出 64M 大模型，本周 +4.5k）、zhouxiaoka/autoclip（AI 视频剪辑桌面工具，本周 +5.4k）、microsoft/PyRIT（微软开源 AI 红队工具）、ComposioHQ/awesome-claude-skills、PostHog/posthog、soxoj/maigret（按用户名从 6K 网站收集个人档案）。

---

## 3. TypeScript / 前端与 Agent 工具 Top 5

1. **backnotprop/plannotator** — 让人在 Agent 循环里保持掌控的工作区。本周新增约 1,631 星
   https://github.com/backnotprop/plannotator
2. **google-labs-code/stitch-skills** — 为 Stitch MCP 服务器设计的 Agent Skills 库。本周新增约 2,619 星
   https://github.com/google-labs-code/stitch-skills
3. **GoogleChrome/modern-web-guidance-src** — 让编码 Agent 跟上最新 Web 最佳实践。本周新增约 2,209 星
   https://github.com/GoogleChrome/modern-web-guidance-src
4. **n8n-io/nod** — 开源个人 Agent，有自己的电脑，行动前先确认。本周新增约 1,165 星
   https://github.com/n8n-io/nod
5. **ChromeDevTools/chrome-devtools-mcp** — 给编码 Agent 的 Chrome DevTools。本周新增约 1,175 星，总星 59,612
   https://github.com/ChromeDevTools/chrome-devtools-mcp

后面值得注意：ag-ui-protocol/ag-ui（本周 +1,269）、meta/astryx（本周 +2,519，Agent-ready 开源设计系统）、dream-num/univer（本周 +1,825，AI 办公套件 SDK）、a2ui-project/a2ui（生成式 UI 框架）、QwenLM/qwen-code（终端里的开源 AI 编码 Agent）、openai/codex-security（连续第二周在榜）、milind-soni/OpenMausBot（本周 +2.3k）、ardia-browser/ardia（免费 Chromium 浏览器，Arc 的侧栏 + Dia 的打磨）。按增星排：pingdotgg/t3code（本周 +14k）、stablyai/orca（本周 +11k）、morluto/rea（本周 +9.5k）均未进官方前五。

---

## 4. JavaScript Top 5

1. **Anil-matcha/Open-Generative-AI** — 无审查的开源 AI 视频平台替代品：800+ 模型免费生图生视频，自托管、MIT 协议（连续第三周登顶 JS 榜）。本周新增约 1,027 星，总星约 36,466
   https://github.com/Anil-matcha/Open-Generative-AI
2. **DeanChensj/jiangshan-map** — 江山时序 · 中国历史交互地图时间轴（403 BCE – Present），18 个朝代、198 个疆域快照、古今地名世系与诗词路线（连续第二周在榜）。近 7 天新增约 1,218 星，总星 9,455
   https://github.com/DeanChensj/jiangshan-map
3. **coreyhaines31/marketingskills** — 给 Claude Code 与 AI Agent 的营销技能：CRO、文案、SEO、数据分析与增长工程（连续第三周在榜）。本周增星未查到，总星 63,024
   https://github.com/coreyhaines31/marketingskills
4. **jquery/jquery** — jQuery JavaScript 库，老牌项目继续在榜。本周增星未查到，总星 60,156
   https://github.com/jquery/jquery
5. **affaan-m/ECC** — Agent harness 性能优化系统：技能、本能、记忆、安全与研究优先开发，覆盖 Claude Code、Codex、OpenCode、Cursor 等。本周新增约 3,900 星，总星 311,850
   https://github.com/affaan-m/ECC

后面值得注意：sveltejs/svelte、louislam/uptime-kuma（自托管监控工具）、addyosmani/agent-skills、vercel-labs/agent-skills（Vercel 官方 Agent 技能合集）、saadeghi/daisyui（Tailwind CSS 组件库）、GoogleChrome/lighthouse。

---

## 5. Rust / 系统工具 Top 5

*与上周完全相同的前五，只是星数在涨*

1. **vercel-labs/agent-browser** — 给 AI Agent 的浏览器自动化 CLI（连续第三周 Rust 榜第一）。本周新增约 1,334 星，总星 54,327
   https://github.com/vercel-labs/agent-browser
2. **block/buzz** — 蜂群思维通信平台。本周新增约 197 星，总星 37,806
   https://github.com/block/buzz
3. **ModernRelay/omnigraph** — 对象存储原生的图数据库，支持分支与类型化本体。本周新增约 216 星，总星 3,322
   https://github.com/ModernRelay/omnigraph
4. **martin-olivier/airgorah** — WiFi 安全审计软件。本周新增约 417 星，总星 7,110
   https://github.com/martin-olivier/airgorah
5. **crmne/zapfast** — Rust + egui 写的快速原生 WhatsApp 客户端。本周新增约 358 星，总星 5,202
   https://github.com/crmne/zapfast

后面值得注意：rustfs/rustfs（S3 兼容的高性能对象存储，本周 +265）、ViceVerse-cz/Serein（100% 原生 Rust Discord 客户端，本周 +350）。

---

## 6. Go / 云原生与 AI 服务 Top 5

*与上周完全相同的前五*

1. **alibaba/open-code-review** — 阿里规模验证的代码评审工具。本周新增约 2,284 星
   https://github.com/alibaba/open-code-review
2. **getarcaneapp/arcane** — 面向所有人的现代 Docker 管理工具。本周增星未查到，总星 10,643
   https://github.com/getarcaneapp/arcane
3. **agent-substrate/substrate** — Agent Substrate 核心系统。本周增星未查到，总星 8,529
   https://github.com/agent-substrate/substrate
4. **runkids/skillshare** — 一条命令把技能、Agent、MCP、插件同步到所有 AI CLI 工具，方便团队共享。本周增星未查到，总星 3,393
   https://github.com/runkids/skillshare
5. **Tencent/LoopForge** — 自托管的编码 Agent 交付工作流：用脚本与人工审批关卡编排 CodeBuddy、Codex 与 Claude Code。本周新增约 2,175 星，总星 6,086
   https://github.com/Tencent/LoopForge

后面值得注意：opensandbox-group/OpenSandbox（AI Agent 安全沙箱运行时）、JuliusBrussee/caveman（技能 + 本地代理，给编码 Agent 省 Token）、kagent-dev/kagent（云原生 Agentic AI）、gogs/gogs、cli/cli、docker/compose、aquasecurity/trivy。

---

## 7. Java / Android 与逆向 Top 5

*按 GitHub Trending Java 周榜展示顺序；本周 Java 榜整体仍偏冷，前五多为周增星不足 250 的老牌项目*

1. **openjdk/jdk** — JDK 主线开发。本周新增约 46 星，总星 23,587
   https://github.com/openjdk/jdk
2. **MorpheApp/morphe-patches** — Morphe Patches，本周新入 Java 榜第二。本周新增约 221 星，总星 5,218
   https://github.com/MorpheApp/morphe-patches
3. **jeecgboot/JeecgBoot** — 免费开源的 AI 低代码平台，AI 时代构建复杂业务系统的开源基座；AI Skills 一句话生成完整系统。本周新增约 125 星，总星 48,650
   https://github.com/jeecgboot/JeecgBoot
4. **SeleniumHQ/selenium** — 浏览器自动化框架与生态。本周新增约 24 星，总星 34,617
   https://github.com/SeleniumHQ/selenium
5. **jean-voila/FeurStagram** — 没有 Reels、信息流与广告的 Instagram：开源、可更新的 Android 版 Instagram 应用，保留私信与 Stories。本周新增约 43 星，总星 1,447
   https://github.com/jean-voila/FeurStagram

后面值得注意：termux/termux-app（本周 +568，是 Java 榜实际增星最多的项目）、elastic/elasticsearch（本周 +324）、TeamNewPipe/NewPipe（本周 +162）、keycloak/keycloak（本周 +113）、TGX-Android/Telegram-X（本周 +43，本周跌出前五）。

---

## 值得 Xtop 亲自试的 4 个

结合你之前 Star 过的方向（AI/Agent 工具、本地模型、MCP）和你在做的项目：

1. **n8n-io/nod** — n8n 官方的个人 Agent：追发票、准备会议、取消试用都在真实网站上操作，行动前先确认；和你交易平台的“提醒 + 半自动执行”思路是同一条线，可以对照它的“先问再做”确认机制来设计你的提醒动作
2. **elementalsouls/Claude-BugHunter** — 本周 Python 榜实际增星最多（约 +12k）：82 个猎 bug 技能 + 681 个已披露漏洞模式；跑一遍你的交易平台后端，看看它能抓出什么问题，和上周推荐的 alibaba/open-code-review 对照着用
3. **obsidianmd/obsidian-skills** — Obsidian 官方技能库刚进全站前十五；如果你用 Obsidian 记 AI 学习笔记和交易复盘，它的技能结构可以直接抄来组织你自己的知识库工作流
4. **a2ui-project/a2ui** — 开源生成式 UI 框架：Agent 直接往应用界面里“长”组件，支持 React、Angular、Lit、Flutter、SwiftUI 与 Jetpack Compose；你的交易平台如果想让 Agent 直接在页面上画图表、弹提醒卡片，这是现成的协议层

---

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜（python / typescript / javascript / rust / go / java），查证于 2026-11-28 07:58 CST；本周增星数取自官方榜单页面本身；Rust、Java 两榜的星数与增星完整取自官方页面
- 第三方汇总快照：gaojihao.github.io/github-hot/trending-weekly.html（更新于 2026-11-28 05:33 北京时间），用于交叉核对全站前 15 名的顺序与增星数；其前 15 名顺序与官方榜单完全一致
- 总星数来自 GitHub API 实时查询（2026-11-28 00:02 UTC 前后）；官方页面在本次抓取中对全站、Python、TypeScript、JavaScript、Go 五榜未完整渲染星数元数据，这五榜的部分增星数取自 trendoday.com 与 gitofanton.com 的周榜汇总；快照站的总星数与 API 实时数有微小出入（如 plannotator 快照 15,406，API 实时 15,424），以官方页面/API 为准
- 与上期（2026-11-21）对比：全站前三不变，n8n-io/nod 新入全站第四；Python、Go、JavaScript、Rust 四榜前五与上期完全相同；TS 榜前四相同，第五由 ag-ui 换成 chrome-devtools-mcp；Java 榜 MorpheApp/morphe-patches 新入第二，TGX-Android/Telegram-X 跌出前五；主题从“人在回路的管控 + 技能垂直化 + 代码评审实战”延续为“头部霸榜 + 个人 Agent 入场”，同时 Java、Rust 两榜继续偏冷

*说明：项目自述的性能数字（如 token 缩减、推理速度）均为项目方自家基准，未经第三方复现，导入前建议用自己的工作负载重测。*
