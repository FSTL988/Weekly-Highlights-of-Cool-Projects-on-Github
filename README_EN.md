# Weekly Highlights

> 🌐 Read online in 6 languages (中文 / English / Français / 日本語 / 한국어 / Español): https://fstl988.github.io/Weekly-Highlights-of-Cool-Projects-on-Github/
>
> Chinese version: [README.md](README.md)

A curated selection of trending GitHub projects, published weekly. Sources are GitHub Trending's official weekly chart (`since=weekly`) and its per-language sub-charts, organized by domain into a list; a new issue is published every Saturday at 8:00 AM, with the full weekly report in `reports/<YYYY-MM>/`.

> Note: this is the list version — projects are included as links, and upstream repositories' code is not copied here. Click a project name to jump to the original repository.

## Latest issue: 2026-12-05 (2026-11-29 to 2026-12-05)

- Full weekly report: [reports/2026-12/github-weekly-2026-12-05.md](reports/2026-12/github-weekly-2026-12-05.md)

This week's main thread: a complete turnover of the overall chart — last week's leaders almost all gave way, and new faces took over five of the six charts.
1. The overall top five have all changed — Anthropic's anthropics/formal-math is the new chart-topper, with p-e-w/heretic close behind; this week's actual biggest gainer is stablyai/orca (+14,192), yet it only ranks #11 overall.
2. Claude-BugHunter jumps from #12 on the Python chart to #3 overall — +10,237 stars this week, 35,286 total.
3. The Rust, Go, and Java top fives all turned over completely — magnitudedev/magnitude, google/agentmesh, and apache/kafka are the new chart-toppers.
4. The skills craze enters a "picky" phase — heretic (modify models without training) and ponytail (make agents think like the laziest senior engineer) are both about making agents make fewer dumb mistakes and write less throwaway code.
5. The Antigravity ecosystem surfaces — Antigravity-Manager jumps to #2 on the Rust chart, and antigravity-context-viewer lands at #3 on the JS chart out of nowhere.

### Overall Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [anthropics/formal-math](https://github.com/anthropics/formal-math) | Anthropic's formal mathematics project |
| 2 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | Modify language models without training: remove censorship, remove the "AI voice", reduce sycophancy |
| 3 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code bug-hunting skills pack: 85 skills, 681 disclosed vulnerability patterns |
| 4 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | An open-source OpusClip alternative: local-first AI editing + an MCP server |
| 5 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | An agent skill for researching any topic across Reddit, X, YouTube, HN, and other platforms |

### Python / AI & Data Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [p-e-w/heretic](https://github.com/p-e-w/heretic) | Modify language models without training: remove censorship, remove the "AI voice", reduce sycophancy |
| 2 | [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | A Claude Code bug-hunting skills pack, 85 skills + 681 disclosed vulnerability patterns |
| 3 | [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | An open-source OpusClip alternative: local-first AI editing + an MCP server |
| 4 | [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | An agent skill for researching any topic across Reddit, X, YouTube, HN, and other platforms |
| 5 | [HKUDS/CLI-Anything](https://github.com/HKUDS/CLI-Anything) | A CLI toolset for "making all software Agent-Native" |

### TypeScript / Frontend & Agent Tools Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | An Agent Skills library for the Stitch MCP server |
| 2 | [stablyai/orca](https://github.com/stablyai/orca) | A platform for managing a team of coding agents, running on your own subscriptions |
| 3 | [toeverything/AFFiNE](https://github.com/toeverything/AFFiNE) | A next-generation knowledge base: Notion + Miro in one |
| 4 | [yc-software/qm](https://github.com/yc-software/qm) | A multi-user agent harness for teams |
| 5 | [cursor/plugins](https://github.com/cursor/plugins) | The Cursor plugin spec and official plugins |

### JavaScript Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [WhiskeySockets/Baileys](https://github.com/WhiskeySockets/Baileys) | A Socket-based WhatsApp Web TS/JavaScript API |
| 2 | [chartjs/Chart.js](https://github.com/chartjs/Chart.js) | A simple HTML5 chart library using canvas |
| 3 | [elviscjn-cjn/antigravity-context-viewer](https://github.com/elviscjn-cjn/antigravity-context-viewer) | An Antigravity context viewer: context monitoring, model quota, auto account switching |
| 4 | [mrdoob/three.js](https://github.com/mrdoob/three.js) | A JavaScript 3D library |
| 5 | [greensock/GSAP](https://github.com/greensock/GSAP) | A high-performance JavaScript animation platform |

### Rust / System Tools Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | An open-source inference engine: spreads models across GPU, memory, and SSD |
| 2 | [lbjlaq/Antigravity-Manager](https://github.com/lbjlaq/Antigravity-Manager) | An Antigravity account management and switching tool |
| 3 | [starship/starship](https://github.com/starship/starship) | A minimal, blazing-fast, infinitely customizable Shell prompt |
| 4 | [sharkdp/bat](https://github.com/sharkdp/bat) | A cat(1) clone with wings |
| 5 | [rustdesk/rustdesk](https://github.com/rustdesk/rustdesk) | An open-source remote desktop app, a self-hosted TeamViewer alternative |

### Go / Cloud-Native & AI Services Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [google/agentmesh](https://github.com/google/agentmesh) | Google's Agent Mesh |
| 2 | [zzet/gortex](https://github.com/zzet/gortex) | A high-performance code intelligence engine: 257 languages, graph-structured, 100% local |
| 3 | [tailscale/tailcat](https://github.com/tailscale/tailcat) | Like netcat, but running on the Tailscale data plane |
| 4 | [grafana/grafana](https://github.com/grafana/grafana) | An open, composable observability and data visualization platform |
| 5 | [netdata/netdata](https://github.com/netdata/netdata) | Full-stack observability: metrics, logs, traces, traffic, topology |

### Java / Android & Reverse Engineering Top 5

| # | Project | Description |
|---|---------|-------------|
| 1 | [apache/kafka](https://github.com/apache/kafka) | The Apache Kafka distributed event streaming platform |
| 2 | [TelegramMessenger/Telegram-Android](https://github.com/TelegramMessenger/Telegram-Android) | The Telegram Android app source code |
| 3 | [Akshayykadam/PixelBoard](https://github.com/Akshayykadam/PixelBoard) | Unlocks Pixel's Gemini voice dictation and AI writing tools on any Android phone |
| 4 | [exteraSquad/exteraGram](https://github.com/exteraSquad/exteraGram) | A Telegram client based on the Android source, with new features |
| 5 | [alibaba/spring-ai-alibaba](https://github.com/alibaba/spring-ai-alibaba) | An Agentic AI framework for Java developers |

## Past Issues

| Date | Full Weekly Report |
|------|--------------------|
| 2026-12-05 | [reports/2026-12/github-weekly-2026-12-05.md](reports/2026-12/github-weekly-2026-12-05.md) |
| 2026-11-28 | [reports/2026-11/github-weekly-2026-11-28.md](reports/2026-11/github-weekly-2026-11-28.md) |
| 2026-11-21 | [reports/2026-11/github-weekly-2026-11-21.md](reports/2026-11/github-weekly-2026-11-21.md) |
| 2026-11-14 | [reports/2026-11/github-weekly-2026-11-14.md](reports/2026-11/github-weekly-2026-11-14.md) |
| 2026-11-07 | [reports/2026-11/github-weekly-2026-11-07.md](reports/2026-11/github-weekly-2026-11-07.md) |
| 2026-10-31 | [reports/2026-10/github-weekly-2026-10-31.md](reports/2026-10/github-weekly-2026-10-31.md) |
| 2026-10-24 | [reports/2026-10/github-weekly-2026-10-24.md](reports/2026-10/github-weekly-2026-10-24.md) |

## Data Sources

- GitHub Trending official weekly chart: https://github.com/trending?since=weekly and its per-language sub-charts
- Rankings follow the official weekly chart's display order; star counts / stars gained come from third-party aggregator snapshots, and figures may differ across sources due to different crawl times
- Performance figures stated by projects themselves are the projects' own benchmarks and have not been independently reproduced
