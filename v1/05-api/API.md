---
type: documentation-technique
statut: draft
version: 1.0
date: "08/06/2026"
auteur: Pierre MICHEL
tags: [technique, api, contrats, backend, frontend]
---
<!--
Logo établissement : assets/images/logo_metz_numeric_school.svg
Logo projet        : assets/images/logo_taskforce.png
-->

# Contrats API — Frontend ↔ Backend

**Version :** 1.0  
**Date :** 08/06/2026  
**Auteur(s) :** Pierre MICHEL

[![Type: Documentation Technique](https://img.shields.io/badge/Type-Documentation%20Technique-blue?style=for-the-badge)]() [![Statut: Draft](https://img.shields.io/badge/Statut-Draft-yellow?style=for-the-badge)]() [![Source vérifiée: code](https://img.shields.io/badge/Source-code%20v%C3%A9rifi%C3%A9-brightgreen?style=for-the-badge)]()

## Liens rapides

- [🧠 Brain OS — Hub](../../Brain_OS.md)
- [Architecture globale](../03-architecture/Architecture.md)
- [Cartographie des modules](../03-architecture/Modules.md)
- [Problèmes connus](../09-audits/Problemes_Connus.md)

**Tags :** `#technique` `#api` `#contrats`

## Table des matières

1. [Convention de lecture](#1-convention-de-lecture)
2. [Chemins de base des contrôleurs](#2-chemins-de-base-des-contrôleurs)
3. [Cartographie par domaine](#3-cartographie-par-domaine)
4. [Incohérences détectées](#4-incohérences-détectées)
5. [Procédure pour câbler un nouvel endpoint](#5-procédure-pour-câbler-un-nouvel-endpoint)

---

## 1. Convention de lecture

<p class="lead">
Ce document met en correspondance chaque service API du frontend avec son contrôleur backend, et
signale chaque divergence. URL de base backend : <code>http://&lt;hôte&gt;:8080</code>. Comme
<strong>aucun <code>context-path</code> n'est configuré</strong>, l'URL réellement servie par un endpoint
est exactement la valeur de son <code>@RequestMapping</code>. Le frontend, lui, préfixe toujours
<code>/api</code>.
</p>

- **✅ Aligné** — chemin front == chemin back ; fonctionne.
- **❌ Cassé (404)** — l'endpoint existe côté back mais à un chemin différent de l'appel front.
- **❌ Cassé (undefined)** — le front importe une constante de route inexistante → erreur JS au runtime.

## 2. Chemins de base des contrôleurs

Vérité terrain (valeurs `@RequestMapping`, dans `backend/tf-api/src/main/java/.../core/api/` et `modules/*/api/`).

| Contrôleur | `@RequestMapping` | `/api` ? |
| ---------- | ----------------- | :------: |
| AuthController | `/api/auth` (inscription : `otpSent=false` quand l'instance ne vérifie pas les adresses, `SIGNUP_EMAIL_VERIFICATION=false`, compte prêt ; mot de passe oublié sans SMTP : 400, 19/10/2026) | ✅ |
| UserController | `/api/users` (désactiver la double vérification, `DELETE /me/2fa`, demande le code en cours `{code}` depuis le 29/10/2026, R42 ; la remise en place, `POST /me/2fa/setup`, est refusée tant qu'elle est active, depuis la 1.6.3) | ✅ |
| WorkspaceController | `/api/workspaces` | ✅ |
| ProjectController | `/api/workspaces/{slug}/projects` (→ `GET`, `PUT` et `DELETE /{id}/objective` l'objectif du projet, voir plus bas (15/11/2026, séance n°25, R166)) | ✅ |
| ProcessController | `/api/workspaces/{slug}` (→ `GET /processes/defaults` les workflows par défaut, chacun avec son modèle et son empreinte, `GET /processes/defaults/{key}/bpmn` l'un d'eux en BPMN 2.0 ; `GET /projects/{projectId}/processes` les processus du projet dans leur version en vigueur et `canPublish`, `POST /projects/{projectId}/processes` (`{model}`) publier une version, 201, ou 422 avec les refus du vérificateur, `POST /projects/{projectId}/processes/check` (`{model}`) vérifier sans écrire, `POST /projects/{projectId}/processes/import` (`{xml}`, 1 000 000 caractères au plus) lire un fichier BPMN 2.0 et le vérifier sans rien publier, `GET /projects/{projectId}/processes/{key}` la version en vigueur et toutes les versions, `GET /projects/{projectId}/processes/{key}/versions/{n}` une version et son modèle, `GET /projects/{projectId}/processes/{key}/versions/{n}/bpmn` son export, en téléchargement ; 14/11/2026, ADR-027, voir plus bas) | ✅ |
| IssueController | `/api/workspaces/{slug}/projects/{projectId}/issues` (→ `GET /relations` les liens entre les issues du projet, en une lecture, 13/11/2026, R166 ; les liens d'une issue, `GET /{issueId}/relations`, disent `fromTarget`, 15/11/2026) | ✅ |
| IssueSearchController | `/api/workspaces/{slug}/issues/search` (→ la recherche d'issues de la fenêtre, par clé ou par titre : Ctrl+K, le « @ » et le « + » du compositeur ; 08/11/2026, R123, R124 ; `GET /search/comments?q=&limit=` : les issues trouvées par leurs commentaires, sur les projets que la personne voit, une ligne par issue, `{issueId, projectId, key, title, excerpt}`, 5 par défaut, 20 au plus ; 09/11/2026, R141) | ✅ |
| AnalyticsController | `/api/workspaces/{slug}/analytics` | ✅ |
| AnalysisController | `/api/workspaces/{slug}` (→ `/analysis`, `/projects/{id}/brief`, `/priorities/{id}`) | ✅ |
| AssistantController | `/api/workspaces/{slug}/assistant` (→ `POST` une question à Cortex, avec l'écran de la personne depuis R114, `POST /actions/execute` l'accord d'une action qu'il a proposée, `POST /actions/undo` défaire ce qu'il a créé, `POST /stop` arrêter un tour (R134), `POST /actions/answer` la réponse à une question de TaskForce, R115) | ✅ |
| EvalController | `/api/workspaces/{slug}/evals` (→ la banque d'évaluations de Cortex : ses cas, ses rejeux, son interrupteur, son histoire) | ✅ |
| CortexSourcesController | `/api/workspaces/{slug}/assistant/sources` (→ ce que Cortex peut lire dans l'espace, compté et daté, R125) | ✅ |
| ModelCapabilityController | `/api/workspaces/{slug}/ai/models` (→ ce que sait faire chaque modèle servi : la table, une mesure cas par cas, le modèle de Cortex choisi dans la webapp ; 04/11/2026, R113) | ✅ |
| ModelBenchmarkController | `/api/workspaces/{slug}/ai/benchmark` (→ le banc des modèles : la matrice par tâche, un passage cas par cas, son chargement, son arrêt, l'histoire des passages, le détail d'un modèle où une note se retourne, l'essai sur une issue ; 08/11/2026, R131 ; 09/11/2026, R142) | ✅ |
| PersonalAccessTokenController | `/api/users/me/tokens` (→ `GET` liste sans valeur, `POST` création, la valeur n'est rendue qu'ici, `DELETE /{id}` révocation) : jetons personnels, refusés partout sauf sur le serveur MCP (lot 5) | ✅ |
| McpServerController | `/api/workspaces/{slug}/mcp` (→ `POST` JSON-RPC 2.0, `GET` et `DELETE` 405) : serveur MCP de l'instance, 17 outils (les gestes de TF-J1-5 le 02/11/2026 : `update_issue` étendu, `delegate_issue`, `get_mission`, `delete_issue` ; `create_project` avec R115, le 04/11/2026) ; réponse JSON-RPC, pas l'enveloppe `ApiResponse` (lot 5) ; `check_checklist_item` (`projectId`, `issueId`, `itemId`, `done`) coche ou décoche une ligne de la checklist, rejugé comme le `PATCH` de la ligne, et `get_issue` rend la checklist avec les ids (01/11/2026) ; chaque réponse dit ce qu'elle rend du dehors (`outside`, au premier niveau du texte JSON : la clé de chaque issue ou note, d'où vient son texte, `text` rendu en entier ou `titles` vu par son titre seul ; absent quand rien ne vient du dehors, et un résultat qui n'est pas un objet passe alors sous `result`), `list_issues` et `list_my_issues` ne rendent que les titres, `brain_search` montre une note qu'un agent a écrite ou qui vient d'un autre outil par son titre, son type et sa date, et la rend entière avec `open` (son id), sauf la spec de l'issue d'une mission, rendue entière ; une mission garde chacune de ses lectures (`delivery_run_reads`) (V142, 27/12/2026) | ✅ |
| RulesController | `/api/workspaces/{slug}/rules` (→ `GET` les règles que la personne peut lire, par couche, avec le socle, la table de TaskForce, les versions et leurs empreintes ; `POST /drafts` traduit une règle en mots avec le modèle de l'espace et la vérifie, ou revérifie une traduction donnée, sans rien écrire ; `POST` l'ajoute, 201, ou 422 avec la vérification quand elle n'entre pas ; `DELETE /{group}?scope=&ref=` la retire, une nouvelle version sans elle ; `POST /check` « What would happen? » : l'action en mots, ses faits et la décision) : tout membre lit, propriétaires et administrateurs écrivent, le responsable d'un projet écrit la couche du projet (12/11/2026, R157, TF-J2-4) | ✅ |
| WorkspaceSourcesController | `/api/workspaces/{slug}/sources` (→ `GET` les sources de l'espace, la plus ancienne d'abord, avec qui a donné chacune et quand, `canEdit` et `max` ; `POST` corps `{url, note}` en ajoute une, 201, la liste rendue ; `DELETE /{sourceId}` la retire, la liste rendue) : les adresses du web que les agents lisent sans demander (ADR-032, étape 1, 06/12/2026, V139). Tout membre lit, propriétaires et administrateurs écrivent ; un changement est jugé comme un changement de règles (`harness.change` d'une personne), puis gardé au journal d'audit (`SOURCES_CHANGED`). Une adresse `http(s)` du web public seulement : locale, privée, avec un nom et un mot de passe, ou un hôte en nombres autre qu'une IPv4 écrite en entier, refusée (400) ; 2 048 caractères au plus, sans `.` ni `..` dans son chemin (400), gardée sous sa forme usuelle (le schéma et l'hôte en minuscules, sans port par défaut ni fragment), une fois par espace, avec ou sans son `/` final (400), cent sources au plus. Une source couvre les pages sous elle, de même origine, seulement quand son adresse, telle que donnée et avant sa requête, finit par `/`. Un refus dit sa vraie raison, en mots qu'on peut suivre (PR [#595](https://github.com/taskforce-project/taskforce-fullstack/pull/595)) : un nom de site que deux lectures des noms de domaine ne lisent pas pareil (la lettre nommée, ou un caractère invisible et après quoi ; le champ `error` de la réponse vaut alors `SITE_NAME_READ_OTHERWISE`, `BUSINESS_ERROR` pour les autres refus), un nom que le serveur ne sait pas lire tel qu'il est écrit, un caractère qu'une adresse du web ne tient pas tel quel (nommé), un port au-dessus de 65535, une étiquette `xn--` qui ne se décode pas en un nom que le web lit | 🔄 PR étape 1 |
| AiStatusController | `/api/ai/status` (→ `GET`) : état de l'IA de l'instance (configurée, chat et embeddings joignables, modèles et, sur Ollama, la plus grande fenêtre de contexte de chacun, `contextWindow` et `fastContextWindow`, depuis le 05/11/2026), relu par le backend toutes les 30 s (lot 4, ADR-019) | ✅ |
| McpActionController · McpOAuthCallbackController | `/api/workspaces/{slug}/mcp` (`/actions/execute`, `/servers`, `/servers/{key}/connect`, `/servers/{key}/oauth/start`, `/servers/{key}/tools`, `/servers/{key}/tools/approve`, `/apps`, `/apps/{key}`, `/import`) · public `/api/mcp/oauth/callback`, `/api/mcp/oauth/client.json`, `/api/mcp/oauth/desktop-client.json` · authentifié `/api/mcp/oauth/complete` (TF-J2-12, 12/11/2026) | ✅ |
| StorageController | `/api/workspaces/{slug}` (→ `GET|PUT|DELETE /storage` la cible de l'espace ; `GET|PUT|DELETE /projects/{projectId}/storage` celle d'un projet ; `GET /storage/documents/{documentId}/link` le lien d'un document rangé ; `GET /storage/google/picker` ce qu'il faut au sélecteur de Google, jamais en cache ; `GET /storage/microsoft/folders?driveId=&itemId=` les dossiers de OneDrive et de SharePoint) : tout membre lit, propriétaires et administrateurs choisissent pour l'espace, eux et le responsable d'un projet pour le projet (12/11/2026, R156, TF-J2-14) | ✅ |
| ProfileController | `/api/workspaces/{slug}/profile` | ✅ |
| NotificationController | `/api/workspaces/{slug}/notifications` | ✅ |
| MyWorkController | `/api/workspaces/{slug}` (`/my-issues`, `/my-cycles` ; `/my-pages` retiré le 28/10/2026 avec les Pages) | ✅ |
| RoadmapController | `/api/workspaces/{slug}/roadmap` | ✅ |
| WebhookController | `/api/workspaces/{slug}/webhooks` (+ `/{id}/secret`, `/{id}/test`, `/{id}/deliveries`), propriétaires et admins seulement | ✅ |
| IntegrationController | `/api/workspaces/{slug}/integrations/...` + `/api/integrations/*/callback` (`code`, `state`, `error` facultatifs : toujours une redirection vers l'app, `github=` ou `slack=connected` ou `error`, 19/10/2026) ; `GET github/connect?returnTo=` (chemin applicatif où revenir après le consentement, validé, 21/09/2026) | ✅ |
| ~~Billing, Stripe, StripeWebhook, Sales~~ | `/api/billing`, `/api/stripe`, `/api/webhooks/stripe`, `/api/sales`, `/api/auth/select-plan`, `/api/workspaces/{slug}/usage` : retirés le 18/10/2026 (ADR-016) ; le paiement d'une équipe revient le 23/12/2026, autrement (`DesktopBillingController`, `StripeWebhookController`) | ➖ |
| ~~Feedback et endpoints sans appelant~~ | `POST /api/feedback` ; `POST /api/users/me/password/reset`, `POST /api/users/me/data-request`, `GET /api/workspaces/current` ; sous `/api/workspaces/{slug}` : `POST /ai/conversations`, variante `text/event-stream` de `POST /assistant`, `GET /analysis/{jobId}`, `GET /notifications/unread-count`, `GET /projects/{id}/activity` (remplacé par `GET /projects/activity`) : retirés le 18/10/2026 (lot 3) | ➖ |
| FileController / AttachmentController (ged) | `/api/files` · `/api/workspaces/{slug}/projects/{projectId}/issues/{issueId}/attachments` · `/api/workspaces/{slug}/projects/{projectId}/attachments/counts` (le nombre de documents de chaque issue du projet, 15/11/2026) | ✅ |
| CycleController | `/api/workspaces/{slug}/projects/{projectId}/cycles` | ✅ |
| TeamController | `/api/workspaces/{slug}/teams` | ✅ |
| PageController | Retiré le 28/10/2026 (ménage de la v2) : écrans, API et entité supprimés ; la table `pages` reste et voyage dans les fichiers de projet | retiré |
| KnowledgeController (Brain OS) | `/api/workspaces/{slug}/brain` (→ `GET` vue d'ensemble, `POST /search`, `POST /nodes`, `PATCH /nodes/{id}`, `PATCH /nodes/{id}/move`, `DELETE /nodes/{id}` ; `POST /files` dans `BrainAttachmentController`) ; `POST /reseed`, `GET /nodes`, `GET /nodes/{id}`, `POST /edges` et `DELETE /edges/{id}` retirés le 18/10/2026 (lot 3, ADR-017) : les liens viennent des `#tags` et des `[[wikilinks]]`. `POST /search` est sémantique au sein du modèle d'embeddings courant, en plein texte sans embeddings (lot 4, V94) ; `textOnly: true` (R141, Ctrl+K) force le plein texte, sans le modèle, et rend `excerpt`, le passage qui répond, à la place de `node.content`. `GET /nodes/{id}` revient le 09/11/2026 (R141) : une note à lire dans le volet, 404 pour une note cachée ou archivée | ✅ |
| ProjectExportController | `/api/workspaces/{slug}/projects/{projectId}/export` | ✅ |
| ProjectBundleController (transfer) | `/api/workspaces/{slug}/projects` (→ `GET /{projectId}/bundle` fichier de projet en zip, `POST /import` corps `application/zip`, 201 + projet créé ; `?from=mine` quand la personne dit que le fichier vient de son propre TaskForce, `someone-else` par défaut : tout ce qu'il apporte vient alors du dehors, ADR-032) : un projet entier passe d'une instance à l'autre, webapp ou app desktop (20/10/2026) | ✅ |
| WorkspaceBundleController (transfer) | `/api/workspaces` (→ `GET /{slug}/bundle` fichier d'espace en zip : l'espace, son Brain OS et les projets visibles ; `POST /import` corps `application/zip`, 201 + nouvel espace dont la personne est propriétaire ; `?from=` comme pour un projet) : tout le travail passe d'une instance à l'autre, webapp ou app desktop (20/10/2026) | ✅ |
| DeliveryController | `/api/workspaces/{slug}/delivery` (→ `GET /projects/{projectId}/runs?page=&size=` les missions d'un projet et leurs demandes ouvertes, page par page, et `GET /projects/{projectId}/runs/{runId}` une ligne, voir plus bas (13/11/2026, R166) ; `GET /runs/{id}/changes` et `GET /runs/{id}/changes/file?path=` les fichiers d'une mission et leur diff, `POST /runs/{id}/changes/revert` (`{path}`), `POST /runs/{id}/follow-up` (`{comments}`) et `POST /runs/{id}/correction` (`{text}`), voir plus bas (09/11/2026, R139, R140) ; `GET /providers`, `POST /issues/{id}/delegate`, `GET /issues/{id}/run`, `GET /runs`, `GET /runs/{id}/activity?after=` chronologie et demandes, `POST /runs/{id}/approvals/{approvalId}` décision ; `GET /runs/{id}/evidence?format=json\|md\|dsse` dossier de preuve, fichier sans enveloppe, 404 pour un run sans dossier (28/10/2026, v2) : en JSON le fichier `taskforce-evidence/1` (l'en-tête tiré de la chaîne, les événements, le paquet de règles, les textes gardés à côté, le dernier sceau), en DSSE le dernier sceau seul ; il se lit encore après la suppression de son issue ; une chaîne d'avant la 1.18 ne s'exporte en JSON ou en DSSE que pour un propriétaire ou un administrateur de l'espace (TF-J2-7, 25/11/2026) ; `DELETE /runs/{id}/evidence/texts/{hash}` efface un texte gardé à côté de la chaîne, son empreinte reste et l'effacement entre au dossier (la personne qui a délégué, un propriétaire ou un administrateur ; l'auteur d'une note, pour son texte) ; `POST /runs/{id}/evidence/notes` (`{kind: remark \| pin, event \| agent, text}`, 2 000 caractères au plus, 50 par personne et 200 par dossier) note ou épingle un événement ou un sous-agent du dossier (qui peut le lire), et `DELETE /runs/{id}/evidence/notes/{seq}` la retire (son auteur, ou un propriétaire ou administrateur) : les deux rendent `{seq}`, le rang de l'événement ajouté à la fin de la chaîne, qui se scelle de nouveau (31/12/2026) ; `GET /evidence/key` la clé qui scelle les dossiers, et celles qui en ont scellé dans l'espace, avec leur premier et leur dernier usage (un membre) ; `POST /runs/{id}/apply`, `/discard` et `/retry` (`{note}`) les gestes de la carte de résultat, réservés à la personne qui a délégué (30/10/2026, R78) ; `POST /runs/{id}/done` termine l'issue d'une mission qui n'a rien changé (ni pull request ni commit), refusé sinon (02/11/2026, rejeu de la 1.8.0) ; `POST /runs/{id}/stop` arrête une mission en file ou au travail, réservé à la personne qui a délégué : elle se clôt `FAILED` avec `outcome = STOPPED`, l'issue reste où elle est, et le runner arrête l'agent à son prochain signe de vie, refusé en 403 (09/11/2026, R138) ; `apply` prend `{reason}` quand les tests du runner ont échoué : sans raison, 400 et rien ne se fusionne ; la raison se garde sur la mission (`outcome_reason`, V111) et sur l'issue (01/11/2026, R87) ; une décision prend `scope` (`MISSION` pour le reste de la mission, R46) et `reason`, facultatif, gardé au dossier de preuve (15/11/2026) ; et `choice` (`PUSH_AND_OPEN` ou `PUSH_ONLY`) pour une poussée qui couvre la pull request, gardé au dossier avec la décision, ignoré pour une autre demande ; l'accord d'une livraison vaut une fois ; chaque demande de `GET /runs/{id}/activity` dit `coversPullRequest`, `choice`, `delivery` (`{title, body, head, base, repo, commits, visibility, files, branch}`, la pull request telle qu'elle partira, que la carte montre en entier) et `coveredBy`, l'accord qui l'a couverte (V143, B2) ; `notCovered` (`{reason, allowedAt, allowedVisibility}`) dit pourquoi une pull request accordée avec sa poussée se redemande, et `unshownCommits` combien de commits partent quand ils ne tiennent pas sur la carte (V145) ; `GET /providers?projectId=` dit pour chaque agent `ready` et `reason`) ; un run renvoie aussi `issueKey`, `issueTitle`, `projectId`, `projectName` (21/09/2026), et `startedByName`, le nom de la personne qui a délégué (01/11/2026) ; fournisseurs : `claude-code` (runner local), `github-copilot` (lot 5) et `taskforce-agent`, l'agent à l'essai de R51 pour un projet sans dépôt (04/11/2026) ; clés `GET/POST/DELETE /{anthropic\|cursor}` retirées le 18/10/2026 (lot 3) | ✅ |
| EvidenceLinkController | `/api/evidence` (→ `GET /links/{id}` l'espace et la mission du dossier que désigne le lien du témoin, `/verify/{id}` dans l'app, pour ouvrir sa page de vérification ; un lien qui ne mène à rien, ou à un dossier que la personne ne peut pas lire, répond 404 sans dire lequel ; TF-J2-7, 25/11/2026) | ✅ |
| DeliveryRunnerController | `/api/delivery/runner` (→ `POST /runs/{id}/changes` le relevé des fichiers, `POST /commands` les ordres de ce runner, `POST /commands/{id}/result` ce qu'il en a fait (09/11/2026, R139, R140) ; `POST /claim`, `POST /runs/{id}/heartbeat`, `POST /runs/{id}/result`, `POST /runs/{id}/events` (sortes `decision`, `exit`, `limit` et `test` en plus depuis le 28/10/2026 : décisions des règles, sorties, plafond, tests du projet lancés par le runner), `POST /runs/{id}/approvals` (`askedBy`: `agent` ou `runner`, qui pose la demande, décision J4 ; depuis V143, `covers: ["pr.open"]` et `delivery` (`{title, body, head, base, repo, commits}`, le corps à 60 000 caractères au plus, la tête un SHA ; depuis B2b, `commits` : `[{sha, message}]`, du plus ancien, 100 au plus, sans lesquels l'accord ne couvre pas la pull request) pour une poussée qu'une pull request suivra, et `coveredBy`, l'accord de la poussée que cite la demande de la pull request : le serveur y répond `ALLOWED` sans carte quand l'accord la couvre, dans les 15 minutes de la décision, sinon il l'ouvre comme une autre et garde pourquoi ; `delivery.files` dit le nombre de fichiers de la pull request, que l'empreinte couvre quand l'accord et l'ouverture le portent ; `unshownCommits` dit combien de commits partent quand ils ne tiennent pas sur une carte, et la poussée se demande seule (V145) ; la pull request qui se demande seule après elle le garde aussi, et sa carte le redit (#616) ; la réponse et `GET /runs/{id}/approvals/{approvalId}` disent `choice`, ce que la personne a choisi), `GET /runs/{id}/approvals/{approvalId}` ; la tâche réclamée porte `rules` et `testCommand` ; depuis le 29/10/2026, `POST /claim` prend un corps facultatif `{agentReady, agentProblem}` : un poste qui ne peut pas lancer l'agent (Claude Code déconnecté, absent ou trop ancien) ne reçoit rien, et l'agent n'est plus proposé, avec la cause (R37) ; `POST /runs/{id}/result` prend `refused` quand une règle a refusé la mission au départ, que l'écran dit « Not started » (R38)) : endpoints **machine** du runner local (ADR-013), jeton de compte de service Keycloak, 403 pour un jeton utilisateur ; n'existent que si `delivery.local-runner.enabled=true` ; masqués de la doc Fern | ✅ |
| DesktopSignInController | `/api/auth/desktop` (`POST /token` code à usage unique + vérificateur PKCE → jeton `tfa_` ; `POST /session` relit le compte, 401 = session fermée ; `POST /revoke`) : public, limité comme un login (`/session` comme le renouvellement) ; profil `!desktop` (19/10/2026) | ✅ |
| DesktopSessionController | `/api/users/me/desktop-sessions` (`POST /authorize` → adresse de retour de l'app avec son code ; `GET` ordinateurs connectés ; `DELETE /{id}`) (19/10/2026) | ✅ |
| DesktopLicenseController (licensing) | `/api/auth/desktop/license` (`POST`, le jeton de la session du poste dans le corps → `{license}` : l'enveloppe DSSE de la licence de son équipe, signée pour ce poste, sans adresse e-mail, ou `null` sans équipe active ; 503 quand le service n'a pas de clé de signature, et l'app garde la licence qu'elle a ; 401 = session fermée) : public, avec son propre quota (20/min par adresse, à part de ceux de la connexion) ; profil `!desktop` ; dans la liste exacte des routes du service en ligne (`CloudRoutes`) (22/12/2026, V138) | ✅ |
| LicenseStatusController (licensing) | `/api/desktop/license` (`GET` → `state` : `FREE`, `ACTIVE`, `ENDING`, `GRACE`, `LAPSED` (grâce passée, offre en cours), `EXPIRED` (fin de l'offre passée), `LEFT` (le service ne rend plus la licence) ou `CLOCK`, avec l'offre, l'équipe, le rôle, les sièges, `expiresAt`, `endsAt`, `graceUntil`, `renewsAt` (le prochain renouvellement d'un abonnement qui se renouvelle, 23/12/2026) et `paymentFailed`) : la licence que la coque a rangée (ou la trace de celle que le service ne rend plus), ouverte sans réseau par le backend local ; profil `desktop` seul (22/12/2026) | ✅ |
| DesktopBillingController (billing) | `/api/auth/desktop/billing` (`POST /checkout`, le jeton de la session du poste, la période `MONTH` ou `YEAR`, les sièges (2 à 9999) et le nom d'une équipe à créer → `{url}` de la page de paiement de Stripe ; `POST /portal`, le jeton → `{url}` du portail client) : 401 session fermée, 403 pas la propriétaire de l'équipe, 409 équipe qui paie déjà, moins de sièges que de membres ou pas d'abonnement, 503 sans réglages de Stripe, 502 Stripe ne répond pas ; public, 10/min par adresse ; profil `!desktop` ; dans `CloudRoutes` (23/12/2026, V141) | ✅ |
| StripeWebhookController (billing) | `/api/stripe/webhook` (`POST`, les six événements de Stripe, signés : 200 traité ou déjà traité, 400 signature fausse ou corps illisible, 503 sans secret, 502 quand Stripe ne répond pas à la relecture de l'abonnement, et Stripe relivre) : public, authentifié par sa signature ; chaque événement compté une fois ; profil `!desktop` ; dans `CloudRoutes` (23/12/2026, V141) | ✅ |
| PasskeySignInController | `/api/auth/passkey` (`POST /options` défi, 30/min/IP ; `POST /login` réponse du navigateur → session, refresh en cookie, 10/min/IP) : public (19/10/2026) | ✅ |
| PasskeyController | `/api/users/me/passkeys` (`POST /options`, `POST` ajout, `GET` liste, `DELETE /{passkeyId}`) (19/10/2026) | ✅ |
| RunnerAuthController | `/api/auth/runner` (→ `POST /token`) : `client_credentials` relayé vers Keycloak pour un client `tf-runner-*` ; public, limité en débit comme un login ; même condition d'activation | ✅ |
| RunnerProvisioningController | `/api/delivery/runners` (→ `GET` état, `POST` provisionner) : **libre-service** « Connect a runner » (28/09/2026), jeton **utilisateur** ; crée ou met à jour l'identité du runner de l'appelant (client `tf-runner-u<id>` en `client_credentials` seul, rôle `delivery-runner`, propriétaire = e-mail de l'appelant) et rend le secret **une seule fois** (régénéré à chaque `POST`) ; `GET` ne renvoie jamais de secret ; hors du préfixe machine `/api/delivery/runner/` ; même condition d'activation | ✅ |

<blockquote class="important">
Tous les contrôleurs portent désormais <code>/api</code> (règle d'or n°1, vérifiée au 28/08/2026). Les anciens « Chat » (<code>ChannelController</code>) et « Discussions » (<code>DiscussionController</code>) n'existent plus dans le code : ni contrôleur, ni route. Voir §4.1.
</blockquote>

## 3. Cartographie par domaine

Services front dans `frontend/lib/api/`. Lecture : `fonction front` → `méthode HTTP chemin` → contrôleur.

**Aligné ✅** — Auth (`auth-service` ↔ `AuthController`), Utilisateur (`user-service` ↔ `UserController`),
Workspace (`workspace-service`), Projet + Labels (`project-service`, `label-service` ↔ `ProjectController` :
CRUD, `/members`, `/teams`, `/labels`, **`GET /activity?days=N`** = activité quotidienne de tous les projets visibles en un appel, pour les sparklines ; l'ancien `GET /{id}/activity` (QA2-32) est retiré le 18/10/2026),
Issue (`issue-service` ↔ `IssueController` : CRUD, **`GET /paged?page&size`** = liste paginée additive pour l'infinite-scroll backlog (QA2-33), `/statuses` + `/reorder`, `/types`, `/comments`,
`/activity`, `/smart-assign`, `/relations` ; le 01/11/2026 : une ligne d'activité porte `via`, l'agent par qui l'action est passée (`Cortex`, `Claude Code`, null pour la personne seule), et les types `CHECKLIST_CHECKED`, `CHECKLIST_UNCHECKED`, `PULL_REQUEST_OPENED`, `MISSION_APPLIED`, `MISSION_DISCARDED`, `MISSION_RETRIED`, puis `MISSION_MARKED_DONE` (02/11/2026, V114) ; `POST /issues` prend `storyPoints` (0 à 100) et n'attache que des labels du projet ; en temps réel, `/topic/projects.{projectId}` porte `created`, `updated` et `deleted` avec l'issue, et depuis le 02/11/2026 `activity` avec le seul id de l'issue, après le commit d'une ligne d'activité : la fiche ouverte relit son fil ; depuis le 13/11/2026, `relation.added` et `relation.removed` avec le lien, et les types d'activité `RELATION_ADDED` et `RELATION_REMOVED`, V131), Analytics (`analytics-service` : `/kpis`, **`/throughput?bucket=DAY|WEEK`** = série throughput, `WEEK` (8 sem., défaut) ou `DAY` (30 j, tendance « 1 mois » du dashboard ; 26/06/2026),
`/burndown`, `/capacity`, `/insights`, **`POST /chart`** = génération de graphe par l'IA (2 modes : série temporelle ou **répartition « X par Y » calculée en base** via un moteur de requête whitelisté — le modèle interroge la vraie DB sans écrire de SQL ; 10/07/2026), **`POST /breakdown`** = ré-exécution d'une répartition, **`GET/POST /charts`** + **`DELETE /charts/{id}`** = graphes épinglés « Custom »), Notifications (`notification-service`), Sales, Avatars (`FileController`).

**Workflows d'analyse IA ✅** (10/07/2026) — `analysis-service` ↔ `AnalysisController`. L'analyse est **asynchrone** :
`POST /analysis` (`{projectId, depth}`) rend immédiatement un job, exécuté en `@Async` par `AnalysisJobRunner` ;
`GET /analysis` (dock) · `DELETE /analysis/{jobId}` (masquage) ·
`POST /analysis/{jobId}/answer` (HITL — reprise après clarification du modèle).
La décision produite est persistée : `GET /projects/{projectId}/brief` (→ `null` si aucune analyse aboutie), et chaque
priorité est actionnable : `POST /priorities/{id}/accept` (→ crée l'issue liée), `/pin`, `/dismiss` (bascules), `PUT /priorities/{id}` (édition).
Le job publie chaque changement de statut sur `/topic/projects.{projectId}.analysis` (STOMP), ouvert à qui voit le
projet comme son board ; il ne porte plus de plan d'étapes (champ `plan` retiré par TF-J1-3, PR #468) ; jusqu'au
31/10/2026 il passait par `/topic/analysis.{workspaceId}`, ouvert à tout l'espace, canal retiré depuis (tout
abonnement y est refusé). Le front s'y abonne pour un projet ouvert (`useProjectLive`, 13/11/2026, R166) ; le dock garde son polling 5 s tant qu'un
workflow est actif. `POST /analysis` sur un projet que la personne ne voit pas répond 404.
> Remplace l'ancien `POST /projects/{projectId}/decision` (synchrone, non persisté), **supprimé** le 10/07/2026 avec `DecisionController`.
> `GET /analysis/{jobId}` est retiré le 18/10/2026 (lot 3) : le panneau lit la liste.

**Les processus ✅** (14/11/2026, séance n°25, R174 à R176, ADR-027) : `process-service` et `useProcessStore` ↔ `ProcessController`.
Un processus est une définition versionnée d'étapes, dans la sémantique d'un sous-ensemble de BPMN 2.0 ; sa forme de référence est le modèle de TaskForce, `taskforce-process/1`, en JSON : `{format, key, name, description?, derivedFrom?, steps, flows}`, une étape `{id, type, name, answeredBy, lock?, agent?, human?, wait?, rules?, documents?, issue?, steps?, flows?}`, un chemin `{id, from, to, name?, otherwise?, condition?: {text, step, outcome}}`. Le XML de BPMN 2.0 n'est qu'un format d'échange : l'export écrit le sous-ensemble, l'extension `tf:` et un dessin calculé ; l'import lit l'un et l'autre et ignore le dessin. La liste écrite du sous-ensemble (24 éléments, figés sur le processus d'E20, et les refus avec leur raison) et l'extension `tf:` (namespace `https://taskforce-project.fr/schema/process/1`) sont dans `contracts/process/README.md` du dépôt de code, avec le schéma `taskforce-process-1.xsd` ; en bref :

| Élément de BPMN 2.0 | Dans le modèle |
| --- | --- |
| `startEvent` sans déclencheur ; `endEvent`, avec `terminateEventDefinition` au niveau du processus seulement | `start` ; `end`, `terminate` |
| `subProcess` intégré, au niveau du processus | `stage`, une colonne de la vue |
| `adHocSubProcess`, qui ne tient que des `serviceTask` | `zone`, l'agent y choisit l'ordre, sous ses règles |
| `serviceTask` dans une zone ; `userTask` | `agent` ; `human` (accord, saisie typée, liste de contrôle de moins de dix lignes, signification de la signature) |
| `exclusiveGateway` avec `default` ; `parallelGateway` | `decision` ; `parallel` |
| `intermediateCatchEvent` avec une minuterie (`timeDuration`) ou un message (`message`) | `wait` : une durée, ou ce qu'une personne fournit |
| `boundaryEvent` avec une minuterie qui interrompt, ou une erreur | `deadline` ; `failure` |
| `sequenceFlow` et son `conditionExpression` | un chemin ; les mots de la condition, et `tf:condition` ce que du code juge |

| Extension `tf:` | Ce qu'elle porte |
| --- | --- |
| `tf:process` `format` `derivedFrom` | le format du modèle, le workflow par défaut d'où il dérive |
| `tf:step` `answeredBy` `lock` `lockRef` `issue` | qui répond de l'étape (`person:<id>`, dix-huit chiffres au plus, `role:owner`, `role:admin`, `project-lead`), le verrou et sa source (`floor`, `rule`, `author`, `pause-point` et lequel), l'issue portée |
| `tf:agent` (`tf:tool`), `tf:human` `prefill` (`tf:item`, `tf:field`, `tf:choice`), `tf:wait` `from`, `tf:rule` `ref` `version`, `tf:document` `name` | l'agent, son modèle, ses outils, ses tentatives (trois au plus) et son délai ; qui fait la tâche humaine, sa sorte, sa question, ce que signifie sa signature, ses lignes (une liste peut s'ouvrir sur sa dernière réponse dans l'instance, `last-answer`), ses champs ; qui fournit ce qu'une attente attend ; les règles et leur version ; les documents attendus |
| `tf:condition` `step` `outcome` | l'issue d'une étape qui précède la décision : `approved`, `refused` (un accord), `succeeded`, `failed` (un agent) |

Un seul vérificateur (`ProcessValidator`) pour tout ce qui entre : un refus est `{code, stepId, step, message}`, le message une phrase à montrer telle quelle, le code stable (`noOwner`, `agentOutsideZone`, `agentWithoutRules`, `lockedStepMissing`, `lockedStepUnlocked`, `pausePointMissing`, `pausePointMisplaced`, `decisionWithoutCondition`, `waitWithoutWhat`, `noEnd`, `notInSubset`, `joinShape`, `decisionLoop`, `tooDeep`... 65 en tout, puis `moreProblems`, qui compte ce qui suit les cinquante premiers ; le service y ajoute `unchanged` et `unreadable`). `Check` = `{passed, digest, problems}` ; `Import` = `{passed, digest, model, problems, notes}`, `notes` disant ce qui a été laissé de côté (le dessin, les notes dessinées, les réglages d'un autre outil, en extensions ou en attributs comme `camunda:class` ; tout autre attribut ou enfant qu'un élément du sous-ensemble ne connaît pas est refusé) ; une publication rend `{version, refused}`, l'un des deux rempli : 201 avec la version, 422 avec les refus, ce que la référence d'API dit. L'empreinte (`digest`, `sha256:...`) porte sur le modèle, jamais sur le texte du fichier : un modeleur qui le réécrit ne la change pas. Une version ne change jamais, en base comme dans le service (V132), et ne s'efface qu'avec sa définition, son projet ou son espace. Lire : quiconque voit le projet (404 pour un projet privé qu'on ne voit pas, 403 hors de l'espace) ; publier : le responsable du projet, un propriétaire ou un administrateur de l'espace (403 sinon), jugé par le moteur des règles comme `harness.change` d'une personne, au journal (`PROCESS_PUBLISHED`). Le schéma de sortie d'un brouillon pour les modèles (W4) : `resources/process/taskforce-process-draft-1.schema.json` du backend.

**Hôte MCP ✅** (12/07/2026) — `McpActionController` (`/api/workspaces/{slug}/mcp`). TaskForce **consomme** des
serveurs MCP externes : un connecteur du workspace portant un `mcpUrl` (config chiffrée) expose ses outils à
Cortex (découverte `tools/list`, namespacing `<connecteur>__<outil>`, fusion dans la boucle de tool-calling).
Les **écritures externes** sont **proposées** (toolCall `pending`) puis exécutées après validation via
`POST /mcp/actions/execute` (`{toolRef, arguments}` ; `toolRef` sous le nom exposé à Cortex ou d'origine). Gestion
des serveurs : `GET /mcp/servers` (joignabilité, nom, outils après allow-list `mcpAllow`), `POST /mcp/servers`
(`{connectorKey, name?, mcpUrl, mcpToken?, headerName?, mcpAllow?, shared?, localApproved?}`, config **chiffrée**), `DELETE
/mcp/servers/{connectorKey}`. Clé : un préréglage du catalogue, `custom` pour un nouveau serveur personnalisé (nom
obligatoire, clé `custom-<slug>` tirée du nom), ou la clé `custom-…` d'un serveur existant ; les natives et les clés
inconnues sont refusées (lot 6). Le jeton part en `Authorization: Bearer`, ou tel quel dans `headerName`. Ouvert à tout
workspace (ADR-016) ; une écriture proposée par Cortex est offerte à la personne, par sa propre connexion, et toujours
validée ; seule une écriture par une connexion partagée avec l'espace demande un propriétaire ou un admin. Catalogue : `GET /integrations/catalog` (3 natives, puis chacun des 104 préréglages, essayé ou non, depuis la
décision de la Présidence du 12/11/2026 : `tried` dit seulement lequel a été essayé de bout en bout, aujourd'hui
Linear ; puis les serveurs personnalisés) ; les routes
`/integrations/connectors/{key}` sont retirées (lot 6). Détail : [IA-MCP-002](../02-produit/IA.md).

**Ranger où l'entreprise le choisit, et lire ses fichiers en direct ✅** (12/11/2026, TF-J2-14 et la part fichiers de TF-J2-5, PR [#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528)) : `GET /api/workspaces/{slug}/storage` et `GET /projects/{projectId}/storage` rendent `{scope, target, inherited, canEdit, choices, documents}` : la cible (`storage` parmi `server`, `machine`, `google-drive`, `onedrive`, `folderName`, `folderUrl`, `path`, `from` parmi `project`, `workspace`, `default`, `chosenBy`), pour un projet celle de l'espace, les cibles que la personne peut choisir avec ce qu'elle doit faire d'abord (`state` : `ready`, `connect`, `allow-changes` ; `machine` sur l'app desktop seulement), et les documents rangés (`title`, `fileName`, `storage`, `folderName`, `webUrl`, `version`, `sizeBytes`, `savedAt`, `projectId`, `savedFor`, `approvedBy`). `PUT` (`{storage, folderId?, driveId?, path?}`) choisit, après avoir vérifié le dossier chez l'éditeur par la connexion de la personne ; `DELETE` revient au choix du dessus. `GET /storage/documents/{documentId}/link` rend `{url}` (le lien de l'éditeur, ou un lien temporaire du serveur). `GET /storage/google/picker` rend `{developerKey, appId, accessToken}`, le jeton court de la connexion de la personne elle-même, avec `Cache-Control: no-store`. `GET /storage/microsoft/folders?driveId=&itemId=` rend `[{driveId, itemId, name, kind}]` (`drive`, `library`, `folder`). Deux préréglages servis par l'API de leur éditeur, sans serveur MCP : `google-drive` et `microsoft-365`, par `POST /mcp/servers/{key}/connect` comme les autres ; leurs outils pour Cortex : `search_files`, `read_file`, et pour Microsoft `list_teams`, `read_channel`, `list_chats`, `read_chat`, `post_channel_message`, `post_chat_message`. Cortex range par `save_document`, qui attend toujours l'accord d'une personne. Le retour public `GET /api/mcp/oauth/callback` accepte aussi `error_description` et `admin_consent`.

**Ce que les connexions et les règles garantissent ✅** (12/11/2026, revue du code de J2, PR [#530](https://github.com/taskforce-project/taskforce-fullstack/pull/530)) : le retour public `GET /api/mcp/oauth/callback` garde le code avec son `state` et redirige vers l'app avec `mcp=finish`, `connector`, `state` et `finish` (un jeton à usage unique) ; l'app, connectée, finit par `POST /api/mcp/oauth/complete` (`{state, finish}`, authentifié), qui rend `{outcome, connectorKey}` (`connected` ou `error`) : seule la personne qui a lancé la connexion la finit, une fois. Les refus du retour restent `mcp=admin` et `mcp=error`. La clé d'un préréglage ne mène qu'à son serveur officiel : `POST /mcp/servers`, `POST /mcp/servers/{key}/connect` et `POST /mcp/servers/{key}/oauth/start` refusent une autre adresse (400). Une demande de `GET /delivery/runs/{id}/activity` porte `binding` : vrai, la décision lie (une couche de l'entreprise, des obligations, un seuil, le socle) et un accord n'y vaut qu'une fois, même demandé pour la mission. `POST /mcp/actions/execute` rend `refused` quand une règle désigne d'autres personnes pour accorder. Une règle de l'entreprise sans action ne passe plus la vérification (`noAction`).

**Ce qu'une entreprise doit pouvoir vérifier ✅** (13/11/2026, séance n°23, R160, PR [#532](https://github.com/taskforce-project/taskforce-fullstack/pull/532)) : les routes ne changent pas, leurs services vérifient eux-mêmes le rôle : `POST /mcp/servers`, `POST /mcp/servers/{key}/connect` et `/oauth/start`, `DELETE /mcp/servers/{key}` et `/tools/approve` demandent un membre pour sa propre connexion, un propriétaire ou un admin avec `shared=true` ; `GET /mcp/apps` et `PUT|DELETE /mcp/apps/{key}`, un propriétaire ou un admin (403 sinon). Le retour public ne rend `mcp=admin` que sur une erreur d'administrateur de l'éditeur ou un code d'Entra, jamais sur le refus de la personne (`access_denied`) ; le premier retour clôt le flux, quel qu'il soit : un second retour, même une erreur, et un retour après l'échéance rendent `mcp=error` sans rien changer. Un document rangé sans projet (rangé hors d'un projet, ou dont le projet a été supprimé) ne figure dans `GET /storage` et ne s'ouvre par `GET /storage/documents/{documentId}/link` que pour un propriétaire, un admin ou la personne pour qui il a été écrit (404 sinon). `GET /api/workspaces/{slug}/audit` rend aussi `COMPANY_APP_CHANGED` (`saved`, `removed` : l'identifiant du client, jamais son secret), `SHARED_CONNECTION_CHANGED` (`connected`, `disconnected`, `tools-approved`, `waiting-for-admin` : l'outil, l'hôte, jamais un jeton ni l'adresse entière) et `STORAGE_TARGET_CHANGED` (`chosen`, `reset` : d'un dossier de la machine, son seul nom), écrites une fois le changement validé. `POST /mcp/import` demande un propriétaire ou un admin, vérifié par son service. La référence (`fern/openapi/openapi.json`) est régénérée, avec `POST /api/mcp/oauth/complete`.

**La vue du workflow, ses données vivantes ✅** (13/11/2026, séance n°24, R166, PR [#535](https://github.com/taskforce-project/taskforce-fullstack/pull/535)) : trois lectures et un flux du projet, pour une vue qui ne montre que du vivant. `GET /api/workspaces/{slug}/projects/{projectId}/issues/relations` rend `{relations, subIssues}` en une lecture : chaque relation telle qu'elle a été posée (`{id, relationType, source, target, createdBy, createdAt}`, `source` et `target` en `IssueSummary` ; « source BLOCKS target » se lit « la source bloque la cible »), et chaque sous-issue avec son parent (`{parent, issue}`), que la liste des issues ne porte pas (elle ne prend que le premier niveau) ; sans les issues archivées, comme le board ; gardée comme la liste des issues (membre de l'espace, puis projet visible, 404 sinon). Poser ou retirer un lien publie `relation.added` ou `relation.removed` sur `/topic/projects.{projectId}` après le commit, avec le lien (`relation`, la forme de la lecture), et entre à l'activité des deux issues (`RELATION_ADDED`, `RELATION_REMOVED`, V131) : la valeur dit le lien vu de l'issue, puis la clé de l'autre (`BLOCKS WEB-12`, `BLOCKED_BY`, `DUPLICATE_OF`, `DUPLICATED_BY`, `RELATES_TO`). `DELETE .../issues/{issueId}/relations/{relationId}` exige maintenant que l'issue du chemin soit du projet du chemin (404 sinon) : un membre qui écrit dans son propre projet pouvait retirer le lien d'un autre projet, même d'un autre espace. `GET /api/workspaces/{slug}/delivery/projects/{projectId}/runs?page=0&size=20` (`size` jusqu'à 50 ; `page` jusqu'à 1 000 000, au-delà la page se lit vide au lieu d'échouer) rend une page (`PageResponse`) des missions du projet, la plus récemment créée d'abord, dans un ordre que l'avancée d'une mission ne change pas : chacune `{run, step, links, approvals}` ; `run` comme `GET /delivery/runs` ; `step`, son étape en cours, `{key, seq, kind, tool, at}` : `key`, l'une des cinq étapes (`understand`, `plan`, `do`, `check`, `handover`), que le serveur calcule avec les règles de la vue du travail (`MissionSteps` ; le serveur et l'écran rejouent les mêmes cas, `contracts/mission-steps/cases.json`), avec le dernier événement de la chronologie (`seq`, `kind`, `tool`, `at`, nuls avant le premier) ; `links` `{branch, pullRequestUrl, followUpOf, followedUpBy}` ; `approvals`, ses demandes encore ouvertes avec les champs de `GET /runs/{id}/activity`, `canDecide` calculé pour la personne qui lit comme `RuleApprovers` en décide ; une mission dont le runner s'est tu (aucun signe de vie depuis `delivery.local-runner.heartbeat-timeout-minutes`, 10 par défaut) n'en montre aucune, comme « Waiting for you ». Les missions en attente ou en cours de la page avancent à la lecture (dix au plus), une demande échue passe `EXPIRED`, une seule fois : deux lectures qui se croisent ne la closent qu'une fois, et seule celle qui l'a close l'écrit au dossier de preuve et l'annonce. `GET /delivery/projects/{projectId}/runs/{runId}` rend une ligne, que l'écran relit quand le flux l'annonce. Seul un membre de l'espace qui voit le projet lit quelque chose (403 hors de l'espace ; 404 pour un projet d'un autre espace, un projet privé qu'il ne voit pas, ou une mission d'un autre projet). Le flux `/topic/projects.{projectId}.delivery` (STOMP, ouvert à qui voit le projet, comme `.analysis`) publie `{type, projectId, runId, issueId, status, outcome, approvalId, approvalStatus, step}` après le commit : `run` (une mission créée, partie, finie, son résultat tranché), `approval` (une demande ouverte, signée, tranchée ou échue), `step` (sa chronologie a avancé, une fois par lot du runner) ; chaque événement porte l'étape en cours de la mission après ce changement (`step`, la forme de la ligne ; nulle si elle n'a pu se lire, l'écran relit alors la mission) ; jamais `canDecide`, que chacun relit. S'abonner aux flux d'un projet exige aussi d'être membre de son espace : un projet public se lisait en direct depuis un compte d'un autre espace de l'instance. Depuis [#537](https://github.com/taskforce-project/taskforce-fullstack/pull/537) (14/11/2026), un abonnement n'est accepté que pour les destinations exactes de l'app, chacune avec sa vérification (`/topic/notifications.{userId}` et `/topic/cortex.{userId}` pour cette personne, `/topic/projects.{projectId}`, `.analysis` et `.delivery` pour qui voit le projet) : une autre forme sous `/topic` ou `/queue`, une destination absente ou un caractère de motif (`*`, `?`, `{`, `}`, `#`) répondent `Invalid channel`. Un client ne publie sur aucune destination du broker : un `SEND` sous `/topic`, `/queue` ou `/user`, ou sans destination, est refusé ; le front n'en envoie aucun. La référence (`fern/openapi/openapi.json`) est régénérée.

**L'application Workflow d'un projet ✅** (15/11/2026, séance n°25, R166, lot W1, PR [#542](https://github.com/taskforce-project/taskforce-fullstack/pull/542)) : trois routes et deux contrats qui s'étendent, pour la vue du workflow d'un projet. `GET /api/workspaces/{slug}/projects/{id}/objective` rend l'objectif du projet, `{goal, targetDate, criteria, updatedBy, updatedAt, canEdit}` : `goal`, le but en une phrase, nul quand le projet n'en a pas (alors ni date, ni critère, ni auteur) ; `targetDate` (`AAAA-MM-JJ`) ou nulle ; `criteria`, d'un à cinq textes, dans l'ordre donné ; `updatedBy`, le nom de qui l'a posé ou changé en dernier ; `canEdit`, si la personne qui lit peut le changer. `PUT .../objective` (`{goal, targetDate, criteria}` : le but non vide, 280 caractères au plus ; la date facultative ; d'un à cinq critères non vides, 200 caractères chacun ; 400 sinon) le pose ou le remplace en entier et rend la même forme ; `DELETE .../objective` le retire et rend l'objectif vide. Lire demande d'être membre de l'espace et de voir le projet (404 pour un projet d'un autre espace ou un projet privé qu'on ne voit pas) ; poser ou retirer, d'être aussi le responsable du projet, ou un propriétaire ou administrateur de l'espace (403 sinon). Poser ou retirer l'objectif entre au journal d'audit (`PROJECT_OBJECTIVE_CHANGED`), sans son texte. `GET /api/workspaces/{slug}/projects/{projectId}/attachments/counts` rend `[{issueId, count}]`, le nombre de pièces jointes de chaque issue du projet qui en a, sans les archivées, en une lecture, gardée comme les autres routes des pièces jointes. `POST /api/workspaces/{slug}/delivery/runs/{runId}/approvals/{approvalId}` prend aussi `reason` (`{decision, scope, reason}`), facultatif, 500 caractères au plus (400 au-delà) : pourquoi, en une ligne ; il entre au dossier de preuve avec la décision ou la signature ; rien d'autre ne change. Chaque relation de `GET /api/workspaces/{slug}/projects/{projectId}/issues/{issueId}/relations` dit `fromTarget` : vrai quand l'issue lue est la cible du lien tel qu'il a été posé ; `relationType` se lit alors depuis l'autre issue (« A BLOCKS B », lu depuis B : B est bloquée par A). Aucun flux nouveau : la vue écoute `/topic/projects.{projectId}`, `.delivery` et `.analysis`. La référence (`fern/openapi/openapi.json`) est régénérée. **MAJ 16/11/2026 (relecture R159)** : la date visée de `PUT .../objective` tombe entre 2000 et 2100 (400 sinon) ; le fichier de projet (`/export`, `/import`) emporte l'objectif ; `/topic/projects.{projectId}` annonce aussi, après le commit et sans contenu, `objective.changed` (`{action, projectId}`) et `attachments.changed` (`{action, projectId, issueId}`) : l'écran relit ce qu'il montre avec les droits de la personne ; chaque demande de `GET /runs/{id}/activity` et des missions d'un projet porte `signedAt`, l'heure de chaque signature dans l'ordre de `signedBy`. La référence est régénérée.

**Se brancher à n'importe quel outil, une connexion par personne ✅** (12/11/2026, TF-J2-12 et TF-J2-13, PR [#523](https://github.com/taskforce-project/taskforce-fullstack/pull/523)) : une connexion appartient à la personne (`shared=false`, le défaut ; un membre suffit) ; une connexion partagée avec l'espace (`shared=true`) se crée, se déconnecte et se réaccorde par un propriétaire ou un administrateur. `POST /mcp/servers/{key}/connect` (`{name?, mcpUrl?, mcpToken?, headerName?, shared?, allowWrites?, localApproved?, returnTo?}`) rend `{next, authorizeUrl, message}` : `browser`, `connected`, `admin`, `company-app`, `key` ou `local`. `GET /mcp/servers` rend, pour la personne, ses connexions et celles de l'espace : `host` (jamais l'adresse entière), `scope`, `state`, `accountLabel`, `tools`, `changedTools`. `DELETE /mcp/servers/{key}?shared=` révoque chez l'éditeur (RFC 7009) et rend `{revoked, revocable, servers}`. `POST /mcp/servers/{key}/tools/approve?shared=` réaccorde les outils changés. `GET /mcp/servers/{key}/tools` dit la classe décidée par TaskForce (`readOnly`) et `changed`. `POST /mcp/actions/execute` (`{toolRef, arguments, confirmed?}`) passe par les règles et le dossier, et rend `{toolRef, status, output, reason}` (`success`, `refused` ou `confirm` ; jamais `error` : un outil qui échoue entre au dossier, et la requête échoue). `GET /mcp/apps`, `PUT|DELETE /mcp/apps/{key}` (`{clientId, clientSecret}`, secret chiffré, jamais rendu) : l'application de l'entreprise. Publics : `GET /api/mcp/oauth/client.json` et `/desktop-client.json`, nos documents de métadonnées client (CIMD) ; le retour accepte `iss`. `GET /integrations/catalog` ajoute à chaque outil `state`, `accountLabel`, `scope`, `connection`, `admin`, `apiKey`, `companyApp`, `writeChoice`, `blocked`, `tried`, et range les catégories dans l'ordre du registre.

**OAuth MCP 1-clic ✅** (02/09/2026, `[TF-MCP-02]`) : connexion d'un serveur MCP **sans coller de token**, via OAuth 2.1 **générique** (valable pour tout serveur conforme, zéro code par service). `POST /mcp/servers/{key}/oauth/start` (`{mcpUrl, name?, returnTo?, shared?, allowWrites?}` ; un membre pour sa propre connexion, un propriétaire ou un admin pour une connexion partagée ; `name` gardé jusqu'au callback, V97) : **découverte** (probe `401`/`WWW-Authenticate` → Protected Resource Metadata RFC 9728 → Authorization Server Metadata RFC 8414) + le client, dans cet ordre : l'application de l'entreprise, la nôtre, notre document CIMD, puis la **Dynamic Client Registration** RFC 7591 + **PKCE S256**, renvoie l'URL d'autorisation (le front y redirige). `GET /api/mcp/oauth/callback` (**public** : résout le workspace via le `state` anti-CSRF, jamais l'URL) : échange le code, stocke les tokens **chiffrés** dans le `config` de la connexion (**refresh auto** avant expiration via `McpTokenService`), redirige **toujours** vers l'UI. Table éphémère `mcp_oauth_states` (V82). **`SsrfGuard`** sur chaque fetch de découverte/DCR/token. Prouvé en live contre Linear (découverte + DCR + URL d'autorisation OK). Le champ URL + token reste en fallback bring-your-own. **Déployé en prod le 02/09/2026** (#218, `--admin --squash`, auto-deploy VM1+VM2 ; V82 appliquée, backend sain, callback public vérifié `302` vers le front prod). Durcissement (#217) : `SsrfGuard` valide aussi l'`authorization_endpoint` (issu de metadata semi-fiable) avant la redirection navigateur.

**Une carte par outil, et la raison d'un échec de connexion (12/11/2026, revue des écrans de J2, R160, PR [#531](https://github.com/taskforce-project/taskforce-fullstack/pull/531))** : `GET /integrations/catalog` montre GitHub, Slack et Plane une seule fois ; chacune porte dans `live` le préréglage MCP du même outil (`github-mcp`, `slack-mcp`, `plane-mcp`), avec son propre état, et ces préréglages n'ont plus de fiche à part (`total` compte les cartes, `connected` une carte branchée par l'un ou l'autre accès). `state` vaut aussi `NEEDS_SETUP` : l'outil attend l'application de l'entreprise et la personne qui regarde est propriétaire ou administratrice, à qui l'étape revient ; un membre lit toujours `WAITING_FOR_ADMIN`. Un échec de connexion rend dans `error` un code stable que l'écran dit en mots (`ConnectFailure`) : `CONNECT_OFFICIAL_SERVER_ONLY`, `CONNECT_ADDRESS_NOT_ALLOWED`, `CONNECT_NO_SIGN_IN`, `CONNECT_SIGN_IN_UNREACHABLE`, `CONNECT_SIGN_IN_UNTRUSTED`, `CONNECT_SIGN_IN_UNSUPPORTED`, `CONNECT_REGISTRATION_REFUSED` ; `message` reste le texte brut. Après la relecture (R159, R161) : trois codes de plus, `CONNECT_NO_CLIENT`, `CONNECT_HEADER_NOT_ALLOWED` et `CONNECT_LOCAL_NEEDS_APPROVAL` ; un 5xx de l'inscription chez l'éditeur rend `CONNECT_SIGN_IN_UNREACHABLE`, et une adresse que l'éditeur donne dans ses métadonnées et que la garde refuse rend `CONNECT_SIGN_IN_UNTRUSTED` (l'adresse que la personne saisit reste `CONNECT_ADDRESS_NOT_ALLOWED`) ; ces refus de la garde sont journalisés en WARN. `admin.redirectUri` donne à part l'adresse de retour que l'étape de l'administrateur demande d'enregistrer chez l'éditeur, nulle quand elle n'en demande pas.

**Webhooks sortants ✅** (18/10/2026, lot 6, ADR-020) : `WebhookController` (`/api/workspaces/{slug}/webhooks`),
propriétaires et admins seulement, lecture comprise. `POST` (`{url, eventTypes, active?}`) renvoie `{webhook, secret}`,
le secret n'étant montré qu'une fois ; `PUT /{id}` (URL, événements, pause) ; `POST /{id}/secret` (nouveau secret) ;
`POST /{id}/test` (envoie `ping` et renvoie le résultat) ; `GET /{id}/deliveries` (20 derniers envois) ; `DELETE /{id}`.
Événements : `issue.created`, `issue.updated`, `issue.deleted`, `comment.created`, `cycle.completed` (liste vide = tous).
Chaque envoi est un POST JSON `{id, type, createdAt, url, workspace, actor, data}` avec `X-TaskForce-Event`,
`X-TaskForce-Delivery`, `X-TaskForce-Timestamp` et `X-TaskForce-Signature: sha256=HMAC-SHA256(secret, timestamp + "." +
corps)` ; sans réponse 2xx, nouvelles tentatives après 1 min, 5 min, 30 min, 2 h et 6 h.

**GitHub et Slack ✅** (19/10/2026, lot 6, ADR-020) : `POST /integrations/github/issues/{issueId}/links` vérifie
`repoFullName` (owner/name), `prNumber` (positif), `commitSha` (hash) et des liens `prUrl`, `commitUrl` limités à
`https://github.com/` (400 sinon) ; une PR demande son numéro, un commit son hash. `GET .../links` relit chez GitHub le
statut des PR non fusionnées (au plus toutes les 5 minutes par lien, 5 liens par appel) et l'enregistre. Une erreur de
GitHub devient un message lisible (reconnecter GitHub, dépôt introuvable, quota atteint, GitHub injoignable, nom déjà
pris à la création d'un dépôt). `DELETE /integrations/github` et `DELETE /integrations/slack` révoquent le jeton chez
le service (au mieux) ; Slack retire aussi les canaux. Slack demande les portées `chat:write`, `chat:write.public`,
`channels:read`, `channels:history`, `users:read` et `incoming-webhook` ; `POST /integrations/slack/channels` refuse un
identifiant mal formé, un événement inconnu ou un canal déjà configuré. Commande de test d'un projet (S1, R32, 28/10/2026) :
`PUT /projects/{id}/repo/test-command` (`{testCommand}`, une ligne, 500 caractères au plus, vide = aucun test ; écriture
sur le projet), remise au runner dans chaque tâche réclamée (`testCommand`) ; `ProjectResponse.testCommand`. Dépôt d'un projet : `PUT /projects/{id}/repo`
(`{mode: "LINK", repoFullName}` ou `{mode: "CREATE", repoName, privateRepo}`) et `DELETE /projects/{id}/repo`, appelés
par la création du projet et par ses réglages.

**« Ma file » — endpoints agrégés ✅** (20/07/2026) — `MyWorkController` (`/api/workspaces/{slug}`). La vue est
**cross-projets** : elle affichait ses cycles et ses documents en rappelant l'API **projet par projet**, soit
`3 + 2N` requêtes par affichage (N = nombre de projets) — assez pour épuiser le quota de rate limiting à
l'usage normal. Deux endpoints agrégés remplacent ces boucles :
`GET /my-cycles` → `ApiResponse<List<MyWorkCycleResponse>>` avec
`MyWorkCycleResponse = { projectId, projectName, cycle: CycleResponse }` (décompte d'issues groupé en **une**
requête, `CycleIssueRepository.countByCycleIds`) et `GET /my-pages` →
`ApiResponse<List<MyWorkPageResponse>>` avec `MyWorkPageResponse = { projectId, projectName, page: PageResponse }`
(borné à **50 documents récents**). Périmètre des deux : les projets visibles par l'appelant
(`ProjectVisibilityGuard.viewableProjectIds`). L'enveloppe `{projectId, projectName}` est nécessaire parce que
`CycleResponse`/`PageResponse` sont normalement servis depuis une route **déjà scopée par projet**.
Mesure : « Ma file » passe de `3+2N` à **3 appels**, 0 appel par projet.
> ⚠️ `MyWorkController` passe de `@RequestMapping("…/my-issues")` à `@RequestMapping("/api/workspaces/{slug}")`
> + `@GetMapping("/my-issues")` : **l'URL externe de `/my-issues` est inchangée**.

**En-têtes de rate limiting exposés ✅** (20/07/2026) — le 429 était muet côté client : `RateLimitFilter`
n'émettait aucun `Retry-After`, et le profil `DEFAULT` (200 req/60 s, `refillIntervally`) rend tous les jetons
d'un coup en fin de fenêtre — l'attente réelle va donc de **0 à 60 s**, indevinable. Le filtre émet désormais
**`Retry-After`** et **`X-RateLimit-Remaining`**, tous deux **listés dans `CorsConfig.setExposedHeaders`** :
sans cette déclaration, le navigateur les masque au JavaScript en cross-origin et le contrat reste inutilisable.
Les préflights `OPTIONS` sont par ailleurs **exclus du comptage** (`shouldNotFilter`) — ils consommaient un
jeton chacun, divisant le quota réel par deux. Cf. [PC-033](../09-audits/Problemes_Connus.md).
**Lisible par le navigateur depuis le 19/10/2026** ([PC-053](../09-audits/Problemes_Connus.md)) : le 429 partait
sans en-têtes CORS, le limiteur passant avant le filtre CORS ; le navigateur le bloquait et l'app affichait une
panne réseau. `CorsConfig` enregistre désormais le `CorsFilter` en tête de la chaîne servlet : un 429 porte
`Access-Control-Allow-Origin`, `Access-Control-Allow-Credentials` et `Retry-After` (exposé).
**La garde de débit IA dit sa limite et la vraie attente** (29/10/2026, séance n°8, R52) : un refus de
`AiRateGuard` répond 429 avec le libellé `AI Rate Limited`, un message qui nomme la limite (une requête IA par
minute et par compte, le budget du compte, ou celui de l'instance) et l'attente jusqu'à la minute suivante, et un
`Retry-After` exact : les fenêtres sont des minutes calendaires, l'en-tête valait 60 en dur. Le front affiche ce
message tel quel ; les autres 429 gardent le libellé général.

**L'accord d'une action de Cortex** (29/10/2026, R35) : `POST /api/workspaces/{slug}/assistant/actions/execute`,
corps `{tool, input, record}` (l'outil et les arguments tels que la réponse les a rendus, et le dossier de cette
réponse). 200 avec `{tool, status, output}` : `success`, `refused` quand les règles de l'espace refusent
désormais l'action, ou `error` (arguments illisibles). 404 si le dossier n'est pas celui de la personne dans cet
espace. 400 si le dossier est illisible ou plein, si l'outil n'existe plus, si une écriture externe est accordée par
quelqu'un qui n'est ni propriétaire ni administrateur (OSS-1.5), ou si le dossier n'attend pas cette action (jamais
proposée, ou déjà accordée). L'accord est gardé au dossier avant l'action ; le résultat, après.

**Une question avant la carte** (01/11/2026, R102) : dans la réponse de `POST /assistant`, un appel de `create_issue`
peut finir au statut `question` : il manque ce que seule la personne peut dire (le projet, ou la personne nommée quand
elle désigne plusieurs membres ou aucun). Rien n'est préparé, aucun accord n'est attendu, et la réponse de Cortex est sa
question. Les arguments de `create_issue` : `project`, `title`, `description`, `priority`, `status`, `dueDate`,
`checklist` (l'ancien `subtasks` se lit encore), `assignee`, `labels`, `points`, `cycle` ; à l'accord, une valeur qui ne
se résout pas parmi ce qui existe dans le projet arrête la création (`success` avec la raison, rien de créé).

**Défaire ce que Cortex a créé** (30/10/2026, R77) : `POST /api/workspaces/{slug}/assistant/actions/undo`, corps
`{tool, record, ref?}` (`ref` depuis le 02/11/2026 : l'empreinte du résultat à défaire, rendue avec chaque appel ; absente, le dernier qui ne l'est pas encore). 200 avec `{tool, status: "success", output}` : ce qui est défait (« Removed the project PRICING… »).
404 si le dossier n'est pas celui de la personne dans cet espace. 400 si l'outil ne se défait pas (seuls
`create_project`, `create_issue` et `create_note`), s'il n'y a plus rien à défaire (déjà défait, aucune création
réussie), ou si l'objet a bougé (un projet avec des issues ou une page ajoutée, une issue commentée, une note avec une
page rangée dessous ou un lien d'une autre note).

**Les gestes du chat dans le MCP TaskForce** (02/11/2026, TF-J1-5, ADR-024 ; PR #480, en prod avec la 1.10.0). Une seule surface
d'outils : chaque outil du serveur MCP porte l'action que la table de règles juge, et Cortex se sert des gestes dans le
backend, au nom de la personne.

| Outil | Arguments | Action jugée | Pour Cortex |
| --- | --- | --- | --- |
| `update_issue` | `issue` (la clé, « TF-12 ») ou `projectId` et `issueId` ; `title`, `description`, `priority`, `status` (nom de colonne) ou `statusId`, `assignee` (nom, e-mail, « me », « none ») ou `assigneeId`, `addLabels`, `removeLabels`, `points` (0 retire), `cycle` (« none » sort), `dueDate` (« none » retire) | `issue.update` | fait d'emblée, avec Undo |
| `add_comment` | l'issue, `content` | `comment.create` | fait d'emblée, avec Undo |
| `delegate_issue` | l'issue, `agent` (Claude Code par défaut) | `mission.start` | demandé : une mission ne se défait pas d'ici |
| `get_mission` | l'issue | `issue.read` | fait : l'état et les demandes, rien n'est décidé |
| `delete_issue` | l'issue | `issue.delete` (règle `delete-issue`, demandée) | demandé, avec un aperçu de ce qui partirait |

Un geste rend `{summary, issue: {issueId, projectId, key, title, runId?}, changes?, comment?, mission?}` ; de quoi le
défaire reste au dossier de Cortex. Une clé inconnue, une valeur qui ne se résout pas, une mission déjà au travail :
une erreur d'outil (`isError`) qui dit les choix. Dans une session déléguée, la clé devient des ids avant la portée ;
`delegate_issue`, `get_mission` et `delete_issue` n'y sont jamais proposés.

Dans la réponse de Cortex, chaque appel porte `ref` (l'empreinte de son résultat au dossier, seulement s'il y a quelque
chose à défaire) et `target` (l'issue du geste ; pour une suppression demandée, `comments`, `checklist`, `mission`,
`archived` en plus) ; `POST /assistant/actions/execute` les rend aussi dans `AssistantActionResult`. `PATCH
/projects/{projectId}/issues/{issueId}` prend `unassign` et `clearDueDate` (`true`) : un champ à null ne retire rien
dans un patch partiel.

**L'écran, et les questions de TaskForce** (04/11/2026, TF-J1-8, R114 et R115 ; PR #484, en prod avec la 1.10.0).
`POST /assistant` prend `screen` (`{projectId, issueId?}`, entiers positifs, 400 sinon) : ce que la personne voit, que le
serveur relit avec ses droits ; absent, Cortex répond sans l'écran. Un geste à qui il manque ce qu'il exige rend un
appel au statut `question`, avec `question` (`{field, text, choices: [{value, label, recommended}]}`, le défaut d'abord)
et `ref`, l'empreinte de la question au dossier ; la réponse du tour est la question, dans un bloc signé
`> [!taskforce] TaskForce`. `POST /assistant/actions/answer`, corps `{tool, record, ref, value}` (tous requis) : la
valeur d'un choix ou une réponse tapée ; 200 avec l'appel tel que le geste continue (`AssistantToolCall` : une autre
question, `pending` pour sa carte, `success` avec `ref` et `target`, `refused`, `error`) ; 404 si le dossier n'est pas
celui de la personne, 400 si la question est déjà répondue ou la réponse vide.

**MAJ 23/12/2026 : pourquoi une action attend** (R161, second tour de #595 ; PR [#598](https://github.com/taskforce-project/taskforce-fullstack/pull/598)). Un `AssistantToolCall` au
statut `pending` porte `why` : pourquoi une règle demande l'accord de la personne, la raison de la règle, et pour la
demande du socle d'où vient le contenu du dehors ; absent quand la règle n'en donne pas. La carte le montre sous ce que
l'action fera, et le texte rendu au modèle le porte aussi. Pour le socle, `why` dit en mots simples ce qui a été lu, les
issues par leur clé seule (trois au plus, puis « and N more »), et qu'il faut vérifier l'action avant de l'accorder ;
une clé d'une autre forme que celle d'un projet n'est pas montrée.

**MAJ 19/11/2026 : où Cortex écrit** (R204 de la séance n°28 ; PR #548, pas encore en prod). Chaque `AssistantToolCall`
d'une écriture porte `where` (`AssistantWhere` : `{system, workspace, asked}`) : le lieu où l'action écrit (« TaskForce » ou
le connecteur), l'espace quand c'est TaskForce, et l'outil que la demande nommait quand il diffère ; la carte le montre
avant le geste. Les réponses peuvent aussi porter un bloc signé `TaskForce · done` (une phrase qui niait une action
faite, remplacée) ou `TaskForce · record` (ce que le tour et la conversation ont fait, à côté d'une phrase incertaine).

**MAJ 05/11/2026 : une carte de deux questions au plus** (R115 précisée par la Présidence ; PR #486, pas encore
fusionnée). Un appel au statut `question` porte `questions` (une ou deux, la carte) au lieu de `question` :
`{field, header, text, multiple, choices: [{value, label, description, recommended}]}`, quatre choix au plus, le
recommandé d'abord ; `multiple` dit que plusieurs choix se cochent. La réponse du tour dit les questions, une par
ligne, sous `> [!taskforce] TaskForce · asks`. `POST /assistant/actions/answer` prend `{tool, record, ref, answers}`,
une réponse par question (`{field, values, other}` : les valeurs des choix cochés, ce qui est tapé dans « Other » ;
deux réponses au plus, quatre valeurs au plus) ; 400 si une question n'a pas sa réponse, si une valeur n'est pas un
choix de la carte, si une question à un seul choix en reçoit deux, si un champ n'est celui d'aucune question de la
carte, ou si la carte est déjà répondue : rien n'entre alors au dossier. Un client MCP lit les questions d'une carte
dans l'erreur d'outil, l'une après l'autre (« ... Choices, several possible: bug (recommended). »).

**MAJ 05/11/2026 : ce que le test de la 1.10.0 a montré dans Cortex** (PR #491, en prod avec la 1.11.0). Une réponse de
`POST /assistant` dit le modèle que la passerelle a appelé (`answer.model`, null pour un repli) et, dans `answer.usage`,
ce que ce modèle a lu à son dernier appel : `lastPromptTokens` (les tokens de ce prompt, 0 sans appel) et
`contextWindow` (la fenêtre que la passerelle a donnée à la requête, Ollama seulement, null ailleurs). Le détail d'une
conversation (`GET /ai/conversations/{id}`) rend `model` pour chaque réponse gardée (V117). La carte d'une suppression
(`target` d'un appel `delete_issue` au statut `pending`) porte `column`, la colonne de l'issue. Après l'envoi d'une
carte (`POST /assistant/actions/answer`), les arguments du geste (`input`) portent `answered` : les questions auxquelles
la personne a répondu, une fois par réponse ; seul le serveur l'écrit.

**MAJ 08/11/2026 : la conversation du lot 3a de la fenêtre** (R123, R124 ; PR #498, en prod avec la 1.12.0).
`POST /assistant` prend `attach`, trois au plus (400 au-delà) : ce que la personne joint depuis le compositeur, chaque
élément `{projectId, issueId?}` (entiers positifs) ; une issue (avec son projet) se lit comme avant un résumé, un projet
(sans issue) montre son tableau comme l'écran, avec les droits de la personne ; une issue sans projet est ignorée. Une
réponse porte `answer.read`, ce que TaskForce a donné à lire au modèle, compté : `issues` (`key`, `comments` donnés),
`boards` (`project`, la clé du projet ; `issues` montrées ; `open`, l'issue ouverte ou null), `tools` (`name`, `calls`
réussis des outils qui lisent), `notes` (les notes du Brain OS servies) ; null pour un repli. Le détail d'une
conversation (`GET /ai/conversations/{id}`) rend `read` pour chaque réponse gardée (V120 `ai_message.reading`, null
avant). Un commentaire et une ligne d'activité d'une issue portent `model`, le modèle qui faisait parler l'agent de `via`
(« qwen3:8b » quand `via` vaut `Cortex`), null sinon (V119). Nouvelle lecture : `GET /api/workspaces/{slug}/issues/search`
(`IssueSearchController`), `q` (la clé entière ou en partie : « OPS-35 », « ops 35 », « OPS-3 », « OPS » ; ou des mots du
titre, jokers échappés ; coupé à 100 caractères) et `limit` (8 par défaut, 20 au plus) : `ApiResponse<List<IssueHitResponse>>`,
`{id, projectId, key, title, status, statusCategory}`, les issues non archivées des projets que la personne voit, la clé
exacte d'abord puis les dernières changées ; sans `q`, les dernières changées. Tout membre de l'espace ; un non-membre est
refusé.

**Les changements d'une mission** (09/11/2026, R139, R140 ; PR #515). Personne connectée, sous `/api/workspaces/{slug}/delivery` :
- `GET /runs/{id}/changes` : `{mode, live, added, removed, more, files, canRevert, canComment, canCorrect, blockedReason, correction}` ; `mode` vaut `repo`, `scratch`, ou null sans relevé. Chaque fichier : `{path, status, added, removed, binary, truncated, withheld, revision, reverting, error, updatedAt}`, sans son texte. Projet visible.
- `GET /runs/{id}/changes/file?path=` : `{path, format, body, binary, truncated, withheld, revision}` ; `format` vaut `diff` (blocs `@@`) ou `text` (dossier jetable).
- `POST /runs/{id}/changes/revert` `{path}` : remet un fichier comme avant la mission, sur sa branche ; le runner le fait, la liste dit quand. Personne qui a délégué, mission finie non tranchée, sinon 400 ou 403 avec la raison.
- `POST /runs/{id}/follow-up` `{comments: [{path, line, side: new|old, text}]}` (50 au plus) : rend la mission qui repart sur la même branche et la même pull request ; `DeliveryRunResponse.followUpOf` la relie à la précédente, dont `outcome` vaut `FOLLOWED_UP`.
- `POST /runs/{id}/correction` `{text}` (2000 caractères au plus) : ce que l'agent lit à sa prochaine étape, tant qu'il travaille.

Runner, sous `/api/delivery/runner` : `POST /runs/{id}/changes` (`RunnerChangesRequest` : `{mode, base, files, more, added, removed, final}`, un run tenu par ce runner) ; `POST /commands` (rend ses ordres, une fois chacun) ; `POST /commands/{id}/result` (`{ok, message, gone, commit, commits, pushed, trace, changes}`). La tâche réclamée porte `followUp` `{parentRunId, worktreeRun, branch, base, sessionId, pullRequestUrl, comments}` sur une reprise ; `POST /runs/{id}/result` prend `agentSession`. `DeliveryRunResponse.tests` porte `stale` quand un fichier a été remis après les tests.

**Le contexte selon le modèle** (08/11/2026, TF-J1-13) : dans la réponse de `POST /assistant`, `answer.usage.contextWindow` dit la fenêtre de la requête pour tout fournisseur dont on la connaît, et `answer.usage.contextEstimated` (booléen) dit que c'est la valeur des réglages (`AI_DEFAULT_CONTEXT`), le fournisseur ne disant rien. `answer.read.context` (`{summarized, leftOut, toolResults}`, null quand rien n'a dû changer) dit ce que TaskForce a fait pour que la requête tienne ; gardé avec le message (`reading`, V120). Une demande trop grande pour le modèle, même sans historique, reçoit la réponse de TaskForce (`mode: "fallback"`, bloc `> [!taskforce] TaskForce · models`, aucun modèle appelé) et, si un modèle servi la tient, `escalation`. Nouvelle route : `POST /api/workspaces/{slug}/ai/conversations/{id}/compact` (`AiConversationController`, la conversation de la personne) : condense maintenant tout sauf le dernier échange, même sous le seuil, avec le modèle qu'elle a choisi, et rend `{summarized}` (0 sans rien à condenser) ; 400 si le résumé échoue (rien n'a changé), 409 et 429 comme une réponse de Cortex. Une ligne reste dans la conversation (`mode: "compact"`, `read.context.summarized`), que le modèle ne lit jamais.

**La barre de saisie, comme on la connaît** (09/11/2026, TF-J1-14, R134 et R135) : `POST /assistant` prend `turn` (64 caractères au plus : le nom que le client donne au tour, pour l'arrêter), `project` (`{id}`, un entier positif ou null pour « No project » ; absent, la conversation garde le sien) et `files` (cinq au plus, 400 au-delà : `{name, text}`, 255 caractères et 262 144 caractères au plus, du texte lu dans le navigateur). La réponse porte `projectId`, le projet de la conversation après ce tour, et `answer.read.files` (`{name}`). Un tour arrêté a le mode `stopped`. `POST /assistant/stop`, corps `{turn}` (requis) : arrête le tour de cette personne (l'appel au modèle en cours est coupé, le suivant ne part pas), attend quelques secondes qu'il se soit gardé, et rend son `ChatTurnResponse` ; `data` null quand il n'a pas encore commencé (il naîtra arrêté), qu'il est déjà fini, ou qu'il finit encore. `PUT /ai/conversations/{id}/project`, corps `{projectId}` (positif, ou null pour aucun) : le projet où la conversation travaille ; 404 pour un projet d'un autre espace ; rend le `ConversationSummary`. Le détail d'une conversation (`GET /ai/conversations/{id}`) rend `projectId`, et pour chaque message `files` (`{name}`). `create_issue`, côté modèle, n'exige plus `project` : dans la réponse de `POST /assistant`, un geste qui en demande un et n'en trouve ni dans la demande ni dans la conversation rend une carte (`status: question`, `questions[0].field: project`, les projets en choix).

**La conversation dit ce qu'elle fait** (09/11/2026, TF-J1-15, PR #512) : `POST /assistant` prend un `message` de 400 000 caractères au plus (au-delà, 400 et `validationErrors.message[0]` dit la limite et quoi faire). Une demande trop grande pour la fenêtre du modèle répond `answer.mode = "not_sent"` ; ses deux messages gardent ce `mode` dans `GET /ai/conversations/{id}`. Dans `answer.read`, gardé avec la réponse : `notesRead` (`[{id, title}]`), `acts` (`[{name, status, key}]`, les gestes de la réponse), `workedMs`, `record`. `answer.record` n'est plus nul pour une réponse sans outil d'un modèle : toute réponse d'un modèle a son dossier. Pendant une réponse, `/topic/cortex.{userId}` (STOMP, la personne seule s'y abonne) reçoit `{conversationId, step, tool}`, `step` valant `notes`, `thinking`, `condensing`, `writing` ou `tool`. `POST /ai/conversations/{id}/compact` rend `{summarized, summary, historyTokens, contextTokens, contextWindow, contextEstimated}` ; le message de sa ligne (`mode: "compact"`) garde le résumé. Banque : `POST /evals/cases/good` (`{record}`) garde ce qui a été observé ; `POST /evals/cases/bad` (`{record, expected}`, 500 caractères) garde une phrase, le cas attend ses critères ; `PUT /evals/cases/{caseId}/criteria` (`{title?, criteria}`) les écrit une fois, datés à ce moment-là, 400 sinon. `CaseSummary` gagne `expected` et `waiting` ; un cas de l'histoire gagne `expected`, `waiting` et, s'il attend, `record` ; `EvalCriteria` gagne `expected`.

**MAJ 08/11/2026 : ce qui attend vraiment la personne, et les cas ratés d'un modèle** (R128, R130 ; PR #503, en prod avec la 1.13.0).
Nouvelle lecture : `GET /api/workspaces/{slug}/delivery/approvals/open` (`DeliveryController`) :
`ApiResponse<List<DeliveryOpenApprovalResponse>>`, `{runId, issueId, issueKey, issueTitle, projectId, requests}`, une
ligne par mission, celle qui attend depuis le plus longtemps d'abord : les demandes de validation encore ouvertes de la
personne connectée (qui a délégué), pas échues, sur une mission en cours dont le runner donne signe de vie, dans les
projets qu'elle voit ; tout membre de l'espace, un non-membre est refusé. `GET /ai/models` : chaque ligne porte
`failedCases`, les clés des cas ratés à leur dernière note, dans l'ordre de la suite.

**Les besoins des gestes, et créer un projet dans le MCP** (R115). Chaque geste déclare ce qu'il exige (l'issue, le
texte d'un commentaire, le nom d'un projet) ; ce qui manque sans défaut sûr ou ne se résout pas rend, à un client MCP,
une erreur d'outil qui dit la question et ses choix (« Which column should TF-12 move to? ... Choices: Backlog, In
Progress. »). Un `statusId` inconnu reste une erreur ordinaire. Le serveur passe à 17 outils :

| Outil | Arguments | Action jugée | Pour Cortex |
| --- | --- | --- | --- |
| `create_project` | `name` (les mots de la personne), `stack` (Next.js, Spring...), `description`, `identifier` (sinon tiré du nom ; la forme de `POST /projects`, de 2 à 10 majuscules, chiffres et tirets, commençant par une majuscule ou un chiffre : une autre est refusée, et le refus dit la forme attendue, #598), `repository` (« new », « none », ou `owner/name`), `repositoryVisibility` (« private », « public ») | `project.create` | fait d'emblée, avec Undo ; demande le nom puis le dépôt d'un projet de code |

Un projet de code sans dépôt dit demande où vit son code : un nouveau dépôt privé (le défaut) ou public, un dépôt
récent du compte connecté, ou aucun ; un nouveau dépôt n'est proposé que là où TaskForce le crée (GitHub connecté à
l'espace). Il rend `{summary, project: {id, key, name, repository?}}`. Dans une session déléguée, il n'est jamais
proposé.


**La banque d'évaluations de Cortex** (29/10/2026, R61) : sous `/api/workspaces/{slug}/evals`.

- `GET` : l'interrupteur, `canManage` (propriétaire ou admin), les cas actifs, les dix derniers rejeux.
- `POST /cases/draft`, corps `{record}` : le brouillon d'un cas tiré du dossier d'une réponse de la personne (la
  question, sa date, les notes servies, les appels, les critères proposés). 404 si le dossier n'est pas le sien.
- `POST /cases`, corps `{record, title, criteria}` : le serveur refait le contenu figé depuis le dossier, jamais
  depuis le client, et date les critères. `criteria` = `{tool, args, effect, forbid, contains, notContains}` ;
  `tool` vaut `none` pour aucun outil, une valeur vide n'est pas vérifiée.
- `DELETE /cases/{caseId}` : archive le cas (la personne qui l'a ajouté, ou un propriétaire ou un admin ; 403 sinon).
- `POST /runs`, corps `{model}` : ouvre un rejeu ; un nom vide rejoue sur le modèle par défaut.
- `POST /runs/{runId}/cases/{caseId}` : rejoue et note un cas, une seule fois ; le quota (409) et le frein de débit
  (429) de l'IA valent comme pour une réponse.
- `GET /runs/{runId}` : le rejeu et la note de chaque cas, critère par critère.
- `GET /history` (08/11/2026, R125, volet « Progress ») : `runs`, les cent derniers rejeux du plus ancien au plus
  récent (`model` demandé, `answeredBy` lu dans la première note d'un rejeu `default`, `startedAt`, `finishedAt`,
  `total`, `graded`, `passed`) ; `cases`, les cas actifs du plus récent au plus ancien (`question`, `askedOn`,
  `addedAt`, `mine`, `origin` : `kind` vaut `incident` quand le dossier de la réponse garde l'incident de confiance
  d'E17, avec `said` et `shown`, `answer` pour une réponse, `unknown` sans dossier ; `grades`, la note du cas à chaque
  rejeu, dans l'ordre des rejeux). Tout membre de l'espace.
- `PUT /settings`, corps `{enabled}` : propriétaire ou admin. Coupée, la banque ne prend plus de cas ; les siens
  restent rejouables.

Une règle métier refusée (banque coupée, critère invalide, cas écrit après le départ du rejeu, 200 cas actifs)
répond 400.

**Ce que sait faire chaque modèle** (04/11/2026, R113, TF-J1-4) : sous `/api/workspaces/{slug}/ai/models`, pour tout membre.

- `GET` : la table de l'instance : `provider` (`OLLAMA`, `OPENAI`, `ANTHROPIC`, ou null sans IA ; jamais une adresse
  ni une clé), `instanceModel`, `choice` (le modèle de Cortex choisi par la personne), `current`, `suiteVersion`, les
  `capabilities` et les `cases` de la suite, une ligne par modèle de conversation servi (`scores` : `passed`, `measured`,
  `total`, `capable`, `heldWords` pour le contexte, `measuredAt` ; depuis le 08/11/2026, `card`, ce que dit la fiche
  du modèle chez Ollama : `parameters`, `contextWindow`, `tools`, null ailleurs, une description et jamais une note,
  R125), `proposals` (le premier capable de chaque capacité) et `proposed` (le premier capable de tout). La table vaut
  pour l'instance, pas pour l'espace.
- `POST /runs`, corps `{model}` : ouvre une mesure d'un modèle servi (400 sinon, avec la liste des modèles servis).
- `POST /runs/{runId}/cases/{caseKey}` : rejoue et note un cas, une seule fois ; le quota (409) et le frein de débit
  (429) de l'IA valent comme pour une réponse ; `promptTokens` dit la taille du prompt.
- `PUT /choice`, corps `{model}` : le modèle de Cortex pour la personne ; null revient à celui de l'instance.

**Le web et les sources** (06/12/2026, ADR-032, étape 1, PR [#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570)) : `WorkspaceSourcesController` ci-dessus. Ce qui change ailleurs : `POST /api/delivery/runner/claim` rend `sources`, toujours là, vide s'il n'y en a pas : les adresses du web écrites dans la tâche (titre, description, commentaires d'une reprise ; `from: task`, vingt au plus) puis les sources de l'espace (`from: workspace`) ; leur présence dit au runner que le serveur garde ce que l'agent lit. Il rend aussi `importedFrom`, l'outil de l'entreprise d'où vient une issue importée, ou null : sa mission commence `untrusted`, et son titre et sa description ne donnent pas de sources (R159, B2). Le `followUp` d'une reprise porte `outside` : `session` quand elle reprend la conversation de la mission d'avant, `web` quand une mission de sa chaîne a lu le web, `command` quand une commande de sa chaîne sortie de la copie a rapporté un résultat (#616) ; une reprise qui porte l'un ou l'autre commence `untrusted`, et son dossier le dit (`mission.started.outside`, R159, second tour, B3). La réponse de `POST /claim` dit `keepsCommandOutputs` : le serveur garde le résultat d'une commande sortie de la copie, et le runner compte ce qu'elle rapporte quand l'agent le reçoit ; face à un serveur qui ne le dit pas, il la compte dès qu'elle part (#616). La note `agent` de `POST /api/delivery/runner/runs/{id}/events` porte `agent.outsideRule`, la version de la règle par laquelle le runner compte ce que les outils de l'agent rapportent (1 à 1000, facultatif) : le serveur la garde dans la chaîne, et le vérificateur ne présume une action sortie que dans un dossier qui la porte (#616). `POST /api/delivery/runner/runs/{id}/events` accepte la sorte `read` et son objet `read` : une lecture du web à son résultat (ce qui est parti, entier ; `source` ; ce que Claude Code dit du résultat ; l'empreinte de ce que l'agent a reçu), gardée au seul dossier comme une décision. Le paquet de règles porte `floor: 2` ; l'export du dossier d'une mission jugée au socle 2 est au format `taskforce-evidence/2`, et son sceau le nomme. Après la fusion (PR [#595](https://github.com/taskforce-project/taskforce-fullstack/pull/595)) : la réclamation rend aussi `writtenByAgent`, vrai quand un agent a écrit le texte de la tâche par TaskForce (le serveur MCP, ou la session déléguée d'une mission ; `issues.written_by_agent`, V140) : comme pour `importedFrom`, la mission commence `untrusted`, et son titre et sa description ne donnent pas de sources ; le dossier le dit avec la demande (`mission.started.request.writtenByAgent`). Elle rend aussi `commentByAgent`, vrai quand un agent a écrit l'un des commentaires de la tâche par TaskForce (`issue_comments.written_by_agent`, V140) : la mission lit le fil avec la tâche, elle commence `untrusted` de même, et le dossier le dit avec la demande (`mission.started.request.commentByAgent`). Un runner d'avant ignore ces champs.

**Les règles de l'entreprise par couches** (12/11/2026, R157, TF-J2-4, PR #522) : `RulesController` ci-dessus. Ce qui change ailleurs : `POST /api/delivery/runner/runs/{id}/approvals` prend `facts` (les faits que le runner a jugés, un jeu par morceau de l'appel), que le serveur rejuge pour savoir qui peut accorder, et une demande que son moteur refuse revient `DENIED` aussitôt ; une demande de `GET /delivery/runs/{id}/activity` porte `waitingFor` (les personnes désignées, une liste par règle : un nom, ou `role:admin`, `role:owner`, `project-lead`), `signatures`, `separate` et `signedBy`, et `canDecide` vaut pour les personnes désignées ; `GET /delivery/approvals/open` compte aussi ce qu'une personne désignée peut signer. Le paquet `rules` d'une tâche porte `layers`, et ses règles `layer`, `text`, `require`, `when.actor`, `when.over` (contrat `taskforce-rules/1`, `contracts/rules`). Le serveur MCP juge chaque geste d'un agent avec ces règles.

**Le banc des modèles** (08/11/2026, R131, TF-J1-11) : sous `/api/workspaces/{slug}/ai/benchmark`, pour tout membre ; les résultats valent pour l'espace.

- `GET` : la matrice : `provider`, `current`, `suiteVersion`, `cases`, `tasks` (`key`, `label`, `description`, `cases`, `trial`), une ligne par modèle de conversation servi, le modèle en service d'abord, puis l'ordre d'installation (`lastRunAt`, `estimateSeconds`, `cells` : `task`, `verdict` = `give_it`, `with_review`, `not_yet`, `too_slow` ou null, `passed`, `measured`, `total`, `judge` = `you`, `member` ou null, `tooSlow` ; `facts` : `family`, `parameters`, `diskBytes`, `contextWindow`, `tools`, `chat`, `memoryBytes`, `gpuBytes`, `loadProblem` = `too_slow`, `failed` ou null). Une dernière colonne de clé `bank` (« Your tests ») quand l'espace a des cas dans sa banque.
- `GET /detail?model=` : par tâche et par cas, `resultId` (null tant qu'il n'est pas passé), `title`, `passed`, `gradedPassed`, `personPassed`, `judge`, `checks`, `calls`, `answer` (6 000 caractères au plus), `durationMs`, `at` ; et `trials`, les essais tranchés de la personne qui lit où ce modèle a répondu.
- `POST /runs`, corps `{model}` : ouvre un passage d'un modèle servi qui sait converser (400 sinon) ; `cases` dit les cas à jouer.
- `POST /runs/{runId}/load` : charge le modèle avant que rien ne soit chronométré ; 200 dans tous les cas : `status` = `loaded`, `too_slow`, `failed` ou `unreachable` (`message` dit alors quoi faire), `loadMs`, `memoryBytes`, `gpuBytes` (R142).
- `POST /stop` : coupe l'appel au modèle en cours de la personne ; l'appel coupé répond 400, sans note.
- `GET /history` : les passages de l'espace, le plus récent d'abord, sans ceux qui n'ont rien noté (`runId`, `model`, `startedAt`, `total`, `measured`, `passed`, `tooSlow`).
- `POST /runs/{runId}/cases/{caseKey}` : joue et note un cas, une seule fois, dans un budget de cinq minutes ; un dépassement rend 200 et `tooSlow: true` ; le quota (409) et le frein de débit (429) de l'IA valent comme pour une réponse ; un modèle qui cesse de répondre rend 400, sans note.
- `PUT /results/{resultId}/verdict`, corps `{passed}` : `true`, `false`, ou `null` pour rendre la note au code ; rend le détail du modèle.
- `POST /trials`, corps `{projectId, issueId, task, models}` (`summarize`, `triage`, `plan` ou `write` ; un à trois modèles servis qui savent converser ; une issue que la personne lit, 404 sinon) : `trialId`, `issueKey`, `letters`, jamais un nom de modèle. Avec un seul modèle, l'essai se referme à sa réponse.
- `POST /trials/{trialId}/letters/{letter}` : fait répondre le modèle de cette lettre, sans outil, rien d'écrit sur l'issue : `answer`, `durationMs`, `tooSlow`, pas de modèle. Un essai n'existe que pour la personne qui l'a lancé (404 pour toute autre).
- `POST /trials/{trialId}/choice`, corps `{letter}` (null : aucune) : une seule fois ; rend `chosenLetter`, `chosenModel` et les réponses avec leurs modèles.

`POST /assistant` prend `model` : le modèle vers lequel la personne envoie la demande, d'un clic sur la proposition de
TaskForce (R118 ; un modèle servi, sinon 400). La réponse porte `escalation` (`capability`, `from`, `to`, `text`) quand
la banque dit que le modèle de Cortex échoue à ce genre de demande et qu'un autre fait mieux, et `sentTo` après un tel
clic. `GET /delivery/providers` dit `trial` pour l'agent à l'essai de R51 (`taskforce-agent`), absent de la liste d'un
projet qui a un dépôt ; un commentaire porte `via`, l'agent qui l'a écrit pour son auteur.

**Ce que Cortex peut lire dans un espace** (08/11/2026, R125, volet « Progress ») : `GET
/api/workspaces/{slug}/assistant/sources` (`CortexSourcesController`), pour tout membre. `sources`, dans cet ordre :
`projects`, `issues`, `comments`, `notes`, `documents`, `connectors`, chacune avec `count` et `changedAt` (le
changement le plus récent, null sans aucune). Les droits sont ceux des lectures de Cortex : les projets que la personne
voit et ce qu'ils portent (les issues archivées et leurs commentaires ne comptent pas), les notes du Brain OS qu'elle lit
(`NOTE` pour les notes, les autres types pour les documents), les intégrations natives et les serveurs MCP de l'espace.
Des contenus, jamais l'activité de l'agent (R57).

**Cycles / Pages / Teams — alignés ✅** (vérifié 28/08/2026) — `CycleController` (`CycleController.java:33`),
`PageController` (`PageController.java:39`) et `TeamController` (`TeamController.java:33`) portent tous
`@RequestMapping("/api/workspaces/…")`. L'ancien défaut de préfixe est corrigé.
> ⚠️ Note (28/08/2026) : **Chat et Discussions retirés du produit** — ni `ChannelController` ni
> `DiscussionController` n'existent dans le code (grep à blanc). Les entrées correspondantes ont été
> supprimées de ce document et de `Spec_API_OpenAPI.md`.

**Cassé (undefined) ❌** — Messages (`message-service`, `MESSAGE_ROUTES`), Intégrations
(`integration-service`, `INTEGRATION_ROUTES`), Pièces jointes (`attachment-service`, `ATTACHMENT_ROUTES`),
Roadmap (`issue-service.getScheduledIssues`, `ROADMAP_ROUTES`) : constantes importées mais **non déclarées**
dans `api-routes.ts`. Les endpoints back des intégrations/pièces jointes/roadmap **existent** (avec `/api`) ;
pour les messages, le back est en plus mal préfixé (cf. §4.1). Voir §4.2.

**Dégradé ⚠️** — Profil (`profile-service` : chemin OK mais import cassé, §4.3), Refresh auth (§4.4).

Groupes de routes **présents** dans `frontend/lib/config/api-routes.ts` : `AUTH`, `USER`,
`WORKSPACE`, `PROJECT`, `ISSUE`, `CYCLE`, `ANALYTICS`, `NOTIFICATION`, `PROFILE`, `PAGE`, `TEAM`,
`DISCUSSION`. **Absents** (importés mais jamais déclarés) : `MESSAGE_ROUTES`, `INTEGRATION_ROUTES`,
`ATTACHMENT_ROUTES`, `ROADMAP_ROUTES`.

## 4. Incohérences détectées

### 4.1 — Préfixe `/api` : résolu (au 28/08/2026)

**Plus d'écart.** Tous les contrôleurs existants déclarent `/api` dans leur `@RequestMapping`
(règle d'or n°1). Les 3 contrôleurs autrefois signalés sont corrigés — `CycleController.java:33`,
`TeamController.java:33`, `PageController.java:39` — et les 2 autres (`DiscussionController`,
`ChannelController`) n'existent plus dans le code. L'ancien risque 404 (PC-001) est clos.

### 4.2 — Constantes de routes front absentes → erreur runtime (HAUTE)

`message-service.ts`, `integration-service.ts`, `attachment-service.ts` et
`issue-service.ts::getScheduledIssues` importent des constantes absentes de `api-routes.ts`. Tout appel
lève `Cannot read properties of undefined`. → [PC-002](../09-audits/Problemes_Connus.md).

### 4.3 — Import cassé dans `profile-service.ts` (MOYENNE)

Ligne 1 : `import apiClient from "./api-client";` — le module `./api-client` n'existe pas ; le vrai
client est l'export **nommé** `apiClient` de `./client`. `getProfile()` échoue au runtime. → [PC-003](../09-audits/Problemes_Connus.md).

### 4.4 — Refresh auth : implémenté, refresh token en cookie HttpOnly (au 28/08/2026)

Le backend implémente `POST /api/auth/refresh-token` (`AuthController.java:281-310`) : il lit le
refresh token depuis le cookie `tf_refresh` (repli sur le corps pour les sessions d'avant migration),
renvoie **401** si le token est vide/absent, et re-pose le cookie à chaque succès. Le `login`
(`AuthController.java:218-227`) renvoie l'`accessToken` en corps et met le refresh token en cookie
`HttpOnly; Secure; SameSite=Lax; Path=/api/auth` (`RefreshTokenCookie.java:59-65`) — plus jamais dans
le corps JSON. Le `logout` purge le cookie ; le callback OAuth (`OAuthLoginController.java:105-112`)
pose le même cookie. Détail des contrats : `Spec_API_OpenAPI.md` §2.1–2.2.
> ▶ Reste côté front : vérifier que `AUTH_ROUTES.REFRESH_TOKEN` pointe sur `/api/auth/refresh-token`.

## 5. Procédure pour câbler un nouvel endpoint

<div class="highlight-box">

1. Déclarer le chemin du contrôleur **avec `/api`** (`@RequestMapping`).
2. Ajouter la constante dans `frontend/lib/config/api-routes.ts`.
3. La consommer dans le service `lib/api/*-service.ts`.
4. Lire `response.data.data` (enveloppe `ApiResponse<T>`).
5. Mettre à jour [ce document](./API.md) et le [hub](../../Brain_OS.md).

</div>

---

> **Note Brain OS** — Vérifié dans le code au 08/06/2026 (branche `feat/dashboard`), puis
> ré-audité contrôleur par contrôleur le 28/08/2026 (préfixe `/api` généralisé, Chat/Discussions
> retirés, flux refresh en cookie HttpOnly).

**Dernière mise à jour :** 18/10/2026  
**Version :** 1.0  
**Projet :** Taskforce — Metz Numeric School 2025-2026
