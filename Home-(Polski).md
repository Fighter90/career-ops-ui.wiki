# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Przejrzysty interfejs webowy w stylu dokumentacji dla pipeline'u poszukiwania pracy z AI [career-ops](https://github.com/Fighter90/career-ops).** Wyszukuj, oceniaj, badaj dogłębnie, aplikuj i śledź każdą ofertę z jednej karty przeglądarki.

> Aktualne wydanie: **v1.271.10** · Node ≥ 18 · Express 4 + SPA w czystym JS · 140 adapterów skanera · 40 modułów tras · 19 języków interfejsu · 8295 testów jednostkowych.
>
> _Nieoficjalny interfejs — bez powiązań i bez rekomendacji career-ops / santifer._

## Czym jest

`career-ops-ui` to **aplikacja jednostronicowa (Express + czysty JavaScript)**, która nakłada interfejs w stylu CRM na system CLI [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). Nie zastępuje career-ops — działa **wewnątrz** projektu career-ops jako `career-ops/web-ui/` i czyta/zapisuje te same pliki (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) poprzez katalog nadrzędny `../`.

CLI nadal odpowiada za komendy slash i wypełnianie formularzy; SPA daje wizualny panel nad tymi samymi danymi. Bez kont w chmurze, bez telemetrii, bez automatycznego wysyłania.

## Kluczowe możliwości

- **Skanowanie portali bez tokenów** — 123 samorejestrujących się adapterów (118 EN + 5 RU, w tym polskie boardy JustJoin.it, NoFluffJobs, SolidJobs) odpytuje publiczne API job boardów bezpośrednio, bez kosztów LLM.
- **Ocena ofert i raporty** — sześciowymiarowa rubryka 0.0–5.0, dogłębny research firm, generowanie CV w PDF/DOCX.
- **Tracker aplikacji** — pełny lejek z kanonicznym statusem `Hired` i banerem „praca zdobyta".
- **CV Studio** — przepisywanie w Twoim stylu, CV + list motywacyjny dopasowane do oferty, diagnostyka CV, maskowanie danych osobowych w przeglądarce.
- **Zestaw do rozmów kwalifikacyjnych** — briefy przygotowawcze, symulowana rozmowa na żywo, two-pager, plan networkingu, plan kariery, orientacja zawodowa.
- **Statystyki** — pięć zakładek: raport rynkowy AI, analityka własnego pipeline'u, trend docelowych ról, wzorce odrzuceń oraz podsumowanie Lifetime przekazywane z projektu nadrzędnego.
- **Ugruntowana pomoc AI** — asystent „Zapytaj dokumentację" odpowiadający wyłącznie na podstawie wbudowanego przewodnika, plus licznik zużycia i kosztów AI.
- **Bezpieczeństwo przede wszystkim** — ścisła CSP (bez skryptów inline), ochrona SSRF, sanityzatory XSS o pojedynczej granicy i ścisły kontrakt tylko-do-odczytu wobec projektu nadrzędnego.

## Mapa dokumentacji

> **Uwaga:** szczegółowe strony referencyjne są utrzymywane **wyłącznie po angielsku**.

| Strona | Zawartość |
|---|---|
| [Getting-Started](Getting-Started) | Wymagania, instalacja, uruchomienie, wykrywanie projektu nadrzędnego. |
| [Architecture](Architecture) | Orkiestrator Express + 39 modułów tras, SPA, dwa rejestry skanera, przepływy danych. |
| [Features](Features) | Każdy widok `#/` i wspierające go trasy API. |
| [API-Reference](API-Reference) | Powierzchnia REST + SSE pogrupowana modułami. |
| [Scanner-Providers](Scanner-Providers) | 118 adapterów EN + 5 źródeł RU, jak dodać nowy. |
| [Security](Security) | CSP, ochrona SSRF, granice XSS, limitowanie żądań. |
| [Testing-and-QA](Testing-and-QA) | Piramida testów, bramki CI, metodologia QA. |
| [Localization](Localization) | 16 języków, słowniki, RTL, parytet pomocy. |
| [Release-Process](Release-Process) | Podbicie wersji, parytet ×18, tag → release → publikacja. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Typowe problemy i wyciągnięte wnioski. |

## Linki

- **Repozytorium:** https://github.com/Fighter90/career-ops-ui
- **Projekt nadrzędny:** https://github.com/Fighter90/career-ops · dokumentacja: https://career-ops.org/docs
- **Wydania:** https://github.com/Fighter90/career-ops-ui/releases

## Języki

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
