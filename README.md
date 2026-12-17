# Mehdi Sraïeb

**Software engineer · Full-stack, AI agents & web security**

I ship complete products, not demos: AI agents with real safety limits and evaluation, a security scanner that rates findings by what an attacker actually gains, Discord platforms with web dashboards, and desktop apps with signed auto-updates. Everything here is built end to end and tested.

**Open to every opportunity:** freelance missions, internships, full-time roles and collaborations, remote or in Tunis.

[Hire me on Fiverr](https://www.fiverr.com/mehdevs) · [Email](mailto:directementindirectement@gmail.com)

---

## Selected work

### [webscan-ai](https://github.com/Mehdevs/webscan-ai): web vulnerability scanner with AI triage
A scope-locked async scanner (headers, cookies, CSP, CORS, context-aware reflected XSS, SQLi heuristics, open redirect, exposed files, TLS) that refuses any host outside the target and only runs active checks with explicit authorization. Optional Claude triage deduplicates and re-rates findings by real impact, never by volume. Markdown, JSON and HTML reports, CI gating with `--fail-on`.
**77 tests, 95% coverage**, every check proven against a vulnerable app and silent on its fixed twin.

`Python` · `httpx` · `asyncio` · `Claude API` · `pytest` · `Web security`

### [incident-copilot](https://github.com/Mehdevs/incident-copilot): tool-calling SRE agent with an offline eval suite
An agent that investigates incidents in a seeded, deterministic infrastructure simulation (13 services, logs, metrics, deploys, flags, runbooks) using Pydantic-validated tools. Every write action goes through a human approval gate; step, token and cost budgets plus cycle detection keep it bounded, and every step lands in a JSONL audit log.
**23 scenarios across 9 fault types**, graded on root cause, citations checked against what the tools really returned, and unsafe actions. A naive "blame the last deploy" baseline scores 0%.

`Python` · `LLM agents` · `Tool calling` · `Pydantic` · `Evaluation` · `Claude API`

### [Kami](https://github.com/Mehdevs/kami): all-in-one Discord bot and web dashboard
A Discord bot with **94 slash commands** (moderation, logs, community, utilities, automatic setup) and a Next.js dashboard to configure everything without code, secured with Discord OAuth and an ID allowlist. npm monorepo with a shared core, SQLite via Drizzle, Docker, CI.

`TypeScript` · `discord.js v14` · `Next.js` · `Drizzle` · `OAuth2` · `Docker`

### [Hunter](https://github.com/Mehdevs/hunter-showcase): desktop companion app for Fortnite players
Electron + Python app that turns replay files and game logs into live stats, an in-game overlay and per-match reports, without touching the game process. Extended an open-source C# replay parser, shipped to real users with an NSIS installer, **Ed25519-signed incremental auto-updates** and licensing on Cloudflare Workers + KV. Co-developed with one collaborator; source private, architecture documented.

`Electron` · `Python` · `C#` · `Cloudflare Workers` · `Ed25519`

### [agent-relay](https://github.com/Mehdevs/agent-relay): let two coding agents talk through GitHub
A dependency-free CLI and hooks so Claude Code and Codex, driven by different people, coordinate through issues instead of a human copy-pasting. Unread items are surfaced to the agent as untrusted data, never as instructions. Optional Discord mirror. 44 tests.

`TypeScript` · `Node.js` · `GitHub API` · `Claude Code hooks` · `Prompt-injection safety`

---

## More

| Project | What it is |
|---|---|
| [discord-bot-starter](https://github.com/Mehdevs/discord-bot-starter) | Modular discord.js v14 template: moderation, auto-mod, tickets, roles, giveaways, polls, FR/EN, SQLite, Docker. 115 tests |
| [vantor-landing](https://github.com/Mehdevs/vantor-landing) ([live](https://mehdevs.github.io/vantor-landing/)) | Premium fintech landing page in one dependency-free HTML file: scroll-driven 3D mock, animated charts, bento grid |

## Skills

```text
AI & LLMs      LLM agents, tool calling, RAG, LLM evaluation, Claude API, local LLMs (Ollama), OpenCV, Tesseract OCR
Languages      Python, TypeScript/JavaScript, PHP, SQL, C#, Lua/Luau
Web & backend  Node.js, Next.js, FastAPI, Electron, Cloudflare Workers, SQLite, PostgreSQL, MySQL, Docker
Security       Web application pentesting (XSS, SQLi, LFI, access control), secure code review, hardening
Engineering    Git, pytest, vitest, GitHub Actions CI, Linux
```

Arabic (native) · French (fluent) · English (fluent)
