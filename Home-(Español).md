# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Una interfaz web limpia, al estilo de documentación, para el pipeline de búsqueda de empleo con IA [career-ops](https://github.com/Fighter90/career-ops).** Busca, evalúa, investiga a fondo, aplica y haz seguimiento de cada oferta desde una sola pestaña del navegador.

> Versión actual: **v1.271.16** · Node ≥ 18 · Express 4 + SPA en JavaScript vanilla · 141 adaptadores de escaneo · 40 módulos de rutas · 19 idiomas de interfaz · 8561 tests unitarios.
>
> _Interfaz no oficial — sin afiliación ni respaldo de career-ops / santifer._

## Qué es

`career-ops-ui` es una **aplicación de página única (Express + JavaScript vanilla)** que pone una superficie tipo CRM sobre el sistema CLI [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). No reemplaza a career-ops — se ejecuta **dentro** de un proyecto career-ops como `career-ops/web-ui/` y lee/escribe los mismos archivos (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) a través de la carpeta padre vía `../`.

La CLI sigue siendo dueña de los comandos slash y el rellenado de formularios; la SPA te da un panel visual sobre los mismos datos. Sin cuentas en la nube, sin telemetría, sin envíos automáticos.

## Capacidades clave

- **Escaneo de portales sin tokens** — 123 adaptadores auto-registrados (118 EN + 5 RU) consultan APIs públicas de bolsas de trabajo directamente, sin coste de LLM.
- **Evaluación de ofertas e informes** — rúbrica de 6 dimensiones (0.0–5.0), investigación profunda de empresas, CVs en PDF/DOCX.
- **Tracker de candidaturas** — embudo completo con el estado canónico `Hired` y banner de empleo conseguido.
- **CV Studio** — reescritura con tu voz, CV + carta adaptados a la oferta, diagnóstico de currículum, enmascarado de PII en el navegador.
- **Kit de entrevistas** — briefings de preparación, entrevista simulada en vivo, two-pager, plan de networking, plan de carrera, orientación profesional.
- **Estadísticas** — cinco pestañas: informe de mercado con IA, analítica del pipeline propio, tendencia de roles, patrones de rechazo y el resumen Lifetime del proyecto padre.
- **Ayuda con IA fundamentada** — asistente «Pregunta a la documentación» que responde solo desde la guía integrada, más un medidor de uso y coste de IA.
- **Seguridad primero** — CSP estricta (sin scripts inline), protección SSRF, sanitizadores XSS de frontera única y contrato estricto de solo-lectura sobre el proyecto padre.

## Mapa de documentación

> **Nota:** las páginas de referencia detalladas se mantienen **solo en inglés**.

| Página | Contenido |
|---|---|
| [Getting-Started](Getting-Started) | Requisitos, instalación, arranque, cómo se localiza el proyecto padre. |
| [Architecture](Architecture) | Orquestador Express + 39 módulos de rutas, la SPA, los dos registros de escáner, flujos de datos. |
| [Features](Features) | Cada vista `#/` y las rutas API que la respaldan. |
| [API-Reference](API-Reference) | La superficie REST + SSE agrupada por módulo. |
| [Scanner-Providers](Scanner-Providers) | Los 118 adaptadores EN + 5 fuentes RU, cómo añadir uno. |
| [Security](Security) | CSP, guardia SSRF, fronteras XSS, limitación de tasa. |
| [Testing-and-QA](Testing-and-QA) | Pirámide de tests, puertas de CI, metodología QA. |
| [Localization](Localization) | 18 idiomas, diccionarios, RTL, paridad de la ayuda. |
| [Release-Process](Release-Process) | Bump de versión, paridad ×18, tag → release → publish. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Problemas comunes y lecciones aprendidas. |

## Enlaces

- **Repositorio:** https://github.com/Fighter90/career-ops-ui
- **Proyecto padre:** https://github.com/Fighter90/career-ops · documentación en https://career-ops.org/docs
- **Releases:** https://github.com/Fighter90/career-ops-ui/releases

## Idiomas

[English](Home) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
