<h1 align="center">Bill Tanthowi Jauhari</h1>

<p align="center">
  Sr. Software Engineer at <b>Qiscus</b>, building omnichannel messaging systems.<br>
  On the side I build small, sharp tools for developers who work with AI coding agents.
</p>

<p align="center">
  <a href="https://bill.web.id"><img alt="Website" src="https://img.shields.io/badge/bill.web.id-111111?style=flat-square&logo=googlechrome&logoColor=white"></a>
  <a href="https://tokmon.bill.web.id"><img alt="tokmon" src="https://img.shields.io/badge/tokmon.bill.web.id-111111?style=flat-square&logo=gnometerminal&logoColor=white"></a>
  <img alt="Location" src="https://img.shields.io/badge/Indonesia-111111?style=flat-square&logo=googlemaps&logoColor=white">
</p>

---

## Latest projects

### [tokmon](https://github.com/jauharibill/tokmon) · ![release](https://img.shields.io/github/v/release/jauharibill/tokmon?style=flat-square&label=&color=2ea44f)

A terminal dashboard for AI token usage: cost per call, usage charts and remaining
usage limits for **Claude Code**, **Codex CLI**, **opencode**, **pi**, **omp** and
**Copilot CLI**. It reads the logs those tools already write on your machine, so it
needs no API key and never uploads your usage. `tokmon mcp` also runs it as an MCP
server, so an agent can answer "how much did I use this week?" with a chart.

<a href="https://github.com/jauharibill/tokmon"><img src="https://raw.githubusercontent.com/jauharibill/tokmon/main/docs/screenshots/overview.png" alt="tokmon overview tab (demo data)" width="760"></a>

```sh
brew install jauharibill/tap/tokmon
```

`Go` · `Bubble Tea` · `MCP` · [Website](https://tokmon.bill.web.id) · [Homebrew tap](https://github.com/jauharibill/homebrew-tap)

### [aswap](https://github.com/jauharibill/aswap) · ![release](https://img.shields.io/github/v/release/jauharibill/aswap?style=flat-square&label=&color=2ea44f)

Run Claude Code across several of **your own** Claude accounts. When the account you
are on hits its 5-hour or weekly limit, aswap stops Claude Code and resumes the same
session on the next account that has usage left, without sending the first prompt
again. Each account is its own profile; transcripts, settings and tools are shared.

<a href="https://github.com/jauharibill/aswap"><img src="https://raw.githubusercontent.com/jauharibill/aswap/main/docs/demo.svg" alt="aswap demo: a Claude Code session hits the limit on one account and continues on the next (simulated)" width="760"></a>

`Go` · standard library only · [Release notes](https://github.com/jauharibill/aswap/releases/latest)

> Only for accounts that belong to you. Anthropic's terms forbid sharing accounts.

---

## What I work with

| Area | Tools |
|---|---|
| Backend | ![Elixir](https://img.shields.io/badge/Elixir-4B275F?style=flat-square&logo=elixir&logoColor=white) ![Phoenix](https://img.shields.io/badge/Phoenix-FD4F00?style=flat-square&logo=phoenixframework&logoColor=white) ![Go](https://img.shields.io/badge/Go-00ADD8?style=flat-square&logo=go&logoColor=white) ![PHP](https://img.shields.io/badge/PHP-777BB4?style=flat-square&logo=php&logoColor=white) ![Laravel](https://img.shields.io/badge/Laravel-FF2D20?style=flat-square&logo=laravel&logoColor=white) ![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white) |
| Data | ![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white) ![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white) ![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square&logo=elasticsearch&logoColor=white) ![ClickHouse](https://img.shields.io/badge/ClickHouse-FFCC01?style=flat-square&logo=clickhouse&logoColor=black) ![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square&logo=mongodb&logoColor=white) |
| Frontend & apps | ![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white) ![Next.js](https://img.shields.io/badge/Next.js-000000?style=flat-square&logo=nextdotjs&logoColor=white) ![Android](https://img.shields.io/badge/Android-34A853?style=flat-square&logo=android&logoColor=white) |
| Infra | ![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white) ![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?style=flat-square&logo=kubernetes&logoColor=white) ![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white) ![Grafana](https://img.shields.io/badge/Grafana-F46800?style=flat-square&logo=grafana&logoColor=white) ![Nginx](https://img.shields.io/badge/Nginx-009639?style=flat-square&logo=nginx&logoColor=white) |

---

<details>
<summary><b>Older open-source work</b></summary>

- [scrapper](https://github.com/jauharibill/scrapper): PHP library for pulling content from a website by scraping
- [scrapping-api-pegadaian](https://github.com/jauharibill/scrapping-api-pegadaian): gold price statistics from the Pegadaian system
- [elixir-chat-websocket-liveviews](https://github.com/jauharibill/elixir-chat-websocket-liveviews): chat over WebSocket with Phoenix LiveView
- [JNE-kode-lokasi](https://github.com/jauharibill/JNE-kode-lokasi): JNE origin and destination location codes
- [golang-redis](https://github.com/jauharibill/golang-redis), [golang-mongodb](https://github.com/jauharibill/golang-mongodb): CRUD examples in Go

</details>
