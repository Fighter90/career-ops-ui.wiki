# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**En ren webgrænseflade i dokumentationsstil til AI-jobsøgningspipelinen [career-ops](https://github.com/Fighter90/career-ops).** Søg, evaluér, undersøg i dybden, ansøg og følg hvert jobopslag fra én enkelt browserfane.

> Aktuel udgivelse: **v1.271.16** · Node ≥ 18 · Express 4 + vanilla-JS SPA · 141 scanner-adaptere · 40 rutemoduler · 19 sprog i grænsefladen · 8561 enhedstests.
>
> _Uofficiel UI — ikke tilknyttet eller godkendt af career-ops / santifer._

## Hvad er det

`career-ops-ui` er en **single-page-app (Express + vanilla JavaScript)**, der lægger en CRM-agtig browserflade oven på CLI-systemet [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). Den erstatter ikke career-ops — den kører **inde i** et career-ops-projekt som `career-ops/web-ui/` og læser/skriver de samme filer (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) gennem forældremappen via `../`.

CLI'en ejer fortsat slash-kommandoer og formularudfyldning; SPA'en giver et visuelt dashboard over de samme data. Ingen cloud-konti, ingen telemetri, ingen automatisk indsendelse.

## Nøglefunktioner

- **Portalscanning uden tokens** — 123 selvregistrerende adaptere (118 EN + 5 RU, herunder det nordiske The Hub) kalder offentlige jobboard-API'er direkte, uden LLM-omkostninger.
- **Jobevaluering og rapporter** — seksdimensionel 0.0–5.0-rubrik, dybdegående virksomhedsresearch, CV-generering i PDF/DOCX.
- **Ansøgningstracker** — komplet tragt med den kanoniske `Hired`-status og et «job i hus»-banner.
- **CV Studio** — omskrivning i din egen stemme, CV + følgebrev tilpasset opslaget, CV-diagnostik, maskering af persondata direkte i browseren.
- **Interviewværktøjer** — forberedelsesbriefs, live øve-interview, two-pager, netværksplan, karriereplan, karriereorientering.
- **Statistik** — fem faner: AI-markedsrapport, analyse af din egen pipeline, trend for målroller, afslagsmønstre og Lifetime-oversigten videreformidlet fra forældreprojektet.
- **Funderet AI-hjælp** — «Spørg dokumentationen»-assistenten, der kun svarer ud fra den indbyggede vejledning, plus en AI-forbrugs- og omkostningsmåler.
- **Sikkerhed først** — streng CSP (ingen inline-scripts), SSRF-beskyttelse, XSS-sanitizers med én grænse og en streng skrivebeskyttelseskontrakt over for forældreprojektet.

## Dokumentationskort

> **Bemærk:** de detaljerede referencesider vedligeholdes **kun på engelsk**.

| Side | Indhold |
|---|---|
| [Getting-Started](Getting-Started) | Krav, installation, opstart, hvordan forældreprojektet findes. |
| [Architecture](Architecture) | Express-orkestrator + 39 rutemoduler, SPA'en, de to scanner-registre, datastrømme. |
| [Features](Features) | Hver `#/`-visning og de API-ruter, der understøtter den. |
| [API-Reference](API-Reference) | REST + SSE-fladen grupperet efter modul. |
| [Scanner-Providers](Scanner-Providers) | De 118 EN-adaptere + 5 RU-kilder, og hvordan man tilføjer en ny. |
| [Security](Security) | CSP, SSRF-beskyttelse, XSS-grænser, hastighedsbegrænsning. |
| [Testing-and-QA](Testing-and-QA) | Testpyramide, CI-gates, QA-metodik. |
| [Localization](Localization) | 16 sprog, ordbogsfiler, RTL, hjælpe-paritet. |
| [Release-Process](Release-Process) | Versionsbump, ×18-paritet, tag → release → udgivelse. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Almindelige problemer og dyrekøbte erfaringer. |

## Links

- **Repository:** https://github.com/Fighter90/career-ops-ui
- **Forældreprojekt:** https://github.com/Fighter90/career-ops · dokumentation: https://career-ops.org/docs
- **Udgivelser:** https://github.com/Fighter90/career-ops-ui/releases

## Sprog

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
