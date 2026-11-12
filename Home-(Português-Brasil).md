# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Uma interface web limpa, em estilo de documentação, para o pipeline de busca de emprego com IA [career-ops](https://github.com/Fighter90/career-ops).** Pesquise, avalie, investigue a fundo, candidate-se e acompanhe cada vaga em uma única aba do navegador.

> Versão atual: **v1.271.14** · Node ≥ 18 · Express 4 + SPA em JavaScript vanilla · 140 adaptadores de varredura · 40 módulos de rotas · 19 idiomas de interface · 8411 testes unitários.
>
> _Interface não oficial — sem afiliação ou endosso de career-ops / santifer._

## O que é

`career-ops-ui` é um **aplicativo de página única (Express + JavaScript vanilla)** que coloca uma superfície estilo CRM sobre o sistema CLI [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). Ele não substitui o career-ops — roda **dentro** de um projeto career-ops como `career-ops/web-ui/` e lê/escreve os mesmos arquivos (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) através da pasta pai via `../`.

A CLI continua dona dos comandos slash e do preenchimento de formulários; a SPA oferece um painel visual sobre os mesmos dados. Sem contas na nuvem, sem telemetria, sem envio automático.

## Principais recursos

- **Varredura de portais sem tokens** — 123 adaptadores auto-registrados (118 EN + 5 RU) consultam APIs públicas de vagas diretamente, com custo zero de LLM.
- **Avaliação de vagas e relatórios** — rubrica de 6 dimensões (0.0–5.0), pesquisa profunda de empresas, currículos em PDF/DOCX.
- **Tracker de candidaturas** — funil completo com o status canônico `Hired` e banner de emprego conquistado.
- **CV Studio** — reescrita com a sua voz, CV + carta adaptados à vaga, diagnóstico de currículo, mascaramento de PII no navegador.
- **Kit de entrevistas** — briefings de preparação, entrevista simulada ao vivo, two-pager, plano de networking, plano de carreira, orientação profissional.
- **Estatísticas** — cinco abas: relatório de mercado com IA, análise do próprio pipeline, tendência de cargos, padrões de rejeição e o resumo Lifetime do projeto pai.
- **Ajuda com IA fundamentada** — assistente «Pergunte à documentação» que responde apenas a partir do guia integrado, além de um medidor de uso e custo de IA.
- **Segurança em primeiro lugar** — CSP rígida (sem scripts inline), proteção SSRF, sanitizadores XSS de fronteira única e contrato estrito de somente-leitura sobre o projeto pai.

## Mapa da documentação

> **Nota:** as páginas de referência detalhadas são mantidas **apenas em inglês**.

| Página | Conteúdo |
|---|---|
| [Getting-Started](Getting-Started) | Requisitos, instalação, inicialização, como o projeto pai é localizado. |
| [Architecture](Architecture) | Orquestrador Express + 39 módulos de rotas, a SPA, os dois registros do scanner, fluxos de dados. |
| [Features](Features) | Cada visão `#/` e as rotas de API por trás dela. |
| [API-Reference](API-Reference) | A superfície REST + SSE agrupada por módulo. |
| [Scanner-Providers](Scanner-Providers) | Os 118 adaptadores EN + 5 fontes RU, como adicionar um novo. |
| [Security](Security) | CSP, proteção SSRF, fronteiras XSS, limitação de taxa. |
| [Testing-and-QA](Testing-and-QA) | Pirâmide de testes, portões de CI, metodologia de QA. |
| [Localization](Localization) | 18 idiomas, dicionários, RTL, paridade da ajuda. |
| [Release-Process](Release-Process) | Bump de versão, paridade ×18, tag → release → publish. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Problemas comuns e lições aprendidas. |

## Links

- **Repositório:** https://github.com/Fighter90/career-ops-ui
- **Projeto pai:** https://github.com/Fighter90/career-ops · documentação em https://career-ops.org/docs
- **Releases:** https://github.com/Fighter90/career-ops-ui/releases

## Idiomas

[English](Home) · [Español](Home-(Español)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
