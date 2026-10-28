# Roadmap — October 2026 (mirror of the Linear project)

The live task board is the Linear workspace **carrer-ops-ui** → project
«Дорожная карта career-ops-ui (октябрь 2026)» (issues CAR-1…). This page mirrors its
structure so a reader on GitHub sees the same plan. Issue texts are in Russian on
Linear; this page is the English summary.

Plan source: `docs/sdd/PLAN.md` (order) · `docs/sdd/BACKLOG.md` (items) ·
`docs/sdd/HANDOFF.md` (rules + ship train).

## Shipped

- **v1.240.0** — parent parity @ `62905981` (109 sources) + pipeline checklist (#380).
- **v1.241.0** — review hardening (security, crash, data-loss) + job map (#381), 28-agent code review closure.
- **v1.241.1** — evaluations end to end in every locale (192 KB context budget, 300 s timeout, hi/ja language lock), job map long locations, deploy vs the hourly scan (timers hold/resume), job map on cvstart.org ×17.
- **v1.242.0** — sources correctness (Phase 2): `_shape.mjs` page-1 throws across ~40 sources, justjoin/nofluffjobs/himalayas/jobicy alive again, exact-host adapter pins (SSRF), workday/telegram/tencent pagination, remote-RE tightening. Tests 4419 → 4812; coverage 98.15 % line / 89.36 % branch. Spec: `docs/sdd/specs/2026-10-07-sources-correctness-v1.242.0.md`.
- **v1.243.0/1/2** — client fixes (Phase 3): unsaved-edit buffers (cv/career-plan), outcome modal closes on navigation, Unicode salary/keyword parsing, cv-diagnostics i18n ×17, detect(da/da-DK), CSS AA contrast contracts, SPA-fallback 404. Tests 4812 → 5036 (+ hotfixes → 5045). Spec: `docs/sdd/specs/2026-10-08-client-fixes-v1.243.0.md`.
- **v1.244.0** — #/scan redesign (Phase 4): two-line row anatomy, boost/fit/score icons with localized aria-labels, title hygiene (country split), pagination (50/page, DOM budget), layout contracts. Tests → 5036. PR #409.
- **v1.244.1** — regression hotfix: icon aria-label interpolation ({band}/{by}/{score}), 4-segment title country guard, ISO datetime meta dates. CAR-36 modal fix verified on prod. PR #411.
- **v1.244.2** — scan chrome polish (CAR-46) + results-table hardening (CAR-47): launcher card, terminal status bar (state dot, reduced-motion), capped reposts disclosure (sticky header), filters grid; salary-head clamp (blurb → tooltip), empty-title fallback, seniority nowrap, muted «◎ —» for unscored rows, aux layout contract on the content element. Tests 5045 → 5068. PR #413. Prod verified (15/15 smoke + targeted chrome checks).
- **v1.245.0** — Tamil (தமிழ்) as the 18th UI locale (Phase 5, CAR-59): 1449-key dict full parity, docs/help/ta.md (33 H2/125 H3), detect(ta/ta-IN/ta-LK), gates 17→18 (incl. the missing CI `hi`). Tests 5068 → 5075. PR #414. Prod verified 15/15.
- **v1.246.0** — design-QA top-10 fixes (CAR-48…58): apply-dark callout blocker (≈1.0:1 → ≈7.4:1), RTL bidi isolation, CV markdown LTR, reports DATE nowrap, sidebar/HUD + FAB clearance, mobile scan wrap, map controls dark, activity slugs ×18, assessments labels. Tests 5075 → 5090. PRs #415/#416. Prod verified 15/15 + targeted checks.
- **v1.247.0** — design sweep tail (CAR-49…58 minors): dark map tiles (CSS-inverted OSM + keyed Carto preset, CSP img-src extended, live theme remount), .callout--warn dark variants, unified icon systems, designed empty states, UI.pageMeta meta pattern, config displayPath, form-label hygiene ×18. Tests 5090 → 5116. PRs #415-tail #418. Prod verified 15/15 + map-filter check. **cvstart.org: Tamil landing (PR #419) — site now 18 locales, /ta/ live.**
- **v1.248.0** — parent parity (6290598 → fbdf7004, 44 commits): gupy API → portal.gupy.io + real filter names + confidencial exact-drop + max_pages 100; workable multi-country fold by URL; liveness banner line-awareness; radancy sibling job-location; smartrecruiters configured-slug fallback. No-ports documented; follow-up CAR-60 (location-filter always_allow). Tests 5116 → 5130. PR #423. Prod 15/15.
- **v1.248.1** — location_filter tiers (CAR-60): always_allow beats block (workable merged-cell consumer case in the parent form), block_hard beats always_allow, strict counts block_hard; README language lines ×18 gained the missing Tamil entry. Tests 5130 → 5136. PR #424. Prod 15/15.
- **v1.248.2** — regression round (CAR-61…68): auto-pipeline empty-JD gate 200 chars (no more t-role junk reports; 42 on prod), post-qa-cleanup dry-run/apply + backups (prod cleanup awaits explicit yes), lang-check ta, SCORE parser real formats + SCORE-only logging, tracker statuses ×18, honest ETA ~2–4 min + A–G, a11y contrast/chip, UI polish ×7. Tests 5136 → 5170. PR #426. Prod 15/15; remote-qa ar/ja re-run green.
- **v1.248.3** — regression follow-up: auto-pipeline validates BEFORE saving (no score / missing A–G → `rejected:true` at the evaluate step — no report file, no tracker row), `guessCompanyRole` EMPTY_DOMAINS (t.me/telegram.me/vk/linkedin never filed as the employer; Telegram channel-name fallback), post-qa-cleanup reads the header score first (would have deleted real Telegram postings), map attribution lifted above the docs FAB, dash-chip labels ≥4.5:1. Tests 5170 → 5177. PR #427.
- **v1.248.4** — t.me role chain (CAR-61 continuation): RU+EN role keywords (разработчик…директор, DevOps/SRE — the old list was EN-only), report-header role via parseReportHeader, identity gate BEFORE the LLM call (rejected:true at fetch, provider stub never called), t.me/s/ preview prefix skipped, «Компания: X» honoured; README translations block regenerated ×18 from one canonical list + CI parity test (17 links, no self); deploy.yml recon: eval-timer honours rejected. Tests 5177 → 5181. PR #430. Prod 15/15 + attribution/chip checks.
- **v1.248.5** — t.me single-post entries fetch the embed form (`?embed=1&mode=tme`, post text from `.tgme_widget_message_text` / `og:description`; no text → rejected:true), pipeline skip contract server-side (a rejected entry is marked in a `## Rejected` section of `data/pipeline.md` and the eval timer skips it naturally), Ukrainian А Б В Г Д Є Ж ordinal headings accepted as a sequence (blocks C/D/F/G went missing on prod), offline tests (`_setLookup` hook in safe-fetch). Tests 5181 → 5189. PR #432.
- **v1.248.6** — Telegram line structure (`<br>`/blockquote → newline, numeric entities decoded — «Компания : X» with a space now matches), the tracker role comes from the report header (`# <Role> — <Company>` keeps the role side), `## Rejected` heading created once, domain-root check fires before the fetch, recon/cleanup-plan/link-check honesty. Tests 5189 → 5191. PR #434.
- **v1.248.7** — the header role reads the parent's actual H1 convention `# Evaluation: {Company} — {Role}` (v1.248.6 had filed the company as the role), a wrong-language report surfaces as a WARNING (saves, does not reject), model chatter before the H1 sliced off at save; the opening language mandate softened (fused with the machine-format requirement). Tests 5191 → 5196. PR #437.
- **v1.248.8** — parent parity fbdf7004 → 1db6517a (115 commits): the new PageUp source, `extractCellUrl` in parsers.mjs (tracker URL cells as markdown links — the href is the dedup key), the Assessment state in the states fallback; ta/ja language work (CAR-74/75/76): looping-report detection (`cutRepeatedBlockHeadings`), heading skeleton for non-EN reports, lang-check script share is prose-only. Tests 5196 → 5219. PR #439.
- **v1.249.0** — @bullitt186's relevance-first commute map: upstream commute integration (read-only projection of career-ops-plugin-commute v0.2.0, joined by canonical posting URL), score/commute decision filters with persistent preferences and Reset, full-height phone map with tap-to-peek, tracker commute lens (Location/Drive columns); maintainer fixes landed with the contributor's branch. Tests 5219 → 5245.
- **v1.250.0** — map job locator + text search (owner request): a job LOCATOR select above the map lists the visible post-filter jobs, pans to the circle and opens the peek (desktop included), and a text search narrows the map by company/title — both persist in map-prefs; docs FAB hidden on #/map. Tests 5245. PR #442.
- **v1.251.0** — the map select FILTERS by SPECIALIZATION from the settings (`config/profile.yml → target_roles.primary`: per-role token list, word-bounded match on the posting title) — the owner's correction: v1.250.0's job-list locator was the wrong lens and is gone. Tests 5245. PR #443.
- **v1.251.1** — the specialization matcher keeps only DISTINCTIVE tokens (seniority and generic job nouns dropped; whole-phrase fallback — «Senior PHP Developer» no longer matches «Senior Java Developer»), remote-qa splits shape from language (A–G judged only by block/summary/looping codes), map toolbar 50/50 at 390 px, dead CSS removed. Tests 5245. PR #444.
- **v1.252.0** (2026-10-17) — parent parity: fork synced with career-ops-hq (264 commits, parent 1.37.0, base 139efe1b); SPA code unchanged — docs train + parent re-pin; vi market mode, Tech in Asia board, 8 Block G signals ride the base.
- **v1.252.1** (2026-10-17) — FIX-PROMPT v1.252.0: wiki-banner gate (scripts/wiki-banner-check.mjs: banner == package.json + live registry counters, language-agnostic by shape); locale directive overrides the profile's language.output and the JD language; ta FORM looping watch.
- **v1.253.0** (2026-10-24) — parent parity 1.38.0 (fork 4a1537bc, 278 commits): 10 new scan sources (Atlassian, BWI, Computrabajo, Dover, Google, Kalibrr, Magneto365, Platsbanken, Tech in Asia, Zoho Recruit) — registry 120 sources / 115 adapters; role-matcher #5688; ports survived a max-rigor Opus 5-5 review; product-wide max-model sweep filed CAR-90…94.
- **v1.261.0** (2026-10-28) — the full-review wave complete (FULL-R1 CSRF acting-GET gate + locked pipeline writes, FULL-R2 SSRF cluster in sources, FULL-R4 stripDangerousMarkdown prose corruption, FULL-M2 transport, FULL-M3 shape guards + pinned overrides, FULL-M4 logo bytes + batch single-flight, FULL-M5 one provider cascade, FULL-M1/M6 locked shared-file writes + client consolidation) + CAR-147 locale-aware eval ceiling, CAR-133 cvstart.org landing v2, CAR-135 help ×19 for UI v2, CAR-148/149 ru A–G map fix, CAR-150 pipeline undo comp, the language-switch `#/scan` fix (#534), R3 token / R4 skeleton fixes. Tests 5988 → 6531; browser 171 pass / 1 opt-in skip. Registry 121 sources (116 EN + 5 RU) · 116 adapters · 39 routes · 19 locales. Deployed to resumecraft.ru, verify 401. **Linear → Done: CAR-133, CAR-135, CAR-136, CAR-148, CAR-149, CAR-159, CAR-160, CAR-162, CAR-165.**

## Open phases (Linear → concern)

| Linear | Concern | Phase |
|---|---|---|
| CAR-133, CAR-135, CAR-136, CAR-148, CAR-149, CAR-159, CAR-160, CAR-162, CAR-165 ✅ (v1.261.0) | **v1.261.0 — full-review wave + docs v2 wave** — SHIPPED (see Shipped; deployed, verify 401) | — |
| CAR-137 | **Contextual hints ×19** («?» у заголовков, тултипы, пустые состояния, тексты ошибок) — In Progress: PR #550 + hints-agent | — |
| CAR-139 | **README ×19 / wiki / CONVENTIONS / QA-prompt sync with UI v2** — agent in flight | — |
| CAR-140 | **Regenerate all screenshots** (README ×19, wiki, cvstart.org, справка, OG) — phase A: PR #551, phase B: agent | — |
| CAR-138 | **cvstart.org /help, /methodology, FAQ, лендинг ×19 под UI v2** — scoping | — |
| CAR-141 | **cvstart.org интерактив** (copy feedback, видео-превью старого UI, англ. комментарии) — open | — |
| CAR-8…CAR-16 ✅ (v1.242.0) | **v1.242.0 — sources correctness** — SHIPPED (see Shipped) | 2 |
| CAR-18…CAR-24, CAR-36…CAR-43 ✅ | **v1.243.0/1/2 — client** — SHIPPED (see Shipped) | 3 |
| CAR-25 ✅ (v1.244.0/v1.244.1) | **v1.244.0 — #/scan redesign** — SHIPPED (see Shipped) | 4 |
| CAR-26 ✅ (v1.245.0) | **v1.245.0 — Tamil locale (ta), the 18th language** — SHIPPED (see Shipped) | 5 |
| CAR-27 ✅ (v1.246.0) | **v1.246.0 — upstream ports** (liveness, inline tracker status, Anthropic model ids, fix-report-links runner, Gem isoCountry) — SHIPPED (see Shipped) | 6 |
| CAR-28 | Operator actions (secrets → production environment, tags on the server) | — |
| CAR-29 | UI redesign pass (Higgsfield MCP) — senior-level visual quality on top of the a11y fixes | — |
| CAR-31…CAR-35 | **Documentation**: in-app help ×17 actualization, system-prompt docs review, whole-project docs review, cvstart.org review, cvstart.org help actualization | — |

## Standing process (every release, no exceptions)

1. Gates: `npm run test:ci` + `npm run test:e2e:browser` + `node evals/workflow/run.mjs` — all green before the PR.
2. Ship train per `docs/sdd/HANDOFF.md`: PR → CI → squash-merge → tag → Release → publish-package → Pages → **resumecraft.ru deploy (`mode=deploy`) → `mode=verify`** → Playwright pass on prod → wiki refresh → `PROGRESS.md`.
3. **Full regression after every release — both stands**: local `127.0.0.1:4317` and prod (resumecraft.ru), all views, ×19 locales, LLM providers (live via `remote-qa.yml -f live=true`), scanner (`-f scan=true`), plus an adversarial Playwright pass (creds via env, never committed).
4. A `qa/QA-REGRESSION-PROMPT-vX.Y.Z.md` is written per release (previous one archived to `qa/archive/`).
5. `CHANGELOG.md` + `CHANGELOG.<locale>.md` ×19 updated in the same release (one agent per locale; English is the source of truth; changelog parity + `locale-fanout-integrity` grader green).
6. **A spec per phase/release in `docs/sdd/specs/`** (template `_TEMPLATE.md`), Verification filled with real output before merge.
7. Wiki refreshed in the same release: Home ×19 banners, Scanner-Providers, Testing-and-QA / Release-Process counts, this Roadmap page.
8. cvstart.org rebuilt after all 19 changelogs are final (`cd site && npm run build`; `grep -L 'X.Y.Z' site/src/content/changelog/*.md` prints nothing).
9. **Linear statuses move with the work**: In Progress when an agent starts, In Review when the PR is up, Done only when deployed and verified — with an evidence comment (counts, run links). Bugs found in regression become Linear issues immediately and are executed until done.
10. **Every PR is merged into `main` once CI is green** — squash-merge, branch deleted, work continues from fresh `main`. No PR lingers open across sessions; a later finding is a new commit/PR on top of main, never a stranded branch.

The canonical rules block lives in `docs/sdd/HANDOFF.md` → *Post-release standing rules* (user-mandated 2026-10-07).
