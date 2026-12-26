# GitHub 热门项目周报 — 最近一周

**时间窗口：** 2026-12-20 至 2026-12-26（GitHub Trending `since=weekly`）
**查证时间：** 2026-12-26 08:00 CST（Asia/Shanghai）
**口径说明：** 排名以 GitHub 官方 Trending 周榜展示顺序为准；本周增星数与总星数直接取自官方榜单页面本身（页面渲染的 "N stars this week"，2026-12-25 23:58 至 2026-12-26 00:03 UTC 通过浏览器实读）。同一项目在不同榜单的数字有小幅差异（抓取时刻不同，数字实时变动）：cinetic 全站总星 12,907 / 本周 +9,306，TypeScript 榜总星 12,905 / 本周 +9,476；immich 全站本周 +2,295，TypeScript 榜 +2,210；各节用该榜单自身的数字。

---

## 本周总览

这一周的主线是 **上周的技能/插件热退潮，Agent 工具转向「逆向、安全与沙箱」，经典框架回榜**。

1. **全站前五全部换人** — 上周前五（Decepticon、Hentai-Park、context-mode、openai/plugins、LangBot）全部跌出全站前五；新登顶的是 Leonxlnx/cinetic（上周 TypeScript 榜第三），其后是 deepseek-ai/3FS、kalil0321/reverse-api-engineer、fastrepl/anarlog 和 shanraisshan/claude-code-best-practice（上周全站第八）。
2. **本周实际增星最多仍是 orca** — stablyai/orca 本周 +19,389 星，总星 213,336，但它在 TypeScript 榜只排第 5（上周第 4）；增星第二的是 Ray-lea/Argus（+11,506，全站第 8、Rust 榜第 2），第三是 cinetic（TypeScript 榜口径 +9,476），官方排序再次证明不是纯增星排序。
3. **安全与沙箱成为 Agent 生态的新主题** — reverse-api-engineer（全站第 3、Python 榜第 1）、NVIDIA/garak、0x4m4/hexstrike-ai、anthropics/sandbox-runtime、pydantic/monty、Armur-Ai/Pentest-Swarm-AI 同时上榜；上周刷榜的技能包里只有 google-gemini/gemini-skills（Python 榜第 4、全站第 11）和 openai/plugins（JavaScript 榜第 4）还留在前列。
4. **JavaScript 榜被经典框架接管** — three.js、svelte、material-ui 包揽前三，上周 JavaScript 榜前五只有 openai/plugins 留下（第 4），context-mode、ponytail、archify、security-audit-skill 全部跌出前 12；新面孔是做 Agent 知识共享的 HiveForensics-AI/knolo-core（第 5）。
5. **Go 榜再度转冷，Java 榜依旧冷清** — 上周 Go 榜第一 ARTEX 一周 +8,634 星，本周 Go 榜第一 HuskerMinion/techo5 一周仅 +996 星，上周 Go 榜前五全部跌出前 12；Java 榜第一 keycloak/keycloak 本周 +314 星，前五中实际增星最多的是 unitycatalog/unitycatalog（+596）。

---

## 1. 全站总榜 Top 5

| # | 项目 | 语言 | 说明 |
|---|------|------|------|
| 1 | Leonxlnx/cinetic | TypeScript | 用代码做电影级发布影片与动态设计，由编码 Agent 导演（上周 TypeScript 榜第三）。本周新增 9,306 星，总星 12,907 |
| 2 | deepseek-ai/3FS | C++ | 为 AI 训练与推理负载设计的高性能分布式文件系统。本周新增 2,137 星，总星 12,806 |
| 3 | kalil0321/reverse-api-engineer | Python | 把任意网站逆向成带类型的 API 客户端，支持 Claude Code、Codex、Cursor 与 OpenCode。本周新增 4,978 星，总星 11,492 |
| 4 | fastrepl/anarlog | Rust | 开源、本地优先的 AI 会议记事本：无机器人入会、本地 SQLite、自带密钥，Rust/GPUI 原生实现。本周新增 4,169 星，总星 14,453 |
| 5 | shanraisshan/claude-code-best-practice | HTML | 从 vibe coding 到 agentic engineering 的 Claude Code 最佳实践合集（上周全站第八）。本周新增 2,788 星，总星 75,894 |

紧随其后：NVIDIA/garak（本周 +2,675）、HKUDS/Vibe-Trading（本周 +3,482）、Ray-lea/Argus（上周 Rust 榜第一，本周全站第八，+11,506）、immich-app/immich（本周 +2,295，总星 124,106）、anomalyco/rune（本周 +2,885）、google-gemini/gemini-skills（本周 +1,810）、1jehuang/jcode（本周 +1,435）。

项目链接：
- https://github.com/Leonxlnx/cinetic
- https://github.com/deepseek-ai/3FS
- https://github.com/kalil0321/reverse-api-engineer
- https://github.com/fastrepl/anarlog
- https://github.com/shanraisshan/claude-code-best-practice

---

## 2. Python / AI 与数据 Top 5

1. **kalil0321/reverse-api-engineer** — 把任意网站逆向成带类型的 API 客户端，支持 Claude Code、Codex、Cursor 与 OpenCode（本周 Python 榜实际增星最多）。本周新增 4,978 星，总星 11,492
   https://github.com/kalil0321/reverse-api-engineer
2. **NVIDIA/garak** — LLM 漏洞扫描器。本周新增 2,675 星，总星 13,235
   https://github.com/NVIDIA/garak
3. **HKUDS/Vibe-Trading** — 个人交易 Agent。本周新增 3,482 星，总星 43,728
   https://github.com/HKUDS/Vibe-Trading
4. **google-gemini/gemini-skills** — 面向 Gemini API、SDK 与模型/Agent 交互的官方技能包（上周 Python 榜第五）。本周新增 1,810 星，总星 8,204
   https://github.com/google-gemini/gemini-skills
5. **0x4m4/hexstrike-ai** — MCP 服务器，让 AI Agent 自主运行 150+ 网络安全工具做自动化渗透测试、漏洞发现与赏金自动化。本周新增 1,690 星，总星 16,863
   https://github.com/0x4m4/hexstrike-ai

后面值得注意：google-research/harness2（本周 +3,811，页面无说明）、hacksider/Deep-Live-Cam（实时换脸与一键视频 deepfake，本周 +2,749，总星 102,310）、commaai/openpilot（机器人操作系统，升级 300+ 车型的辅助驾驶，本周 +1,137）、BitterSecurity/Decepticon（上周 Python 榜与全站双第一，本周 Python 榜第九，+4,118，总星 23,960）、mlflow/mlflow（面向 Agent、LLM 与 ML 模型的开源 AI 工程平台，本周 +934）、google/skills（Google 产品与技术的 Agent 技能，本周 +1,436）、nextlevelbuilder/ui-ux-pro-max-skill（为多平台构建专业 UI/UX 的 AI 技能，本周 +6,250，是 Python 榜前 12 里实际增星最多的）。上周 Python 榜第二 langbot-app/LangBot、第三 NousResearch/hermes-agent、第四 shiyu-coder/Kronos 本周跌出前 12。

---

## 3. TypeScript / 前端与 Agent 工具 Top 5

1. **Leonxlnx/cinetic** — 用代码做电影级发布影片与动态设计，由编码 Agent 导演（上周第三，本周登顶 TypeScript 榜与全站）。本周新增 9,476 星，总星 12,905
   https://github.com/Leonxlnx/cinetic
2. **immich-app/immich** — 高性能自托管照片与视频管理方案。本周新增 2,210 星，总星 124,106
   https://github.com/immich-app/immich
3. **awslabs/aidlc-workflows** — AI 驱动生命周期（AI-DLC）的自适应工作流转向规则，面向 AI 编码 Agent。本周新增 659 星，总星 7,433
   https://github.com/awslabs/aidlc-workflows
4. **anthropics/sandbox-runtime** — 轻量沙箱工具，在操作系统层面对任意进程施加文件系统与网络限制，无需容器。本周新增 993 星，总星 8,584
   https://github.com/anthropics/sandbox-runtime
5. **stablyai/orca** — 统一管理一队编程 Agent 的平台，用自己的订阅运行，支持桌面、移动与远程运行时（本周实际增星最多，+19,389；上周第四）。本周新增 19,389 星，总星 213,336
   https://github.com/stablyai/orca

后面值得注意：vitejs/vite（下一代前端工具链，本周 +576）、earendil-works/pi（AI Agent 工具包：统一 LLM API、Agent 循环、TUI 与编码 Agent CLI，本周 +1,825）、pascalorg/editor（开源 3D 建筑软件，Agent 友好、浏览器优先、带 MCP 与 CLI，本周 +584）、ant-design/ant-design（企业级 UI 设计语言与 React 组件库，本周 +145）、pixijs/pixijs（HTML5 创作引擎，本周 +156）、CodebuffAI/freebuff（免费无限的 AI 编码 Agent，本周 +330）、honojs/hono（基于 Web 标准的 Web 框架，本周 +207）。上周 TypeScript 榜第一 twobirdsfly/Hentai-Park、第二 koala73/worldmonitor、第五 MiniMax-AI/minimax-code 本周跌出前 12。

---

## 4. JavaScript Top 5

*经典框架回榜：上周前五只有 openai/plugins 留下*

1. **mrdoob/three.js** — JavaScript 3D 库。本周新增 1,090 星，总星 122,682
   https://github.com/mrdoob/three.js
2. **sveltejs/svelte** — 面向普通人的 Web 开发框架。本周新增 351 星，总星 90,389
   https://github.com/sveltejs/svelte
3. **mui/material-ui** — 实现 Google Material Design 的综合 React 组件库。本周新增 92 星，总星 99,576
   https://github.com/mui/material-ui
4. **openai/plugins** — OpenAI 官方插件合集（上周 JavaScript 榜第二、全站第四）。本周新增 2,416 星，总星 13,171
   https://github.com/openai/plugins
5. **HiveForensics-AI/knolo-core** — AI Agent 之间共享知识的开放框架：把知识打包成可移植、可验证的 Knowledge Image，按摘要固定、经 MCP 本地挂载并证明用了什么；本地优先、确定性、无需向量数据库。本周新增 1,198 星，总星 1,414
   https://github.com/HiveForensics-AI/knolo-core

后面值得注意：nodejs/node（本周 +287）、chartjs/Chart.js（基于 canvas 的简单 HTML5 图表，本周 +59）、webpack/webpack（模块打包器，本周 +48）、greensock/GSAP（高性能 JavaScript 动画平台，本周 +540）、twbs/bootstrap（本周 +529，总星 175,671）、InukaAsith/TwinDesk（把多台电脑与手机连成一张桌面的工具，本周 +1,095）、maboloshi/github-chinese（GitHub 汉化插件，本周 +1,076）。上周 JavaScript 榜第一 mksglu/context-mode、第三 DietrichGebert/ponytail、第四 tt-a1i/archify、第五 cloudflare/security-audit-skill 本周跌出前 12。

---

## 5. Rust / 系统工具 Top 5

1. **fastrepl/anarlog** — 开源、本地优先的 AI 会议记事本：无机器人入会、本地 SQLite、自带密钥，Rust/GPUI 原生实现（本周全站第四）。本周新增 4,169 星，总星 14,453
   https://github.com/fastrepl/anarlog
2. **Ray-lea/Argus** — 现代 Windows 任务管理器，Rust + GPUI Kit 编写（上周 Rust 榜第一，本周第二；本周 Rust 榜实际增星最多）。本周新增 11,506 星，总星 37,319
   https://github.com/Ray-lea/Argus
3. **anomalyco/rune** — 原生 UI 框架。本周新增 2,885 星，总星 14,674
   https://github.com/anomalyco/rune
4. **1jehuang/jcode** — 用 Rust 写的高性能编码 Agent harness，为重度多 Agent 开发工作流而建。本周新增 1,435 星，总星 24,091
   https://github.com/1jehuang/jcode
5. **ZSeven-W/op-studio** — 开源、Agent 原生的设计工具，创建与编辑可编辑的 3D 场景，内置 MCP 服务器与 GLB 导出。本周新增 406 星，总星 8,055
   https://github.com/ZSeven-W/op-studio

后面值得注意：pydantic/monty（用 Rust 写的、给 AI 生成代码用的安全 Python 沙箱，本周 +756）、oven-sh/bun（JavaScript 运行时、打包器、测试运行器与包管理器合一，本周 +368）、anomalyco/opencode（开源编码 Agent，本周 +2,339，总星 236,337）、opengeos/RustGIS（纯 Rust 的快速免费开源 GIS，本周 +320）、rust-lang/rust（本周 +679）、ruvnet/RuView（把普通 WiFi 信号变成实时空间智能与生命体征监测，本周 +2,869）、ardia-browser/ardia（带 Arc 侧边栏与 uBlock Origin 的开源 Chromium 浏览器，本周 +1,293）。上周 Rust 榜第二 zed-industries/gpui、第三 magnitudedev/magnitude、第四 horizon-rust/horizon、第五 AlexsJones/llmfit 本周跌出前 12。

---

## 6. Go / 云原生与 AI 服务 Top 5

*再度转冷：上周第一 ARTEX 一周 +8,634 星，本周第一 techo5 一周仅 +996 星；上周前五全部跌出前 12*

1. **HuskerMinion/techo5** — Amazon Echo Show、Echo Spot 等智能显示屏的开源固件：用 Alpine Linux 替代 Fire OS、去掉 Alexa，做带触摸屏与本地唤醒词的 Home Assistant 语音卫星。本周新增 996 星，总星 2,240
   https://github.com/HuskerMinion/techo5
2. **gohugoio/hugo** — 号称世界上最快的建站框架。本周新增 316 星，总星 91,052
   https://github.com/gohugoio/hugo
3. **kubernetes/kubernetes** — 生产级容器调度与管理。本周新增 259 星，总星 127,852
   https://github.com/kubernetes/kubernetes
4. **go-gitea/gitea** — 自托管一体化软件开发服务：Git 托管、代码审查、团队协作、包注册表与 CI/CD。本周新增 175 星，总星 59,844
   https://github.com/go-gitea/gitea
5. **aquasecurity/trivy** — 扫描容器、Kubernetes、代码仓库与云中的漏洞、错误配置、密钥与 SBOM（上周在「值得注意」里）。本周新增 405 星，总星 41,381
   https://github.com/aquasecurity/trivy

后面值得注意：skydive-project/skydive（实时网络拓扑与协议分析器，本周 +237）、ollama/ollama（本地运行 Inkling、Kimi、GLM、MiniMax、DeepSeek、gpt-oss、Qwen、Gemma 等模型，本周 +910，是 Go 榜实际增星第二多）、betterleaks/betterleaks（到处找泄露的密钥，本周 +212）、hashicorp/terraform（安全可预测地创建、变更与改进基础设施，本周 +144）、golang/go（Go 编程语言本身，本周 +412）、podman-container-tools/podman（管理 OCI 容器与 Pod，本周 +85）、Armur-Ai/Pentest-Swarm-AI（开源自主 AI 渗透测试工具，本周 +189）。上周 Go 榜前五（BaaRai/ARTEX、HelixDB/helix-foundry、weave-os/router、gofiber/fiber、abhinavxd/libredesk）本周全部跌出前 12。

---

## 7. Java / Android 与逆向 Top 5

*依旧冷清：第一名一周仅增 314 星；上周前五全部跌出前五*

1. **keycloak/keycloak** — 面向现代应用与服务的开源身份与访问管理（上周在「值得注意」里，本周登顶 Java 榜）。本周新增 314 星，总星 38,749
   https://github.com/keycloak/keycloak
2. **apache/kafka** — Apache Kafka 的镜像。本周新增 208 星，总星 34,541
   https://github.com/apache/kafka
3. **spring-projects/spring-boot** — 帮助以最少麻烦创建 Spring 驱动的生产级应用与服务。本周新增 155 星，总星 82,081
   https://github.com/spring-projects/spring-boot
4. **unitycatalog/unitycatalog** — 数据与 AI 的开放多模态目录（上周在「值得注意」里；本周 Java 榜前五实际增星最多）。本周新增 596 星，总星 4,444
   https://github.com/unitycatalog/unitycatalog
5. **opendataloader-project/opendataloader-pdf** — 面向 AI 就绪数据的 PDF 解析器，自动化 PDF 无障碍处理。本周新增 353 星，总星 30,803
   https://github.com/opendataloader-project/opendataloader-pdf

后面值得注意：HMCL-dev/HMCL（多功能跨平台 Minecraft 启动器，本周 +77）、apache/cassandra（高度可扩展的分区行存储，本周 +31）、AbdurazaaqMohammed/MP-Manager（Android 应用管理器与 APK 提取器，本周 +185）、LawnchairLauncher/lawnchair（Android 启动器，本周 +123）、neo4j/neo4j（图数据库，本周 +58）、spring-projects/spring-framework（本周 +48）、hxreborn/morphe-patches（上周 Java 榜第二，本周第 12，+180）。上周 Java 榜前五（microg/GmsCore、hxreborn/morphe-patches、zalexdev/strykerapp、PaperMC/Paper、termux/termux-app）本周全部跌出前五。

---

## 值得 Xtop 亲自试的 4 个

结合你之前 Star 过的方向（AI/Agent 工具、本地模型、MCP）和你在做的项目：

1. **HKUDS/Vibe-Trading** — 个人交易 Agent，本周 Python 榜第三、全站第七；和你的交易平台、加密货币与美股行情分析是同一条线，看看它把 Agent 接到交易数据上的方式
2. **kalil0321/reverse-api-engineer** — 把任意网站逆向成带类型的 API 客户端，本周 Python 榜第一、全站第三；正好对照你 Phase 3 刚学完的 tool calling——工具从哪来、接口长什么样
3. **google-gemini/gemini-skills** — Gemini API 与 Agent 交互的官方技能包，上周在推荐里、本周升到 Python 榜第四、全站第 11；你 Phase 3 正在用 Gemini/DeepSeek API，这个正好对照你手写请求的方式
4. **pydantic/monty** — 用 Rust 写的、给 AI 生成代码用的安全 Python 沙箱；等你 Phase 5 做 Agent 时「让模型写的代码在哪跑、怎么隔离」就是这个问题，先看它的思路

---

## 数据来源

- GitHub Trending 官方周榜：https://github.com/trending?since=weekly 及各语言子榜（python / typescript / javascript / rust / go / java），查证于 2026-12-26 08:00 CST；本周增星数与总星数直接取自官方榜单页面本身（"N stars this week"，2026-12-25 23:58 至 2026-12-26 00:03 UTC 浏览器实读）
- 与上期（2026-12-19）对比：全站前五全部换人（cinetic 从 TypeScript 榜第三升到全站第一，claude-code-best-practice 从全站第八升到第五，其余三席是新面孔）；Python 榜前五只保留 gemini-skills 一席；TypeScript 榜前五保留 cinetic、orca 两席；JavaScript 榜前五只保留 openai/plugins 一席，经典框架 three.js、svelte、material-ui 回榜；Rust 榜前五只保留 Argus 一席（第一退到第二）；Go、Java 两榜前五全部换人，Go 再度转冷、Java 依旧冷清；主题从「Agent 技能与插件刷榜 + 红队 Agent 登顶」变为「逆向、安全与沙箱接棒 + 经典框架回榜」

*说明：项目自述的性能数字（如上下文缩减、成本节省、推理速度）均为项目方自家基准，未经第三方复现，导入前建议用自己的工作负载重测。*
