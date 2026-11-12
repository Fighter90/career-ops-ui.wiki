# career-ops-ui

<p align="center"><img src="https://raw.githubusercontent.com/Fighter90/career-ops-ui/main/images/providers.png" alt="18 LLM providers — real brand logos" width="760"></p>

**Une interface web épurée, façon documentation, pour le pipeline de recherche d'emploi IA [career-ops](https://github.com/Fighter90/career-ops).** Recherchez, évaluez, approfondissez, candidatez et suivez chaque offre depuis un seul onglet de navigateur.

> Version actuelle : **v1.271.16** · Node ≥ 18 · Express 4 + SPA en JavaScript vanilla · 141 adaptateurs de scan · 40 modules de routes · 19 langues d'interface · 8561 tests unitaires.
>
> _Interface non officielle — sans affiliation ni approbation de career-ops / santifer._

## Qu'est-ce que c'est

`career-ops-ui` est une **application monopage (Express + JavaScript vanilla)** qui pose une surface de type CRM au-dessus du système CLI [`Fighter90/career-ops`](https://github.com/Fighter90/career-ops). Elle ne remplace pas career-ops — elle s'exécute **à l'intérieur** d'un projet career-ops sous `career-ops/web-ui/` et lit/écrit les mêmes fichiers (`cv.md`, `config/profile.yml`, `data/applications.md`, `reports/`, `portals.yml`, …) via le dossier parent `../`.

La CLI reste maîtresse des commandes slash et du remplissage de formulaires ; la SPA offre un tableau de bord visuel sur les mêmes données. Pas de compte cloud, pas de télémétrie, pas d'envoi automatique.

## Capacités clés

- **Scan de portails sans tokens** — 123 adaptateurs auto-enregistrés (118 EN + 5 RU) interrogent directement les API publiques des job boards, sans coût LLM.
- **Évaluation d'offres et rapports** — grille à 6 dimensions (0.0–5.0), recherche approfondie d'entreprises, CV en PDF/DOCX.
- **Suivi des candidatures** — entonnoir complet avec le statut canonique `Hired` et une bannière « emploi décroché ».
- **CV Studio** — réécriture dans votre voix, CV + lettre de motivation adaptés à l'offre, diagnostic de CV, masquage des données personnelles dans le navigateur.
- **Boîte à outils entretien** — briefs de préparation, entretien simulé en direct, two-pager, plan de networking, plan de carrière, orientation professionnelle.
- **Statistiques** — cinq onglets : rapport de marché IA, analyse de votre pipeline, tendance des postes cibles, motifs de refus et le récapitulatif Lifetime relayé depuis le projet parent.
- **Aide IA fondée** — assistant « Demandez à la doc » qui répond uniquement à partir du guide intégré, plus un compteur d'usage et de coût IA.
- **Sécurité d'abord** — CSP stricte (aucun script inline), protection SSRF, assainisseurs XSS à frontière unique et contrat strict de lecture seule sur le projet parent.

## Carte de la documentation

> **Remarque :** les pages de référence détaillées sont maintenues **uniquement en anglais**.

| Page | Contenu |
|---|---|
| [Getting-Started](Getting-Started) | Prérequis, installation, démarrage, résolution du projet parent. |
| [Architecture](Architecture) | Orchestrateur Express + 39 modules de routes, la SPA, les deux registres du scanner, flux de données. |
| [Features](Features) | Chaque vue `#/` et les routes API qui la soutiennent. |
| [API-Reference](API-Reference) | La surface REST + SSE groupée par module. |
| [Scanner-Providers](Scanner-Providers) | Les 118 adaptateurs EN + 5 sources RU, comment en ajouter un. |
| [Security](Security) | CSP, garde SSRF, frontières XSS, limitation de débit. |
| [Testing-and-QA](Testing-and-QA) | Pyramide de tests, portes CI, méthodologie QA. |
| [Localization](Localization) | 16 langues, dictionnaires, RTL, parité de l'aide. |
| [Release-Process](Release-Process) | Montée de version, parité ×18, tag → release → publication. |
| [Troubleshooting-FAQ](Troubleshooting-FAQ) | Problèmes courants et leçons durement apprises. |

## Liens

- **Dépôt :** https://github.com/Fighter90/career-ops-ui
- **Projet parent :** https://github.com/Fighter90/career-ops · documentation : https://career-ops.org/docs
- **Releases :** https://github.com/Fighter90/career-ops-ui/releases

## Langues

[English](Home) · [Español](Home-(Español)) · [Português (Brasil)](Home-(Português-Brasil)) · [한국어](Home-(한국어)) · [日本語](Home-(日本語)) · [Русский](Home-(Русский)) · [简体中文](Home-(简体中文)) · [繁體中文](Home-(繁體中文)) · [Polski](Home-(Polski)) · [Українська](Home-(Українська)) · [Dansk](Home-(Dansk)) · [العربية](Home-(العربية)) · [Deutsch](Home-(Deutsch)) · [Italiano](Home-(Italiano)) · [Türkçe](Home-(Türkçe))
