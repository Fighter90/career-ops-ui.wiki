# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Eine klare Weboberfläche im Dokumentationsstil für die KI-Jobsuche-Pipeline [career-ops](https://github.com/Fighter90/career-ops).** Suchen, bewerten, tiefgehend recherchieren, bewerben und jede Stelle verfolgen — alles in einem einzigen Browser-Tab.

> Aktuelles Release: **v1.271.16** · Node ≥ 18 · Express 4 + Vanilla-JS-SPA · 141 Scanner-Adapter · 40 Routenmodule · 19 UI-Sprachen · 8561 Unit-Tests.
>
> _Inoffizielle Oberfläche — nicht mit career-ops / santifer verbunden und nicht von ihnen unterstützt._

## Was ist das

`career-ops-ui` ist eine **Single-Page-App (Express + Vanilla JavaScript)**, die eine CRM-artige Browseroberfläche über das CLI-System [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops) legt. Sie ersetzt career-ops nicht — sie läuft **innerhalb** eines career-ops-Projekts als `career-ops/web-ui/` und liest/schreibt dieselben Dateien (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) über den Elternordner `../`.

Die CLI bleibt für Slash-Befehle und das Ausfüllen von Formularen zuständig; die SPA liefert ein visuelles Dashboard über denselben Daten. Keine Cloud-Konten, keine Telemetrie, kein automatisches Absenden.

## Kernfunktionen

- **Portal-Scan ohne Tokens** — 123 selbstregistrierende Adapter (118 EN + 5 RU, darunter Arbeitsagentur, Deutsche Bahn, Personio, softgarden) rufen öffentliche Jobboard-APIs direkt auf, ohne LLM-Kosten.
- **Stellenbewertung & Berichte** — sechsdimensionale 0.0–5.0-Rubrik, tiefgehende Unternehmensrecherche, Lebenslauf-Generierung als PDF/DOCX.
- **Bewerbungs-Tracker** — vollständiger Funnel mit dem kanonischen Status `Hired` und einem „Job gelandet"-Banner.
- **CV Studio** — Umschreiben in Ihrer eigenen Stimme, auf die Stelle zugeschnittener Lebenslauf + Anschreiben, Lebenslauf-Diagnose, PII-Maskierung direkt im Browser.
- **Interview-Toolkit** — Vorbereitungs-Briefings, Live-Probeinterview, Two-Pager, Networking-Plan, Karriereplan, Karriereorientierung.
- **Statistiken** — fünf Tabs: KI-Marktbericht, Analyse der eigenen Pipeline, Trend der Zielrollen, Absagemuster und die vom Elternprojekt weitergereichte Lifetime-Übersicht.
- **Fundierte KI-Hilfe** — der „Frag die Doku"-Assistent, der ausschließlich aus dem eingebauten Handbuch antwortet, plus eine KI-Nutzungs- und Kostenanzeige.
- **Sicherheit zuerst** — strikte CSP (keine Inline-Skripte), SSRF-Schutz, XSS-Sanitizer mit einzelner Grenze und ein strikter Nur-Lese-Vertrag gegenüber dem Elternprojekt.

## Dokumentationsübersicht

> **Hinweis:** Die detaillierten Referenzseiten werden **nur auf Englisch** gepflegt.

| Seite | Inhalt |
|---|---|
| [Getting-Started](Getting-Started) | Voraussetzungen, Installation, Start, Auffinden des Elternprojekts. |
| [Architecture](Architecture) | Express-Orchestrator + 39 Routenmodule, die SPA, die zwei Scanner-Registries, Datenflüsse. |
| [Features](Features) | Jede `#/`-Ansicht und die dahinterliegenden API-Routen. |
| [API-Reference](API-Reference) | Die REST + SSE-Oberfläche, gruppiert nach Modul. |
| [Scanner-Providers](Scanner-Providers) | Die 118 EN-Adapter + 5 RU-Quellen und wie man einen neuen hinzufügt. |
| [Security](Security) | CSP, SSRF-Schutz, XSS-Grenzen, Ratenbegrenzung. |
| [Testing-and-QA](Testing-and-QA) | Testpyramide, CI-Gates, QA-Methodik. |
| [Localization](Localization) | 18 Sprachen, Wörterbuchdateien, RTL, Hilfe-Parität. |
| [Release-Process](Release-Process) | Versions-Bump, ×18-Parität, Tag → Release → Veröffentlichung. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Häufige Probleme und hart erarbeitete Lektionen. |

## Links

- **Repository:** https://github.com/Fighter90/career-ops-ui
- **Elternprojekt:** https://github.com/Fighter90/career-ops · Dokumentation: https://career-ops.org/docs
- **Releases:** https://github.com/Fighter90/career-ops-ui/releases

## Sprachen

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
