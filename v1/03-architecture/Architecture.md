---
type: documentation-technique
statut: draft
version: 1.0
date: "08/06/2026"
auteur: Pierre MICHEL
tags: [technique, architecture, backend, frontend, infrastructure]
---
<!--
Logo établissement : assets/images/logo_metz_numeric_school.svg
Logo projet        : assets/images/logo_taskforce.png
-->

# Architecture Globale

**Version :** 1.0  
**Date :** 08/06/2026  
**Auteur(s) :** Pierre MICHEL

[![Type: Documentation Technique](https://img.shields.io/badge/Type-Documentation%20Technique-blue?style=for-the-badge)]() [![Statut: Draft](https://img.shields.io/badge/Statut-Draft-yellow?style=for-the-badge)]() [![Source vérifiée: code](https://img.shields.io/badge/Source-code%20v%C3%A9rifi%C3%A9-brightgreen?style=for-the-badge)]()

## Liens rapides

- [🧠 Brain OS — Hub](../../Brain_OS.md)
- [Contrats API](../05-api/API.md)
- [Cartographie des modules](./Modules.md)
- [Dette technique](../09-audits/Dette_Technique.md)
- [Problèmes connus](../09-audits/Problemes_Connus.md)

**Tags :** `#technique` `#architecture` `#backend` `#frontend` `#infrastructure`

## Table des matières

1. [Vue d'ensemble](#1-vue-densemble)
2. [Topologie globale](#2-topologie-globale)
3. [Frontend](#3-frontend)
4. [Backend](#4-backend)
5. [Infrastructure & déploiement](#5-infrastructure--déploiement)
6. [Modèle de données](#6-modèle-de-données)
7. [Sécurité & authentification](#7-sécurité--authentification)

---

## 1. Vue d'ensemble

<p class="lead">
Taskforce est un SaaS de gestion de projet multi-tenant (de la famille de Linear/Jira) organisé en
workspaces → projets → issues/cycles, enrichi de chat, discussions, pages wiki, analytics, assistance
IA, facturation et intégrations externes. Le dépôt est un monorepo regroupant quatre applications
déployables et leur infrastructure de support.
</p>

| Couche | Stack | Emplacement | Port (dev) |
| ------ | ----- | ----------- | ---------- |
| Landing | Astro 5.x | `landing-page/` | 18081→4321 |
| Frontend (app) | Next.js 16.1 · React 19.2 · TS 5 · Tailwind 4 | `frontend/` | 3000 |
| Backend API | Spring Boot 4.0 · Java 21 · Maven | `backend/tf-api/` | 8080 (debug 5005) |
| Passerelle de modèles | Java, dans le backend : Ollama, API compatible OpenAI, API d'Anthropic (cf. §5) | `backend/tf-api/` (`core/service/ai`) | dans 8080 |
| Base de données | PostgreSQL 18 + `pgvector` | conteneur | 5432 |
| Identité | Keycloak (26 prod / build custom dev) | `keycloak/` | 8180→8080 |
| Stockage objet | MinIO (S3) | conteneur | 9000 / 9001 |
| Broker messages | RabbitMQ 4 + relais STOMP | conteneur | 5672 / 15672 / 61613 |
| Reverse proxy | Nginx (prod uniquement) | `nginx/` | 80 / 443 |

## 2. Topologie globale

```
                                  ┌──────────────┐
                          OIDC    │   Keycloak   │  (identité, émetteur JWT)
                       ┌─────────▶│   :8180      │
                       │          └──────────────┘
┌──────────┐  HTTPS    │   ┌───────────────────────────┐  JDBC   ┌────────────────────┐
│ Browser  │──────────▶├──▶│  Frontend (Next.js :3000) │         │ PostgreSQL 18      │
│          │           │   │  Axios · Zustand · STOMP   │         │ + pgvector :5432   │
│          │ WS/STOMP  │   └─────────────┬─────────────┘         └─────────▲──────────┘
└──────────┘           │                 │ REST  /api/**                   │
                       │                 ▼                                 │
                       │   ┌───────────────────────────┐  JDBC            │
                       │   │  Backend (Spring Boot)     │──────────────────┘
                       │   │  :8080  /api/**            │
                       │   │  core + modules + shared   │
                       │   └──┬───┬───┬───┬───┬─────────┘
        STOMP 61613 ───┘      │   │   │   │   └──▶ SMTP / Mailtrap (OTP, mails)
        ┌──────────────┐      │   │   │   └──────▶ MinIO :9000 (avatars, pièces jointes)
        │ RabbitMQ     │◀─────┘   │   └──────────▶ passerelle de modèles → Ollama, API compatible OpenAI ou Anthropic
        │ relais STOMP │          └──────────────▶ Stripe · GitHub/Slack OAuth
        └──────────────┘
```

<blockquote class="important">
<strong>Temps réel :</strong> le backend relaie le protocole STOMP via RabbitMQ (<code>/topic/*</code>,
<code>/queue/*</code>, <code>/user/*</code>), avec repli sur un <code>SimpleBroker</code> en mémoire si
RabbitMQ est indisponible. Le frontend se connecte via <code>@stomp/stompjs</code> (repli SockJS sur
<code>/ws-sockjs</code>).
</blockquote>

## 3. Frontend

Application **Next.js App Router** (`frontend/app/`), organisée en groupes de routes :
le produit authentifié sous `(protected)/[workspace]/…` (scopé par slug de workspace), l'authentification
sous `auth/…` (inscription en 3 étapes : infos → plan → vérification OTP), les retours de paiement Stripe
sous `payment/{success,cancel}`, et un proxy avatar via `app/api/avatar/route.ts`.

Les couches, du haut vers le bas : les **pages** (`app/**/page.tsx`), les **composants**
(`components/`, dont `ui/` pour les primitives shadcn/Radix et des dossiers métier comme `messages/`,
`pricing/`, `smart-assign/`, `inbox/`), l'**état** via des stores **Zustand** (`lib/store/*.ts`, un par
domaine), les **services API** typés (`lib/api/*-service.ts`), le **client HTTP** Axios
(`lib/api/client.ts`) et le **registre de routes** (`lib/config/api-routes.ts`).

Le flux nominal : page → action de store → fonction de service → client Axios → `/api/**` → réponse →
store → re-render. Les mises à jour temps réel arrivent via `lib/hooks/use-stomp.ts` qui mute le store.

<div class="highlight-box">

**Client HTTP (`lib/api/client.ts`)** — base SSR `http://backend:8080`, base CSR `http://localhost:8080`
(variables `NEXT_PUBLIC_API_URL[_SSR]`), injection du bearer JWT, séquence `401 → refresh → retry`, et
mapping des erreurs en toasts. Le registre `api-routes.ts` est **incomplet** : quatre groupes de routes
manquent (cf. [Contrats API](../05-api/API.md)).

</div>

## 4. Backend

Spring Boot en couches, orienté modules. Racine de package `com.taskforce.tf_api`.

```
com.taskforce.tf_api
├── core/          # domaine principal (auth, workspace, project, issue, cycle, team, analytics…)
│   ├── api/         contrôleurs REST (18)
│   ├── service/     logique métier (~25 services)
│   ├── repository/  repositories Spring Data JPA
│   ├── model/       entités JPA (~35)
│   ├── dto/         request/ + response/
│   └── enums/       (19 enums)
├── modules/       # features bornées (api/domain/service/repository/dto propres)
│   ├── ged/         gestion documentaire (pièces jointes + MinIO + service avatars)
│   └── licensing/   licences d'équipe : les équipes (V138), la licence signée en ligne, ouverte sans réseau dans l'app
└── shared/        # transverse (AUCUNE logique métier)
    ├── config/      Cache, Cors, Jpa, Keycloak, Mail, Minio, OAuth2, OpenApi, Otp,
    │                RateLimit, RedisRateLimit, WebSocket, StompAuthInterceptor
    ├── security/    SecurityConfig, JwtDecoderConfig, JwtIdentityResolver
    ├── audit/       AuditableEntity
    ├── dto/         ApiResponse<T>, ErrorResponse, PageResponse<T>
    └── exception/   GlobalExceptionHandler, BusinessException, ResourceNotFoundException…
```

<blockquote class="important">
<strong>Règle de dépendance</strong> (cf. <code>backend/tf-api/ARCHITECTURE.md</code>) :
<code>shared ← core ← modules</code>. Les modules peuvent dépendre de core/shared ; core dépend de
shared ; <strong>jamais l'inverse</strong>.
</blockquote>

Cycle d'une requête : `SecurityConfig` (deux chaînes : publique + JWT) → contrôleur (`@RequestMapping`)
→ service (autorisation : l'appelant doit être `WorkspaceMember`/`ProjectMember` ; vérifs de rôle via
`WorkspaceRole`/`ProjectRole`) → repository → PostgreSQL. Les erreurs sont normalisées par
`GlobalExceptionHandler`. **Enveloppe de réponse** : `ApiResponse<T>` = `{ success, data, message,
statusCode }` ; le frontend lit systématiquement `response.data.data`.

**Licences d'équipe** (22/12/2026, `modules/licensing`) : sur le service en ligne, `LicenseIssuer` signe à chaque
demande la licence de l'équipe d'un compte pour le poste de sa session (enveloppe DSSE en Ed25519, comme les sceaux
des dossiers ; clé `TF_LICENSE_SIGNING_KEY`, jamais dans le code). Dans l'app desktop, `DesktopLicenseService` l'ouvre
sans réseau avec les clés publiques que l'app porte. Le serveur ne garde que l'équipe (`organizations`,
`organization_members`), pas la licence. Détail : [[Specification_App_Desktop]] §5.11 et [[Auth_Autorisation]] §2.8.

## 5. Infrastructure & déploiement

Le dépôt fournit plusieurs fichiers Compose à la racine : `docker-compose.dev.yml` (stack dev complète :
postgres pgvector, keycloak custom, backend hot-reload, frontend, landing, rabbitmq, minio,
pgadmin), `docker-compose.prod.yml` (postgres 16-alpine, keycloak 23, backend temurin, frontend, nginx),
et `docker-compose.tools.yml` (profils optionnels : observabilité SigNoz et scanners de sécurité
`trivy`/`semgrep`). Le CI/CD repose sur GitHub Actions (`.github/workflows/` : tests par app, release
vers GHCR, gestion sémantique des versions).

<div style="background-color: #f8f9fa; padding: 1rem; border-left: 4px solid #0d6efd; margin: 1rem 0;">
<strong>Passerelle de modèles : dans le backend, en Java (TF-J1-2, 01/11/2026, R92 ; `taskforce-fullstack` #470, ouverte vers `dev`)</strong><br>
Le backend parle lui-même au fournisseur d'IA. <code>ModelGateway</code> (<code>core/service/ai</code>) joint Ollama
par son API compatible OpenAI, toute API compatible OpenAI (Groq, OpenAI, vLLM, LM Studio, le point d'accès d'une
entreprise) et l'API Messages d'Anthropic, outils compris : les messages et les outils y sont traduits depuis et vers
le format OpenAI que parle la boucle d'agent, et les blocs de raisonnement d'une réponse qui appelle des outils
reviennent tels quels au tour suivant. Elle sert la conversation avec outils, les paliers (<code>fast</code>,
<code>standard</code>, <code>deep</code>), les vecteurs (1024 dimensions) et l'état de l'IA
(<code>AiStatusService</code> lit la liste des modèles du fournisseur, gardée 30 s). <code>LlmClient</code>
(<code>AiGatewayClient</code>) et <code>EmbeddingClient</code> gardent leur contrat : leurs appelants n'ont pas
changé.<br><br>
Elle remplace l'<code>ai-service</code> Python, supprimé avec son secret <code>AI_SERVICE_TOKEN</code>, et le relais
d'IA de la coque de l'app desktop, et reprend leur comportement : <code>/no_think</code> pour Qwen3, et sur Ollama
<code>reasoning_effort: "none"</code> ; un bloc <code>&lt;think&gt;</code> retiré de la réponse ; les outils réduits de
moitié sur un refus 400 ou 413, jamais jusqu'à zéro (un refus jusqu'au dernier outil devient
<code>LlmToolsRefusedException</code>) ; le 400 <code>tool_use_failed</code> de Groq redemandé une fois ; un
<code>User-Agent</code> applicatif (Cloudflare devant Groq) ; le délai <code>AI_TIMEOUT</code>.<br><br>
<strong>Réglages.</strong> Sur un serveur, les variables de l'ancien ai-service, passées désormais au service
<code>backend</code> des trois composes : <code>AI_PROVIDER</code> (<code>ollama</code>, <code>openai</code>,
<code>anthropic</code>, <code>groq</code>, <code>none</code> ; vide, le fournisseur se déduit comme avant),
<code>AI_BASE_URL</code>, <code>AI_API_KEY</code>, <code>AI_MODEL</code>, <code>AI_MODEL_FAST</code>,
<code>AI_EMBED_*</code>, <code>AI_TIMEOUT</code>, <code>AI_MAX_TOKENS</code> (Anthropic), et les alias
<code>GROQ_*</code> et <code>OLLAMA_*</code> : un <code>.env.prod</code> en place n'a rien à changer. Sans
<code>AI_PROVIDER</code>, les défauts de l'ai-service (<code>qwen3:8b</code>, <code>bge-m3</code>, le nom que portent
les vecteurs déjà calculés) ; avec, un modèle vide est choisi parmi ceux que le fournisseur annonce. Dans l'app desktop,
la coque traduit le choix de la personne en ces variables au lancement du backend, puis l'envoie à
<code>PUT /api/desktop/ai</code> (avec le secret de la coque, que la fenêtre ne connaît pas) quand il change : la
passerelle s'en sert dès l'appel suivant, sans redémarrage. La clé d'API reste dans la mémoire du backend, jamais en
base ni dans un fichier.<br><br>
<em>Historique.</em> Cet encadré a été corrigé le 23/07/2026 : il décrivait l'ai-service comme un stub dont le backend
ne dépendait pas. Groq, retiré le 16/07, est revenu en production web par l'ai-service. Les questions posées à Cortex
partent chez le fournisseur choisi : la séance n°14 du Conseil l'a relevé (R82).
</div>

<div style="background-color: #f8f9fa; padding: 1rem; border-left: 4px solid #0d6efd; margin: 1rem 0;">
<strong>Le dossier signé d'une mission, son témoin et le vérificateur partagé (TF-J2-7, du 25/11 au 03/12/2026 ;
`taskforce-fullstack` #551, #552 et #555, dans `dev`, pas encore en production)</strong><br>
Quatre pièces, et un flux. <strong>Le dossier</strong> : le runner envoie les événements de la mission, numérotés ; le
backend les chaîne à la réception (<code>MissionEvidenceService</code>) et les garde dans des tables qui survivent à
l'issue (V135, voir §6). <strong>Le sceau</strong> : à la fin de la mission, puis après chaque geste qui suit, le backend
signe la tête de la chaîne (<code>EvidenceSigner</code> : Ed25519, une enveloppe DSSE d'un énoncé in-toto), avec une clé
qui vient de son environnement (<code>DELIVERY_EVIDENCE_SIGNING_KEY</code>) et qu'aucune route ne sert. <strong>Le
témoin</strong> : un passage du backend, sur un fil à lui (<code>MissionWitness</code>), écrit cette tête dans un
commentaire de la pull request de la mission, par l'API de GitHub et le compte que l'équipe a connecté ; il reprend
pendant sept jours un témoin que GitHub a empêché. <strong>Le vérificateur partagé</strong> : un seul code
(<code>taskforce-runner/src/harness/verifier</code>), que le runner sert en ligne de commande (<code>npm run verify</code>)
et que l'app reçoit en copie (<code>frontend/lib/evidence</code>, par <code>npm run share:app</code>) pour sa page de
vérification.<br><br>
<strong>Le flux de la vérification.</strong> Le lecteur ouvre la page de vérification (dans l'app, ou par le lien du
témoin, <code>/verify/{id}</code>) ou télécharge le dossier ; le vérificateur recalcule la chaîne, l'en-tête et les
textes, rejuge les décisions avec les règles exportées, et vérifie le sceau ; la consigne dit de comparer la tête et la clé
au commentaire de la pull request, hors de TaskForce. Ce commentaire ancre le dossier : qui ne peut pas poster depuis ce
compte GitHub ne peut pas réécrire ce qui précède sa tête sans que le commentaire montre une autre empreinte. Détail :
[fiche Backend](../02-produit/Backend.md), BE-J2-EVIDENCE.
</div>

Dépendances externes : Keycloak (identité), Stripe (facturation), GitHub & Slack (OAuth
intégrations), MinIO (stockage), RabbitMQ (temps réel), SMTP/Mailtrap (email). GitHub porte aussi le témoin d'un
dossier, un commentaire dans la pull request de la mission (TF-J2-7).

## 6. Modèle de données

Persistance gérée par Hibernate en `ddl-auto=validate` + **migrations Flyway** `V1`→`V135`
(`backend/tf-api/src/main/resources/db/migration/`). Le schéma appartient aux migrations ; les entités
doivent rester synchronisées. Scripts d'init : `01-init-keycloak-db.sql`, `02-init-pgvector.sql`.

```
User 1─N Workspace(owner) ;  Workspace 1─N WorkspaceMember ─ User
Workspace 1─N { Project, Team, Cycle, Discussion, Channel }
Project   1─N { ProjectMember, ProjectLabel, Issue, Cycle, Page, Channel }
Issue     1─N { IssueComment, IssueActivity, IssueRelation, IssueGitHubLink, Attachment }
Issue     N─M ProjectLabel ;  Issue N─M Cycle (via CycleIssue)
Team      1─N TeamMember ─ User ;  Channel 1─N ChatMessage ; Channel N─M ChannelMember ─ User
Integration 1─N { IssueGitHubLink | SlackChannel }
User 1─1 OtpVerification ; User 1─N { Subscription, Notification }
Workspace 1─N MissionDossier 1─N { DeliveryRunEvidence, MissionDossierSeal, MissionDossierText }
Workspace 1─N MissionPerson ─ User
```

Depuis V135 (TF-J2-7), le dossier de preuve d'une mission tient à ses propres tables, qui ne dépendent que de l'espace
et survivent à l'issue, au projet et à la mission : voir le [MLD](./Modele_Donnees_MCD_MLD.md) §4.8 et le
[dictionnaire de données](./Dictionnaire_Donnees.md), régénérés le 03/12/2026.

Chronologie des migrations détaillée dans [Modules §4](./Modules.md). Les 19 énumérations vivent dans
`core/enums/` (plan/abonnement, OTP, rôles, issue, cycle, discussion, chat, intégrations).

## 7. Sécurité & authentification

Modèle **OAuth2 / OIDC via Keycloak**. Le backend est un **resource server** JWT (RS256, validé contre
le JWKS Keycloak). Le frontend ne stocke que l'`accessToken` (localStorage), attaché en
`Authorization: Bearer` ; le **refresh token n'est plus accessible au JavaScript** : il vit dans un
cookie `HttpOnly` `tf_refresh` posé par le backend (`Path=/api/auth`, `SameSite=Lax`, `Secure` en prod),
envoyé automatiquement (`withCredentials`) et jamais renvoyé dans le corps JSON. Refresh automatique
**single-flight** sur 401, avec purge de session et redirection `/auth/login` en cas d'échec (durcissement
OWASP A07, 28/08/2026). En dev, l'auth peut être contournée avec `keycloak.enabled=false`.

`SecurityConfig` définit deux chaînes : **publique** (`/api/auth/**`, `/api/sales/**`, `/api/stripe/**`,
`/api/webhooks/**`, `/api/integrations/*/callback`, `/api/files/**`, `/ws/**`, `/actuator/**`,
`/swagger-ui/**`) et **protégée** (tout le reste → validation JWT). CSRF désactivé, sessions stateless.

<blockquote class="important">
<strong>⚠️ Aucun <code>server.servlet.context-path</code> n'est configuré</strong> (vérifié dans les trois
<code>application*.yml</code>). Un commentaire dans <code>shared/config/CorsConfig.java:65</code> évoque
<code>context-path=/api</code> mais ce n'est <strong>pas</strong> appliqué : chaque contrôleur doit donc
inclure le préfixe <code>/api</code> explicitement — or 5 ne le font pas. Cause racine de
<a href="../09-audits/Problemes_Connus.md">PC-001</a>.
</blockquote>

---

> **Note Brain OS** — Document vérifié dans le code au 08/06/2026 (branche `feat/dashboard`).
> Divergences tracées dans [Dette technique](../09-audits/Dette_Technique.md) et [Problèmes connus](../09-audits/Problemes_Connus.md).

**Dernière mise à jour :** 18/10/2026  
**Version :** 1.0  
**Projet :** Taskforce — Metz Numeric School 2025-2026
