---
id: diagrammes-sequence-uml
title: Diagrammes de séquence (UML) — parcours clés
doc_type: conception
statut: valide
version: 1.1
date: "22/12/2026"
auteur: Pierre MICHEL
tags: [uml, sequence, parcours, auth, otp, stripe, redistribution, rgpd, conception, memoire, rncp]
---

# 🔀 Diagrammes de séquence (UML) — parcours clés

> **But** : décrire les **enchaînements d'appels réels** des parcours critiques, du contrôleur aux
> services et systèmes externes. Chaque flèche correspond à un appel **présent dans le code**
> (`AuthService`, `SmartAssignService`, `RedistributionService`, `GdprService`, `Stripe*`).
> Aucune étape n'est inventée ; les points non implémentés sont notés, pas dessinés.
>
> **Sources** : `core/api/*Controller.java`, `core/service/*Service.java` (backend `tf-api`).

---

## 1. Inscription + code (onboarding)

> **Fait vérifié (22/12/2026)** : le **code reçu par e-mail sert à l'INSCRIPTION** (pas au login). Aucun
> compte n'existe avant le code : `register` n'envoie que le code, et `verify-otp` crée le compte, dans Keycloak
> puis dans TaskForce, avec le mot de passe et le nom que la personne donne avec le code. Pas de forfait à choisir
> (ADR-016). Preuve : `AuthService.register` / `verifyOtpAndCompleteRegistration`, `OtpService`. Détail et
> limites des codes : [[Auth_Autorisation]] §6.

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant AC as AuthController
    participant AS as AuthService
    participant OTP as OtpService
    participant KC as Keycloak
    participant MAIL as EmailService
    participant WS as WorkspaceService

    U->>AC: POST /auth/register (email, pwd, nom, défi anti-robot)
    AC->>AS: register(request)
    AS->>OTP: lockAddress(email), une demande à la fois
    AS->>KC: adresse libre ? (requireFreeAddress)
    AS->>OTP: generateAndSendOtp(email), 5 codes par heure au plus
    OTP->>MAIL: envoi du code (valable 15 min)
    AS-->>U: 200 (otpSent=true, aucun compte créé)

    U->>AC: POST /auth/verify-otp (email, code, pwd, nom)
    AC->>AS: verifyOtpAndCompleteRegistration
    AS->>OTP: verifyOtp(email, code), 5 essais
    OTP-->>AS: code refusé → InvalidCode (400), l'essai reste compté
    AS->>KC: deleteUser(compte remplaçable), s'il y en a un
    AS->>KC: createUser(email, pwd, prénom, nom)
    AS->>AS: userRepository.save(user)
    AS->>WS: createWorkspace(user)
    AS->>MAIL: sendWelcomeEmail
    AS-->>U: 200 (verified=true, PAS de tokens)

    note over U,AS: Auth émise par Keycloak, au login →<br/>le front redirige vers /auth/login (ADR-011).
```

---

## 2. Connexion (login)

> ⚠️ Le login **délègue l'authentification à Keycloak** (`keycloakAuthService.authenticate`), pas à un
> hash local. Auto-provisionnement du `User` en DB si absent de Keycloak. Journalisé (`USER_LOGIN`).

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant AC as AuthController
    participant AS as AuthService
    participant KC as Keycloak
    participant INV as WorkspaceInvitationService
    participant AUD as AuditService

    U->>AC: POST /auth/login (email, pwd)
    AC->>AS: login(request)
    AS->>KC: authenticate(email, pwd) — grant ROPC
    alt échec
        KC-->>AS: exception
        AS-->>U: 401 (identifiants incorrects)
    else succès (mot de passe OK)
        KC-->>AS: access_token (RS256) + refresh_token
        AS->>KC: getUserByEmail → emailVerified ?
        AS->>AS: findOrReserve (compte trouvé, sinon créé sous le verrou de l'adresse)
        alt 2FA (TOTP) activée et code TOTP absent
            AS-->>U: 200 (twoFactorRequired=true, AUCUN token émis)
        else pas de 2FA (ou code TOTP valide)
            AS->>AS: ensureWorkspace (crée l'espace de travail s'il manque)
            AS->>INV: acceptPendingInvitations(user)
            AS->>AUD: record(USER_LOGIN)
            AS-->>AC: AuthResponse (accessToken + refresh_token + profil)
            AC->>AC: withRefreshCookie (détache le refresh_token du corps)
            AC-->>U: 200 (accessToken + profil ; refresh_token en cookie HttpOnly tf_refresh)
        end
    end
```

> **Note (28/08/2026).** Le **refresh token ne circule plus dans le corps JSON** : `AuthController`
> le pose en cookie `HttpOnly tf_refresh` (`withRefreshCookie`). Le rafraîchissement est ensuite
> **single-flight** côté front : sur un 401, `client.ts` appelle `POST /api/auth/refresh-token` **sans
> corps** (le cookie part via `withCredentials`) ; le backend lit `@CookieValue tf_refresh`, délègue la
> rotation à Keycloak, renvoie un nouvel `accessToken` et re-pose le cookie. À l'échec : cookie purgé,
> 401, session vidée côté client et redirection `/auth/login`.

---

## 3. Affectation intelligente (smart-assign) — ⭐ cœur CDC

> Scoring d'un candidat = **compétences** (`member_skill_profiles`, SQL brut) × **charge réelle
> cross-projets** (`IssueWorklog`) × **disponibilité** (`MemberLeave`), affiné par un **modèle de
> langage auto-hébergé**. Preuve : `SmartAssignService.recommend` / `rankForRedistribution`.
>
> **Corrigé le 23/07/2026.** Cette séquence faisait appeler un « LLM Groq » directement depuis
> `SmartAssignService`. Ce n'est plus le chemin réel, et `GroqService` **n'existe plus dans le
> code** : Groq était bloqué sur le réseau de l'école (403) et a été retiré
> (`TF-AI-GROQ-CLEANUP`). Le service parle désormais à l'interface `LlmClient`, dont l'unique
> implémentation `AiGatewayClient` appelle la passerelle Python `ai-service`, elle-même devant un
> modèle Qwen3 exécuté en local par Ollama.
>
> L'inversion est importante pour la conformité : **aucun contenu de travail ne sort de
> l'infrastructure**, ce qui est l'argument le plus fort du registre des traitements.

```mermaid
sequenceDiagram
    autonumber
    actor M as Membre
    participant IC as IssueController
    participant SA as SmartAssignService
    participant DB as (member_skill_profiles / worklog / leave)
    participant LC as LlmClient / AiGatewayClient
    participant GW as ai-service (passerelle Python)
    participant LLM as Ollama Qwen3 (local)

    M->>IC: GET /issues/{id}/smart-assign
    IC->>SA: recommend(workspace, project, issue)
    SA->>DB: fetchProfileSkills (skills_json)
    SA->>DB: charge cross-projets (IssueWorklog)
    SA->>DB: disponibilité (MemberLeave)
    SA->>LC: scores(candidats, contexte issue)
    LC->>GW: requête de complétion (JSON forcé)
    GW->>LLM: inférence locale
    LLM-->>GW: scores + justifications
    GW-->>LC: réponse
    LC-->>SA: scores + justifications
    alt modèle injoignable
        SA->>SA: repli déterministe Java (fallbackUsed = true)
    end
    SA->>SA: rankCandidates (métriques + LLM)
    SA-->>M: SmartAssignResponse (candidats classés + raisons)
```

Le bloc `alt` n'est pas décoratif : c'est le comportement qui garantit qu'une indisponibilité du
modèle **ne suspend pas l'affectation**, seulement sa part sémantique. Le repli est signalé dans la
réponse (`fallbackUsed`), afin que l'utilisateur sache sur quoi la recommandation repose.

---

## 4. Redistribution automatique (proposer → valider) — ⭐ cœur CDC

> **Manager only** (`requireManager`). `preview` calcule un **plan** sans rien modifier ; `apply`
> exécute les déplacements validés via `IssueService.updateIssue` (réutilise activité, temps réel,
> notifications) puis **journalise** (`REDISTRIBUTION_APPLY`). Preuve : `RedistributionService`.

```mermaid
sequenceDiagram
    autonumber
    actor G as Gestionnaire
    participant RC as RedistributionController
    participant RS as RedistributionService
    participant AUTH as AuthorizationService
    participant SA as SmartAssignService
    participant IS as IssueService
    participant AUD as AuditService

    G->>RC: GET /redistribution/preview (targetUser?)
    RC->>RS: preview(slug, userId, targetUserId)
    RS->>AUTH: requireManager (403 sinon)
    loop pour chaque issue à déplacer
        RS->>SA: rankForRedistribution(issue)
        SA-->>RS: candidats classés
        RS->>RS: pickTarget (exclut la source, respecte capacité)
    end
    RS-->>G: RedistributionPlanResponse (moves + charges projetées)

    G->>RC: POST /redistribution/apply (moves validés)
    RC->>RS: apply(slug, userId, request)
    RS->>AUTH: requireManager
    loop pour chaque move validé
        RS->>IS: updateIssue(assignee)
    end
    RS->>AUD: record(REDISTRIBUTION_APPLY, count)
    RS-->>G: ApplyRedistributionResponse (applied / skipped)
```

---

## 5. Paiement Stripe (abonnement)

> Deux chemins : **Checkout** (souscription → `verify-session` → finalisation) et **Webhooks**
> entrants (source de vérité de l'état d'abonnement), authentifiés par **signature**
> (`Webhook.constructEvent`). Idempotents via `stripe_event_id` unique. Preuve :
> `StripeController` / `StripeWebhookController` / `StripeWebhookService`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant STC as StripeController
    participant AS as AuthService
    participant STRIPE as Stripe
    participant SWC as StripeWebhookController
    participant SWS as StripeWebhookService

    U->>STRIPE: Stripe Checkout (paiement)
    U->>STC: GET /stripe/verify-session?session_id=...
    STC->>AS: completeRegistrationAfterPayment(sessionId)
    AS-->>U: 200 (inscription finalisée)

    STRIPE->>SWC: POST /webhooks/stripe (event + signature)
    SWC->>SWC: Webhook.constructEvent (vérif signature)
    alt signature invalide
        SWC-->>STRIPE: 400
    else valide
        alt type d'événement
            SWC->>SWS: handleCheckoutSessionCompleted
            SWC->>SWS: handleSubscriptionUpdated / Deleted
            SWC->>SWS: handleInvoicePaymentSucceeded / Failed
        end
        SWC-->>STRIPE: 200 (idempotent)
    end
```

---

## 6. Export RGPD (portabilité — Art. 20)

> `@Transactional` **en écriture** (et non `readOnly`) car l'export **écrit un log d'audit** — un
> `readOnly` provoquait une `SQLSTATE 25006` (corrigé, cf. [[Problemes_Connus]] PC / QF-5). Agrège
> profil + memberships + compétences (SQL brut) + worklogs. Preuve : `GdprService.exportMyData`.

```mermaid
sequenceDiagram
    autonumber
    actor U as Utilisateur
    participant GC as GdprController
    participant GS as GdprService
    participant DB as PostgreSQL

    U->>GC: GET /gdpr/export
    GC->>GS: exportMyData(userId)
    GS->>DB: user (profil)
    GS->>DB: workspaceMemberRepository.findByUserId (memberships)
    GS->>DB: member_skill_profiles (SQL brut)
    GS->>DB: IssueWorklog.findByUser (temps loggé)
    GS-->>U: JSON complet (portabilité)
```

---

## 7. Traçabilité

| Diagramme | Preuve principale |
|---|---|
| Inscription + OTP | `AuthService.register` / `verifyOtpAndCompleteRegistration` |
| Login Keycloak | `AuthService.login` (`keycloakAuthService.authenticate`) |
| Smart-assign | `SmartAssignService.recommend` / `rankForRedistribution` (SQL + modèle local via `LlmClient`) |
| Redistribution | `RedistributionService.preview` / `apply` (`requireManager`, audit) |
| Stripe | `StripeController.verifySession` + `StripeWebhookController` (5 événements) |
| Export RGPD | `GdprService.exportMyData` (`@Transactional`) |

> 🔗 Voir aussi : [[Diagramme_Cas_Usage_UML]] · [[Diagramme_Classes_UML]] · [[Sécurité]] ·
> [[Roadmap_Documentation|plan de production doc]].
