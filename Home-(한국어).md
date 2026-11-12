# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**AI 구직 파이프라인 [career-ops](https://github.com/Fighter90/career-ops)를 위한 깔끔한 문서 스타일 웹 인터페이스.** 하나의 브라우저 탭에서 모든 공고를 검색하고, 평가하고, 심층 조사하고, 지원하고, 추적하세요.

> 현재 릴리스: **v1.271.11** · Node ≥ 18 · Express 4 + 바닐라 JS SPA · 스캐너 어댑터 140개 · 라우트 모듈 40개 · UI 로케일 19개 · 단위 테스트 8302개.
>
> _비공식 UI — career-ops / santifer와 제휴하거나 보증받지 않았습니다._

## 개요

`career-ops-ui`는 [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops) CLI 구직 시스템 위에 CRM 스타일 브라우저 화면을 얹는 **Express + 바닐라 JavaScript 단일 페이지 앱**입니다. career-ops를 대체하지 않으며, career-ops 프로젝트 **내부**의 `career-ops/web-ui/`로 실행되어 상위 폴더(`../`)를 통해 동일한 파일(`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …)을 읽고 씁니다.

슬래시 커맨드 모드와 폼 자동 입력은 계속 CLI가 담당하고, SPA는 같은 데이터 위의 시각적 대시보드를 제공합니다. 클라우드 계정 없음, 텔레메트리 없음, 자동 제출 없음.

## 주요 기능

- **토큰 제로 포털 스캔** — 자동 등록되는 어댑터 123개(EN 118 + RU 5)가 공개 채용 보드 API를 직접 호출하며 LLM 비용이 들지 않습니다.
- **공고 평가 및 리포트** — 6개 차원 0.0–5.0 루브릭 평가, 기업 심층 리서치, PDF/DOCX 이력서 생성.
- **지원 트래커** — 정식 `Hired` 상태와 취업 축하 배너를 포함한 전체 퍼널.
- **CV Studio** — 목소리 매칭 리라이트, JD 맞춤 CV + 커버레터, 이력서 진단, 브라우저 내 PII 마스킹.
- **면접 도구 모음** — 면접 준비 브리핑, 라이브 모의 면접, 투페이저, 네트워킹 플랜, 커리어 플랜, 커리어 오리엔테이션.
- **통계** — 다섯 개 탭: AI 시장 리포트, 내 파이프라인 분석, 목표 직무 트렌드, 탈락 패턴, 그리고 상위 프로젝트에서 릴레이하는 Lifetime 요약.
- **근거 기반 AI 도움말** — 내장 도움말 가이드에서만 답하는 «문서에 물어보기» 어시스턴트와 AI 사용량·비용 HUD.
- **보안 우선** — 엄격한 CSP(인라인 스크립트 금지), SSRF 가드, 단일 경계 XSS 새니타이저, 상위 프로젝트 읽기 전용 계약.

## 문서 지도

> **참고:** 상세 레퍼런스 페이지는 **영어로만** 관리됩니다.

| 페이지 | 내용 |
|---|---|
| [Getting-Started](Getting-Started) | 요구 사항, 설치, 실행, 상위 프로젝트 탐색 방식. |
| [Architecture](Architecture) | Express 오케스트레이터 + 라우트 모듈 39개, SPA, 두 개의 스캐너 레지스트리, 데이터 흐름. |
| [Features](Features) | 모든 `#/` 뷰와 이를 지원하는 API 라우트. |
| [API-Reference](API-Reference) | 모듈별로 정리한 REST + SSE 표면. |
| [Scanner-Providers](Scanner-Providers) | EN 어댑터 118개 + RU 소스 5개, 새 어댑터 추가 방법. |
| [Security](Security) | CSP, SSRF 가드, XSS 경계, 레이트 리밋. |
| [Testing-and-QA](Testing-and-QA) | 테스트 피라미드, CI 게이트, QA 방법론. |
| [Localization](Localization) | 로케일 16개, 사전 파일, RTL, 도움말 패리티. |
| [Release-Process](Release-Process) | 버전 범프, ×18 패리티, 태그 → 릴리스 → 퍼블리시. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | 자주 겪는 문제와 축적된 교훈. |

## 링크

- **저장소:** https://github.com/Fighter90/career-ops-ui
- **상위 프로젝트:** https://github.com/Fighter90/career-ops · 문서: https://career-ops.org/docs
- **릴리스:** https://github.com/Fighter90/career-ops-ui/releases

## 언어

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Français](Home-(Français)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
