---
id: produit-home
title: État Produit — Suivi & Couverture Fonctionnelle
doc_type: moc
statut: active
version: 1.0
date: "09/06/2026"
auteur: Pierre MICHEL
review_cycle: weekly
tags: [produit, suivi, parite, plane, backlog]
related:
  - "../../Brain_OS.md"
  - "../13-roadmap/Roadmap_Backlog.md"
---
<!--
Logo établissement : assets/images/logo_metz_numeric_school.svg
Logo projet        : assets/images/logo_taskforce.png
-->

# 🚧 État Produit — Suivi & Couverture Fonctionnelle

**Version :** 1.0  
**Date :** 09/06/2026  
**Auteur(s) :** Pierre MICHEL

[![Type: Suivi Produit](https://img.shields.io/badge/Type-Suivi%20Produit-orange?style=for-the-badge)]() [![Cible: Niveau catégorie](https://img.shields.io/badge/Cible-Niveau%20cat%C3%A9gorie-blue?style=for-the-badge)]() [![Statut: Actif](https://img.shields.io/badge/Statut-Actif-brightgreen?style=for-the-badge)]()

## Liens rapides

- [🧠 Brain OS — Hub](../../Brain_OS.md)
- [Fiche Frontend](./Frontend.md) · [Fiche Backend](./Backend.md)
- [Fiche Landing](./Landing.md) · [Fiche IA](./IA.md) · [Fiche Infra](./Infra.md)
- [Couverture du chat](./Couverture_du_chat.md) : les gestes de l'app, et la part que le chat sait faire (TF-J1-6)
- [Registre des outils](./Registre_des_outils.md) : les outils d'entreprise les plus utilisés (49 au 11/11/2026), et comment TaskForce s'y branche (séance n°22)
- [Guide de branchement](./Guide_de_branchement.md) : ce que la Présidence fait, outil par outil, pour brancher la première vague de J2 (R153, R154)
- [Backlog technique](../13-roadmap/Roadmap_Backlog.md) · [Problèmes connus](../09-audits/Problemes_Connus.md)

**Tags :** `#produit` `#suivi` `#parite` `#plane`

<p class="lead">
Objectif : amener TaskForce au niveau des <strong>outils de gestion de projet de référence</strong>
(Plane, Linear, GitHub Projects, Jira…) — gérer un projet complet avec tous
les à-côtés — <strong>avant</strong> de finaliser le mémoire. Ce dossier est le système de suivi du
produit : une <strong>fiche par répertoire</strong> (Frontend, Backend, Landing, IA, Infra) qui recense
ce qui est <strong>fait</strong>, <strong>en cours</strong>, <strong>à faire</strong>, avec des
<strong>références croisées FE↔BE</strong> permettant de générer automatiquement les tâches backend dont
le frontend a besoin.
</p>

> **Priorité actuelle : PRODUIT.** Le [mémoire RNCP](../16-memoire-rncp/README.md) reste en attente : on documente
> une fois que les preuves (features finies, tests, déploiement) existent.

## ▶ État & prochaine action

<div class="highlight-box">

**Bloc maintenu par l'agent** (cf. [`AGENTS.md`](../../AGENTS.md) §2-3) — recalculé après chaque tâche.

- **État (23/12/2026) :** l'étape 1, le web et les sources ([#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570)), est fusionnée dans `dev` (V139) après ses deux relectures (R159, R161). Sa suite ([#595](https://github.com/taskforce-project/taskforce-fullstack/pull/595)) porte ce qu'elles ont laissé pour après la fusion : un nom de site montré lisible et refusé en mots qu'on peut suivre, les phrases des règles sans référence interne, un port au-dessus de 65535 refusé, et une tâche qu'un agent a écrite par TaskForce tenue pour un contenu du dehors, comme un commentaire qu'un agent a écrit (V140), pour la mission comme pour Cortex. R159 et R161 la disent fusionnable, et leurs derniers constats y sont : elle est fusionnée dans `dev` le 23/12/2026. Sa suite ([#598](https://github.com/taskforce-project/taskforce-fullstack/pull/598)) : ce que `get_mission` redit de l'agent d'une mission, et le titre d'une issue venue du dehors qu'un geste redit, comptent pour Cortex comme un contenu du dehors ; la carte d'une action que Cortex propose dit pourquoi elle attend ; l'agent à l'essai ne répond plus seul sur une tâche importée, écrite ou commentée par un agent ; un vrai nom russe, bulgare ou grec n'est plus pris pour un sosie. Après les relectures, une clé de projet a la même forme quel que soit le chemin qui la crée, la raison de la carte nomme les issues par leur clé en mots simples, les sosies se jugent avec les deux listes de Chromium, et l'agent à l'essai ne compte pas ses propres commentaires. **Prochaine action :** la relecture de ce delta par af13 sur [#598](https://github.com/taskforce-project/taskforce-fullstack/pull/598), puis sa fusion ; ensuite, la ratification d'[ADR-032](../../recherche/decisions/ADR-032-DRAFT-la-lecture-du-web-exception-a-r1.md).
- **État (07/12/2026) :** l'étape 1 de la direction du 01/12, le web et les sources, est en PR vers `dev` ([#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570), après [#565](https://github.com/taskforce-project/taskforce-fullstack/pull/565), qui garde hors du dossier un secret de l'agent) : la lecture du web permise par défaut au socle 2 et gardée au dossier, les sources de la mission et de l'espace, le format `taskforce-evidence/2`, le vérificateur et la rubrique « What the agent read » ([ADR-032](../../recherche/decisions/ADR-032-DRAFT-la-lecture-du-web-exception-a-r1.md), en projet). **Prochaine action :** la relecture R159 de #565 puis de #570, avant leur fusion ; ensuite, la ratification d'ADR-032.
- **État (06/12/2026) :** l'étape 0 de la direction du 01/12 est en production desktop. La release 1.18.0 ([#558](https://github.com/taskforce-project/taskforce-fullstack/pull/558), sur le go de la Présidence le 06/12) porte TF-J2-7 sur `main`, et TaskForce Desktop 1.15.0 est publiée en préversion. La webapp n'est pas encore déployée : son hébergement est hors ligne.
- **État (03/12/2026) :** la direction du 01/12 a fixé les étapes ([Backlog](../13-roadmap/Roadmap_Backlog.md)). L'étape 0, finir TF-J2-7, est faite dans `dev` : le dossier complet et signé de chaque mission, son témoin dans la pull request, le vérificateur partagé et la page de vérification ([#551](https://github.com/taskforce-project/taskforce-fullstack/pull/551), fusionnée le 25/11 ; [#552](https://github.com/taskforce-project/taskforce-fullstack/pull/552) et [#555](https://github.com/taskforce-project/taskforce-fullstack/pull/555), fusionnées le 03/12/2026). Voir [Backend](./Backend.md), BE-J2-EVIDENCE, et [Frontend](./Frontend.md), FE-J2-VERIFICATION. Pas encore en production.
- **État (28/08/2026) — phase PRÉPA BÊTA FERMÉE :** décision 30/06 : **arrêt du dev de features**, focus tests + RGPD + sécu + déploiement (cf. `.ai/roadmap.md` §4). Branche `test/v1-hardening`. **CDC 100 % couvert** : le dernier reste de code (trou #4 « ajustements dynamiques ») est livré via **PROD-1.12 — redistribution proposée/validée** (`RedistributionService`/`Controller`, dialog « Rééquilibrer la charge », validé **e2e** + tests).
- **Tests (C18/C25) ✅ :** **backend 786 tests, 73,71 % lignes** (cf. Backend.md BE-QA-001, 22/07 ; couche IA/agent + outillage bêta ajoutés depuis) ; **frontend 746 tests, 92 % lignes** (périmètre logique) + **E2E Playwright 4/4** (auth + redistribution) ; JaCoCo + Vitest v8. Priorisation par criticité respectée (sécu/session/JWT/RGPD/paiement ~100 %).
- **Sécurité :** OWASP A01 (IDOR `AuthorizationService`+interceptor), A02 (chiffrement `EncryptedStringConverter`), **A05 en-têtes durcis testés** (`SecurityHeadersWebMvcTest` — CSP/HSTS/X-Frame/nosniff), A07 (JWT/OTP/rate-limit), A09 (audit).
- **RGPD (C11) ✅ cœur :** export portabilité **corrigé** (était 500 → 200, bug QF-5) **et complété** (profil + memberships + skill profiles + worklogs) ; **anonymisation validée** (`GdprServiceIntegrationTest` 3/3). Reste : chiffrement disque (déploiement), registre Art.30, purge Keycloak.
- **Bugs trouvés & corrigés (QA/validation) :** **QF-1** `canManage` toujours faux (page Membres — id number vs string) masquait rôles/invitation/redistribution ; **QF-5** export RGPD 500 ; `JwtServiceTest` ne compilait plus (méthode supprimée). Détail : [Problèmes connus](../09-audits/Problemes_Connus.md).
- **Lot 20/07/2026 (branche `chore/v1-closure`) :** 3 problèmes remontés par l'usage, **tous résolus et vérifiés en live**, et dans les 3 cas **l'hypothèse de départ était fausse** — aperçu des pièces jointes (cause : notre **CSP**, pas MinIO), lignes mortes du Signal Center (liens de notification `NULL` en base → migration `V71`, **265/266** résolues), blocages de rate limiting (les préflights CORS `OPTIONS` consommaient le quota ; `Retry-After` désormais émis **et exposé au JS**). Contrat API : 2 endpoints agrégés `GET …/my-cycles` + `GET …/my-pages` — « Ma file » passe de `3+2N` à **3 appels**. Détail : [PC-031/032/033](../09-audits/Problemes_Connus.md).
- **UI en anglais — EN COURS (décision produit 20/07) :** l'**interface applicative** passe en anglais ; **commentaires de code et documentation restent en français**. Fait : Signal Center, « Ma file », notifications (back + seed). Reste **mesuré** : ~1000 chaînes dans ~110 fichiers front, messages back, catalogue de connecteurs, seed, **prompts LLM**. **Bloqueur identifié** : deux systèmes i18n concurrents (`lib/i18n/index.tsx`, défaut `en` / `lib/store/preferences-store.ts`, défaut `fr`) — le sélecteur de langue des réglages ne pilote que le premier, et ~95 % des fichiers codent leurs chaînes en dur.
- **Durcissement & outillage bêta (28/08/2026) :** quotas IA **finalisés** (FREE 100k / BASIC 500k / BUSINESS 2M / ENTERPRISE illimité, 27/08, QA-46) ; **refresh token en cookie HttpOnly** + logout révocateur (BE-AUTH-001, ferme PC-004) ; **garde anti-SSRF** (BE-SEC-006) ; **2FA TOTP** (V79) ; **outillage bêta** — cohorte `beta_cohort`/`beta_context` (V80), **export projet** JSON/CSV (BE-EXPORT-001), runbook funnel `ops/analytics/beta-funnel.sql`. Webhooks Stripe **faits** (BE-BILLING-001) ; price Business distinct en dev.
- **Site (25/09/2026) :** hero repositionné sur les agents de code (24/09), passe de polish (hero scindé + runs live par rôle, titres révélés au scroll, metas SEO), puis runner local présenté en accès anticipé et bloc Enterprise sur un écran (home ≈ 10 écrans). **Runner local fiabilisé en prod** : une délégation que personne ne réclame est close après 15 min, flag durable via `.env.prod`, logo Anthropic retiré du site et de l'app ([PC-050](../09-audits/Problemes_Connus.md), ADR-013). Produit **v0.40.1**. Détail : [Landing](./Landing.md) LP-HERO-001, LP-HOME-001, LP-RUNNER-001 ; [Backend](./Backend.md) BE-AGENT-DELIVERY-RUNNER.
- **Runner local en libre-service (28/09/2026) :** « Connect a runner » livré : chacun crée l'identité de son runner dans Réglages > Agents (`GET/POST /api/delivery/runners`, secret affiché une fois), le site passe de l'accès anticipé au libre-service, et un plugin Claude Code `/taskforce` couvre le mode interactif. Produit **v0.41.0**. Suites côté runner, hors chemin bêta : jeton personnel durable pour le plugin, publication npm du runner et du serveur MCP. Détail : [Backend](./Backend.md) BE-AGENT-DELIVERY-RUNNER-SELFSERVE, [Frontend](./Frontend.md) FE-AGENT-DELIVERY-RUNNER-SELFSERVE, [Landing](./Landing.md) LP-RUNNER-001.
- **Release open source (14/10/2026) :** décision du CEO après la soutenance : TaskForce devient un projet open source AGPL-3.0, lean et auto-hébergeable (Ollama par défaut), sans facturation, avec Claude Code et le vrai Copilot comme agents ; la prod ne change que le jour des résultats du diplôme (version 1.0.0, post LinkedIn). Audit complet du code et plan en 9 lots : [[Plan_Release_Open_Source]] ; décisions ADR-014 à ADR-020 ([journal](../12-decisions/Journal_Decisions_ADR.md)). Lot 0 fait sur la branche `feature/lean-oss` (licence, fichiers communautaires, ménage). La prépa bêta fermée et la recherche d'un pivot commercial sont abandonnées.
- **Lot 1 fait (16/10/2026) :** les 9 correctifs de sécurité du [[Plan_Release_Open_Source]] (2FA exigée à la connexion GitHub/Google, garde anti-SSRF des URL MCP, actuator sur un port de gestion interne, réglage qui coupait l'authentification supprimé, écritures MCP réservées aux gestionnaires, recherche de membres limitée, réglages du dépôt ignorés par le runner, clés PostHog et logos Anthropic retirés). Décision du 16/10 : plus de serveur après les résultats, la 1.0 se télécharge (Docker), puis essai d'un mode desktop (ADR-014, mise à jour du 16/10).
- **Release de sécurité livrée en prod (16/10/2026, produit v0.42.0)** : lots 0 et 1 (PR #335 puis #336), vérifiée sur le backend, l'app, le site et la supervision. Reste au CEO : `PUBLIC_POSTHOG_KEY` sur Vercel.
- **Lot 2 fait (18/10/2026, PR [#341](https://github.com/taskforce-project/taskforce-fullstack/pull/341) vers `dev`, pas en prod)** : facturation, module commercial et limites de plan retirés, quota IA réglé par l'instance, V90 (défaut de `users.plan_type`) ; 1304 tests backend et 864 tests front verts, validé en Docker local.
- **Cap desktop (18/10/2026)** : app desktop locale sur le modèle de Claude Desktop, appelée à devenir la seule version ([[Journal_Decisions_ADR#ADR-021 - Application desktop locale, sur le modèle de Claude Desktop|ADR-021]], [[Specification_App_Desktop]]) ; direction artistique du portfolio ([[Direction_Artistique_2026]]). Décisions du CEO attendues : rôle de la webapp, Smart Assign, signature de code, calendrier du jour J.
- **Lot 3 fait (18/10/2026, branche `feature/lean-oss`, pas en prod)** : coupes et anglais. Claude Code est le seul agent de code (V91). Le Brain OS garde son cœur : arbre de pages, éditeur, recherche, ingestion (V92). L'étiquette Labs et le feedback intégré disparaissent, le code mort et les endpoints sans appelant aussi. Les dépendances vulnérables sont mises à jour. Interface, erreurs, Slack, e-mails et notes initiales passent en anglais ; les prompts passent au lot 4. Détail : [[Plan_Release_Open_Source]], OSS-3.1 à 3.10.
- **Lot DA fait pour l'application (18/10/2026, branche `feature/lean-oss`, pas en prod)** : direction artistique du portfolio ([[Direction_Artistique_2026]] §7, [[Design_System]] v2.0). Geist, gris chauds, bleu `#2f6bf6`, angles droits, thème sombre bleu nuit ; plus aucune couleur Tailwind par défaut dans le front ; couleurs d'accent stockées converties par V93 ; écrans de connexion repris. Site, doc Fern, README et captures : avec le lot 8.
- **Lot 4 fait (18/10/2026, branche `feature/lean-oss`, PR [#344](https://github.com/taskforce-project/taskforce-fullstack/pull/344), pas en prod)** : IA locale d'abord ([[IA]] IA-LOT4-001, ADR-019). Tout fournisseur compatible OpenAI, Ollama de la machine par défaut (`qwen3:8b`, `bge-m3`) ; sans IA, chaque fonction échoue tout de suite et passe à son repli, Cortex l'annonce ; aucun appel au modèle sous transaction ; recherche du Brain OS en plein texte sans embeddings, vecteurs liés à leur modèle (V94) et recalculés en tâche de fond ; `ai-service` fermé par un secret partagé.
- **Lot 5 fait (18/10/2026, branche `feature/lean-oss`, PR [#345](https://github.com/taskforce-project/taskforce-fullstack/pull/345), pas en prod)** : agents de code ([[Journal_Decisions_ADR|ADR-018]]). Jeton personnel et serveur MCP servi par le backend (Claude Code s'y branche en HTTP) ; runner suivi en direct, validations Allow ou Deny sur l'issue par la personne qui a délégué ; notifications ; vrai Copilot (à tester par le CEO) ; seuls les agents prêts sont proposés ; `taskforce-mcp` retiré.
- **Lot 6 fait (19/10/2026, branche `feature/lean-oss`, PR [#347](https://github.com/taskforce-project/taskforce-fullstack/pull/347), pas en prod)** : intégrations (ADR-020). N'importe quel serveur MCP se connecte (OAuth, jeton ou en-tête), 25 préréglages officiels, 104 tuiles retirées ; webhooks réellement envoyés, signés et relancés ; GitHub fiabilisé (entrées vérifiées, erreurs claires, statut des PR relu, dépôt d'un projet modifiable dans ses réglages) ; Slack complet (portées, canaux, déconnexion qui révoque). Failles et bugs fermés : PC-051, PC-054 à PC-057. Reste au CEO : déclarer les portées de l'application Slack.
- **Lot 7 fait au minimum (19/10/2026, branche `feature/lean-oss`, PR [#348](https://github.com/taskforce-project/taskforce-fullstack/pull/348), pas en prod)** : TaskForce s'installe sur une machine avec `docker compose` (secrets générés par un script, Keycloak 26, Ollama de la machine ou en conteneur), inscription possible sans SMTP, pages légales neutres sur une instance auto-hébergée, `SELF_HOSTING.md` et `CONTRIBUTING.md`. Vérifié par une installation à neuf, de la génération des secrets à la première issue.
- **Lot 8 fait (19/10/2026, branche `feature/lean-oss`, PR [#350](https://github.com/taskforce-project/taskforce-fullstack/pull/350), pas en prod)** : README anglais avec captures, doc Fern réécrite en anglais (11 pages au lieu de 33, chaque affirmation vérifiée dans le code), contact de la spec OpenAPI corrigé, un seul `AGENTS.md` pour les assistants, notes périmées de `.ai/` et `docs/` retirées, session gardée en http simple sur un réseau (auto-hébergement), version produit 1.0.0, brouillon du post LinkedIn ([[Brouillon_Post_LinkedIn]]). Migrations V90 à V99 répétées sur une copie de la sauvegarde de prod : aucune perte, aucune migration corrective. Dépendances de production npm sans vulnérabilité connue ; restent des alertes sur l'outillage ESLint (développement seulement). Le site de l'app desktop (PR #349) est sur `dev`, pas en prod.
- **Release 1.0.0 EN PROD (19/10/2026, PR [#351](https://github.com/taskforce-project/taskforce-fullstack/pull/351), tag `taskforce-v1.0.0`)** : la webapp open source (lots 2 à 8) ; le site reste celui d'avant, le site desktop attend l'app. Déploiement vérifié : migrations V90 à V99 appliquées en 0,29 s, backend, ai-service et frontend sains, `readyz` 200, app en 1.0.0. Doc Fern en anglais publiée le même jour, anciennes adresses redirigées. **Site de l'app desktop en prod le même jour** (PR [#357](https://github.com/taskforce-project/taskforce-fullstack/pull/357)), avant l'app, sur décision du CEO : la page de téléchargement dit qu'aucune release n'est publiée.
- **App desktop, Windows d'abord (19/10/2026, branche `feature/desktop`, pas encore sur `dev`)** : l'essai OSS-D.1 est concluant et les lots D.2, D.4, D.7 sont faits, D.3, D.5 et D.8 en partie ([[Specification_App_Desktop]] §8 et §9). Vérifié de bout en bout sous Windows, contre le Keycloak de dev : connexion par le navigateur, pile locale prête en 20 à 25 s, onboarding, tableau de bord, Cortex qui répond avec Ollama (`qwen3:8b`) et la recherche sémantique (`bge-m3`), issue déléguée à Claude Code et rendue en commentaire. Installateur Windows de 276 Mo produit en local ; la CI construit les installeurs Windows et Linux à chaque poussée de la branche.
- **Connexion sans écran Keycloak et passkeys (19/10/2026 au soir, branche `feature/desktop`)** : décision du CEO « je veux pas d'interface keycloak ». L'app desktop se connecte par la page `/auth/desktop` de la webapp (code à usage unique, PKCE, session `tfa_`, V100) ; 2FA de l'app rétablie ; l'API n'accepte plus que les jetons de son client (faille de contournement de la 2FA fermée) ; passkeys (V101, session par échange de jetons Keycloak, `keycloak/scripts/passkey-sessions.sh`). Vérifié de bout en bout sur une pile isolée : 20/20 côté web (inscription, mot de passe, passkey par bouton et par le champ e-mail, 2FA, accord de l'app), 7/7 avec la vraie app desktop ([[Auth_Autorisation]] §2.2, §2.6, §2.7).
- **▶ Prochaine action :** l'hébergement de la webapp, pour y déployer la 1.18.0. Puis l'étape 1 de la direction du 01/12, le web et les sources (2 à 3 semaines) : le web permis sous les deux protections, l'empreinte de ce que l'agent a lu, les sources fournies et les sources trouvées ; le pilote du client test peut commencer ensuite.
- **Backlog « plus » :** hors chemin V1, cf. [`.ai/backlog-post-v1.md`](https://github.com/taskforce-project/taskforce-fullstack/blob/25598f83/.ai/backlog-post-v1.md), retiré du dépôt au lot 8 (Brain OS Phases 4/5, niveau Plane, RBAC granulaire, intégrations…).

</div>

## Table des matières

1. [Comment ça marche (réf. croisée FE↔BE)](#1-comment-ça-marche-réf-croisée-febe)
2. [Matrice de couverture fonctionnelle](#2-matrice-de-couverture-fonctionnelle)
3. [Fiches par répertoire](#3-fiches-par-répertoire)
4. [Tableaux de bord (Dataview)](#4-tableaux-de-bord-dataview)

---

## 1. Comment ça marche (réf. croisée FE↔BE)

<p class="lead">
Chaque élément de travail est une case à cocher portant des <strong>champs inline Dataview</strong>. C'est
ce qui rend le suivi requêtable et permet la génération automatique de tâches.
</p>

**Convention d'un item :**

```md
- [ ] Vue calendrier des issues [id:: FE-VIEW-003] [statut:: todo] [parite:: gap] [besoin-backend:: BE-ISSUE-014] [ref:: frontend/app/(protected)/[workspace]/issues]
```

Champs :

| Champ | Valeurs | Rôle |
| ----- | ------- | ---- |
| `id` | `FE-<DOMAINE>-NNN` / `BE-<DOMAINE>-NNN` | identifiant stable, citable depuis le code/commits |
| `statut` | `done` / `wip` / `todo` / `broken` | avancement |
| `parite` | `ok` / `partial` / `gap` / `extra` | vs outils de référence (`extra` = au-delà du standard) |
| `besoin-backend` | `BE-xxx` | **(côté FE)** déclare une dépendance backend → tâche à créer/synchroniser |
| `demande-par` | `frontend` / `landing` / `ia` | **(côté BE)** origine de la demande |
| `prio` | `P0`–`P3` | priorité |
| `ref` | chemin de code | localisation |

**Boucle de génération de tâches :** un item Frontend avec `[besoin-backend:: BE-xxx]` doit avoir un item
correspondant `[id:: BE-xxx]` dans [Backend.md](./Backend.md). La [requête Dataview §4](#4-tableaux-de-bord-dataview)
liste les `besoin-backend` **sans** tâche backend en face → ce sont les tâches backend à créer.
(Un agent/Copilot peut scanner ces champs et ouvrir les tickets correspondants.)

## 2. Matrice de couverture fonctionnelle

> **Plane.so n'est pas un modèle à copier** — c'est une référence parmi d'autres (Linear, GitHub Projects,
> Jira…). On vise le **niveau fonctionnel de la catégorie**, pas un clone. La liste ci-dessous emprunte les
> features de Plane comme **checklist concrète** (elles sont bien documentées et communes au marché).

Légende : ✅ fait · 🔄 en cours · ⬜ à faire · ❌ cassé (P0) · ➕ extra (au-delà du standard).
Sources Plane : [core concepts](https://docs.plane.so/introduction/core-concepts), [work items](https://plane.so/work-items), [modules](https://docs.plane.so/core-concepts/modules).

| Domaine (réf. marché) | TaskForce | État | Action / gap |
| ------------- | --------- | :--: | ------------ |
| Workspaces | ✓ | ✅ | — |
| Projects | ✓ | ✅ | — |
| Work items (CRUD, statuts, types, priorités, labels) | ✓ | ✅ | — |
| Commentaires / activité / relations | ✓ | ✅ | — |
| **Sous-issues** (hiérarchie parent/enfant) | ✓ | 🔄 | relations existent ; hiérarchie parent/enfant à confirmer/ajouter |
| **Estimates** (points/charge) | ✓ | ⬜ | champ estimate + agrégat cycle |
| Cycles (sprints) | ✓ | ❌ | route `/api` cassée → P0 (PC-001), puis burndown |
| **Modules** (regroupement de features) | ✓ | ⬜ | **GAP majeur** — domaine entier à créer (BE+FE) |
| **Views** (vues sauvegardées + filtres) | ✓ | ⬜ | **GAP** — persistance de filtres/tri/affichage |
| Layouts : Liste | ✓ | ✅ | — |
| Layouts : Kanban (board) | ✓ | ✅ | — |
| Layouts : Backlog | — | ➕ | extra TaskForce |
| Layouts : **Calendrier** | ✓ | ⬜ | GAP |
| Layouts : **Tableur (spreadsheet)** | ✓ | ⬜ | GAP |
| Layouts : **Gantt / Timeline** | ✓ | 🔄 | roadmap existe (partielle) → étendre en gantt |
| Pages (wiki) | ✓ | ❌ | route `/api` cassée → P0 |
| **Intake / triage** | ✓ | ⬜ | **GAP** — capture & triage de demandes externes |
| Dashboards / Analytics | ✓ | ✅ | KPIs, burndown, throughput, capacité, AI insights ➕ |
| Notifications / Inbox | ✓ | ✅ | — |
| Membres / rôles | ✓ | ✅ | — |
| REST API | ✓ | ✅ | compléter doc OpenAPI |
| Webhooks | ✓ | 🔄 | back OK ; routes front manquantes (PC-002) |
| Intégrations GitHub / Slack | ✓ | 🔄 | back OK ; routes front manquantes (PC-002) ; GitLab ⬜ |
| **Import / Export** | ✓ | ⬜ | GAP (CSV/JSON, import Jira/Plane) |
| **Templates** (issue/projet) | ✓ | ⬜ | GAP |
| Command palette | ✓ | 🔄 | existe ; « create issue » placeholder (PC-013) |
| Temps réel | ✓ | 🔄 | STOMP OK ; chat cassé (PC-001) |
| **Time tracking** (worklogs) | ✓ | ⬜ | GAP |
| Guests / accès externes | ✓ | ⬜ | rôle GUEST partiel |
| IA (Smart Assign, Assistant, Insights) | (basique) | ➕ | au-delà de Plane |
| Chat / Discussions / Teams | — | ➕❌ | extra TaskForce, mais cassés (P0) |
| Billing (Stripe) | (cloud) | ➖ | retiré le 18/10/2026 (ADR-016) |

**Synthèse :** bases ✅, mais pour « gérer un projet complet » (niveau Plane / Linear / GitHub) il manque surtout
**Modules, Views (+ layouts calendrier/tableur/gantt), Intake, Estimates, Templates, Import/Export**, et
il faut **réparer** Cycles/Pages/Chat/Intégrations (P0).

## 3. Fiches par répertoire

| Fiche | Répertoire | Contenu |
| ----- | ---------- | ------- |
| [Frontend](./Frontend.md) | `frontend/` | UI, stores, services, vues, layouts |
| [Backend](./Backend.md) | `backend/tf-api/` | API, domaines, persistance, IA |
| [Landing](./Landing.md) | `landing-page/` | SEO, contenu, perf *(à créer)* |
| [IA](./IA.md) | `ai-service/` + Groq | Smart Assign, Assistant, Insights *(à créer)* |
| [Infra](./Infra.md) | racine, `docker-*`, `nginx/` | déploiement, CI/CD, observabilité *(à créer)* |

## 4. Tableaux de bord (Dataview)

> Nécessite le plugin **Dataview** (cf. [Conventions](../04-engineering/Conventions_Documentation.md) §7).
> Sur GitHub ces blocs s'affichent en code — c'est normal.

**Toutes les tâches frontend bloquées par le backend :**

````md
```dataview
TASK
FROM "produit"
WHERE !completed AND besoin-backend
GROUP BY besoin-backend
```
````

**Backlog backend demandé par le front (à transformer en tickets) :**

````md
```dataview
TASK
FROM "produit/Backend"
WHERE !completed AND demande-par = "frontend"
SORT prio
```
````

**Gaps fonctionnels restants :**

````md
```dataview
TASK
FROM "produit"
WHERE !completed AND parite = "gap"
SORT prio
```
````

---

> **Note Brain OS** — Registre vivant, revue hebdomadaire. Quand un domaine atteint la parité, basculer
> ses items en `[statut:: done]` et mettre à jour la matrice §2.

**Dernière mise à jour :** 28/08/2026  
**Version :** 1.0  
**Projet :** Taskforce — Metz Numeric School 2025-2026
