# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Un'interfaccia web pulita, in stile documentazione, per la pipeline di ricerca lavoro con IA [career-ops](https://github.com/Fighter90/career-ops).** Cerca, valuta, approfondisci, candidati e tieni traccia di ogni offerta da un'unica scheda del browser.

> Versione attuale: **v1.271.14** · Node ≥ 18 · Express 4 + SPA in JavaScript vanilla · 140 adattatori di scansione · 40 moduli di route · 19 lingue dell'interfaccia · 8411 test unitari.
>
> _Interfaccia non ufficiale — non affiliata né approvata da career-ops / santifer._

## Che cos'è

`career-ops-ui` è una **single-page app (Express + JavaScript vanilla)** che aggiunge una superficie in stile CRM sopra il sistema CLI [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). Non sostituisce career-ops — gira **all'interno** di un progetto career-ops come `career-ops/web-ui/` e legge/scrive gli stessi file (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) attraverso la cartella padre `../`.

La CLI resta responsabile dei comandi slash e della compilazione dei moduli; la SPA offre una dashboard visuale sugli stessi dati. Nessun account cloud, nessuna telemetria, nessun invio automatico.

## Capacità principali

- **Scansione dei portali a zero token** — 123 adattatori auto-registrati (118 EN + 5 RU) interrogano direttamente le API pubbliche delle job board, senza costi LLM.
- **Valutazione delle offerte e report** — rubrica a 6 dimensioni (0.0–5.0), ricerca approfondita sulle aziende, CV in PDF/DOCX.
- **Tracker delle candidature** — funnel completo con lo stato canonico `Hired` e il banner «lavoro ottenuto».
- **CV Studio** — riscrittura con la tua voce, CV + lettera di presentazione su misura per l'annuncio, diagnostica del CV, mascheramento dei dati personali nel browser.
- **Kit per i colloqui** — brief di preparazione, colloquio simulato dal vivo, two-pager, piano di networking, piano di carriera, orientamento professionale.
- **Statistiche** — cinque schede: report di mercato con IA, analisi della propria pipeline, trend dei ruoli target, pattern di rifiuto e il riepilogo Lifetime inoltrato dal progetto padre.
- **Aiuto IA fondato** — assistente «Chiedi alla documentazione» che risponde solo dalla guida integrata, più un contatore di utilizzo e costi dell'IA.
- **Sicurezza al primo posto** — CSP rigorosa (niente script inline), protezione SSRF, sanitizzatori XSS a confine unico e un rigoroso contratto di sola lettura verso il progetto padre.

## Mappa della documentazione

> **Nota:** le pagine di riferimento dettagliate sono mantenute **solo in inglese**.

| Pagina | Contenuto |
|---|---|
| [Getting-Started](Getting-Started) | Requisiti, installazione, avvio, come viene individuato il progetto padre. |
| [Architecture](Architecture) | Orchestratore Express + 39 moduli di route, la SPA, i due registri dello scanner, i flussi di dati. |
| [Features](Features) | Ogni vista `#/` e le route API che la supportano. |
| [API-Reference](API-Reference) | La superficie REST + SSE raggruppata per modulo. |
| [Scanner-Providers](Scanner-Providers) | I 118 adattatori EN + 5 fonti RU, come aggiungerne uno. |
| [Security](Security) | CSP, protezione SSRF, confini XSS, rate limiting. |
| [Testing-and-QA](Testing-and-QA) | Piramide dei test, gate CI, metodologia QA. |
| [Localization](Localization) | 16 lingue, file dizionario, RTL, parità della guida. |
| [Release-Process](Release-Process) | Bump di versione, parità ×18, tag → release → pubblicazione. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Problemi comuni e lezioni apprese sul campo. |

## Collegamenti

- **Repository:** https://github.com/Fighter90/career-ops-ui
- **Progetto padre:** https://github.com/Fighter90/career-ops · documentazione: https://career-ops.org/docs
- **Release:** https://github.com/Fighter90/career-ops-ui/releases

## Lingue

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Türkçe](Home-(Türkçe))
