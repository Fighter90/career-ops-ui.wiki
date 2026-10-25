<!-- Vietnamese-localized Home page (v1.255.0, CAR-88): the banner is gated by
     scripts/wiki-banner-check.mjs on the repo side; body mirrors the EN Home
     structure — translate section by section following the other locales. -->

# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**A clean, docs-style web interface for the [career-ops](https://github.com/Fighter90/career-ops) AI job-search pipeline.** Search, evaluate, deep-dive, apply, and track every offer from a single browser tab — instead of bouncing between an AI coding CLI, terminals, and markdown files.

> Current release: **v1.257.0** · Node ≥ 18 · Express 4 + vanilla-JS SPA · 121 scanner adapters · 39 route modules · 19 UI locales (SPA + landing) · 5713 unit tests.
>
> _Unofficial UI — not affiliated with or endorsed by career-ops / santifer._

## What it is

`career-ops-ui` is an **Express + vanilla-JS single-page app** that puts a CRM-style browser surface on top of the [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops) CLI job-search system. It does **not** replace career-ops — it runs **inside** a career-ops project as `career-ops/web-ui/` and reads/writes the same files (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) through the parent folder via `../`.

The CLI keeps owning slash-command modes and form-fill (via Playwright MCP); the SPA gives you a visual dashboard over the same data. Both share one source of truth on your local disk — no cloud accounts, no telemetry, no auto-submit.

- **Stack:** Node ≥ 18, Express 4, `js-yaml`, `multer` (server) · hand-written vanilla JS with a hash-router, no framework, no build step (SPA) · `node --test` (tests).
- **Runs at:** `http://127.0.0.1:4317` (loopback by default).
- **Two ways to reach an LLM:** either run career-ops inside your AI coding CLI, or set one provider API key in `#/config` and the UI's ⚡ live features call the provider directly (headless, no CLI required).

## Key capabilities

- **Zero-token portal scanning** — 109 self-registering adapters (104 EN-region ATS/boards + 5 RU sources) hit public job-board APIs directly, in-process, at zero LLM cost. The full list with links lives on the landing: https://cvstart.org/#sources (registry-synced at build).
- **Offer evaluation & reports** — 0.0–5.0 rubric of five dimensions plus a holistic global score evaluations, deep company research, and generated PDF/DOCX résumés.
- **Application tracker** — full pipeline funnel with the canonical `Hired` status and a job-landed banner.
- **CV Studio** — voice-match humanize, JD-tailored CV + cover letter, résumé diagnostics, in-browser PII masking, add-to-CV from a URL.
- **Interview toolkit** — interview-prep briefs, a live mock-interview, two-pager, networking planner, career plan, career orientation.
- **Statistics** — five tabs including an AI market/salary report, own-pipeline analytics, target-role trend, rejection patterns, and a Lifetime roll-up relayed from the parent.
- **Grounded AI help** — an "Ask the docs" assistant answering only from the in-app help guide, plus an AI usage & cost HUD.
- **Security-first** — strict CSP (no inline scripts), SSRF-guarded URL fetches, single-boundary XSS sanitizers, and a strict parent-read-only contract.

## Documentation map

| Page | What's inside |
|---|---|
| **[[Getting Started\|Getting-Started]]** | Requirements, install (curl / nested clone), `bin/start.sh` vs `npm start`, how it finds the parent project, first-run tips. |
| **[[Architecture]]** | The Express orchestrator + `server/lib` + 39 route modules, the SPA, the two scanner registries, the parent read-only contract, data flows. |
| **[[Features]]** | Every `#/` view and the API routes behind it. |
| **[[API Reference\|API-Reference]]** | The REST + SSE surface grouped by route module, read vs write, fail-soft contracts. |
| **[[Scanner Providers\|Scanner-Providers]]** | All 104 EN adapters + 5 RU sources, how to add one, the two-registry rule, SSRF host-pinning. |
| **[[Roadmap 2026-10\|Roadmap-2026-10]]** | The October 2026 plan — shipped releases, open phases, documentation tasks; mirror of the Linear project. Standing release process (regression ×2 stands, QA prompts, CHANGELOG ×17, wiki/cvstart.org freshness). |
| **[[Security]]** | CSP, SSRF guard, XSS boundaries, rate limiting, secrets hygiene, CodeQL posture. |
| **[[Cloud Deployment\|Cloud-Deployment]]** | Run the whole stack (career-ops + career-ops-ui + engine) on a cloud server: the three parts, provision, engine choice, and the security invariants that must survive the move off loopback. |
| **[[Testing and QA\|Testing-and-QA]]** | The test pyramid, CI gates, CI-isolation rules, QA methodology. |
| **[[Localization]]** | 18 locales, dict files + assembler, adding keys/locales, RTL, help-bundle parity. |
| **[[Release Process\|Release-Process]]** | Version bump, ×17 CHANGELOG/help parity, tag → release → publish. |
| **[[Agentic Practices\|Agentic-Practices]]** | How this project is built *with* coding agents — guardrails, skills, isolated fan-outs, the domain dictionary, ADRs, the progress log and workflow evals — audited against *Agentic Coding Design Patterns*. |
| **[[Troubleshooting & FAQ\|Troubleshooting-FAQ]]** | Common issues and hard-won lessons. |

## Links

- **Repository:** https://github.com/Fighter90/career-ops-ui
- **Parent project:** https://github.com/Fighter90/career-ops · docs at https://career-ops.org/docs
- **Releases:** https://github.com/Fighter90/career-ops-ui/releases
- **Issues:** https://github.com/Fighter90/career-ops-ui/issues
- **The CareerOps Manifesto:** https://career-ops.org/manifesto — the practice this toolchain implements (surfaced in-app since v1.120.0: sidebar-footer link + help §29)
- **Methodology:** https://career-ops.org/methodology — how career-ops scores job listings (five dimensions plus the global score, the 4.0 threshold); localized summary at https://cvstart.org/methodology/
- **Docs:** https://career-ops.org/docs — quick start, FAQ, modes reference, glossary
- **Agentic Coding Design Patterns:** https://mokevnin.github.io/agentic-coding-design-patterns/ ([ru](https://mokevnin.github.io/agentic-coding-design-patterns/ru/)) — the pattern catalogue this project's agent workflow follows; see [[Agentic Practices|Agentic-Practices]] for what is actually implemented
- **OpenWorker coworker:** [[OpenWorker Coworker|OpenWorker-Coworker]] — run the whole job search (and launch this dashboard) from [OpenWorker](https://github.com/andrewyng/openworker); repo at https://github.com/Fighter90/career-ops-coworker

## Languages

This Home page is available in: [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe)) · [हिन्दी](Home-(हिन्दी))

> The detailed reference pages (Architecture, API, Security, …) are maintained in **English** only.
