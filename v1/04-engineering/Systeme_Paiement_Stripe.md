---
id: systeme-paiement-stripe
title: Système de paiement Stripe de TaskForce
doc_type: technique
statut: valide
version: 2.0
date: "23/12/2026"
auteur: Pierre MICHEL
tags: [stripe, paiement, webhook, subscription, billing, memoire, rncp, soutenance]
---

# 💳 Système de paiement Stripe

> Deux parties. **A** : l'offre Équipe de l'app desktop, payée par Stripe depuis le 23/12/2026 (PR 4 du plan des
> comptes et de la facturation), ce qui court aujourd'hui. **B** : la facturation V1, par personne et par espace,
> retirée le 16/10/2026 (ADR-016) ; gardée pour le mémoire, son code se relit dans `git show 881cb666^`.

---

## A. L'offre Équipe, payée par Stripe (depuis le 23/12/2026)

> **Fichiers de référence** : module `modules/billing` du backend (`DesktopBillingController`, `TeamBilling`,
> `StripeWebhookController`, `StripeWebhookService`, `TeamSubscriptions`, `SubscriptionTerms`,
> `ErasedPayerSubscriptions`, `StripeEventRetention`, `StripeRestGateway`, `StripeSettings`) ; la coque desktop
> (`desktop/src/account.ts`) ; l'interface (`components/desktop/desktop-upgrade-dialog.tsx`,
> `lib/store/license-store.ts`, `app/billing/[outcome]`). Migration : `V141__team_subscriptions.sql`. La licence que
> l'offre ouvre : [[Specification_App_Desktop]] §5.11.

### A.1 L'offre

- **Le prix** : 12 € HT par personne et par mois, ou 120 € HT par an. La quantité de l'abonnement est le nombre de
  sièges : 2 au moins (une équipe, c'est 2 personnes), jamais moins que les membres de l'équipe, 9999 au plus.
- **L'essai** de 30 jours se fait sans carte : c'est une offre que TaskForce donne (`grant-license.sh`, `TRIAL`), pas
  un essai Stripe.
- **Qui paie** : le propriétaire de l'équipe (`OWNER`) seul paie et gère l'abonnement, pour que la personne dont la
  carte paie soit celle dont le compte porte l'équipe. Une personne sans équipe en obtient une, créée par le premier
  webhook, dont elle est le propriétaire. Un admin ou un membre lit que le propriétaire gère l'offre. Une équipe qui
  paie déjà ne se voit pas proposer un second abonnement.
- **La TVA** dépend du statut du vendeur (franchise ou non) et de l'avis du juriste : la TVA automatique de Stripe et la
  collecte du numéro de TVA passent par un réglage (`STRIPE_AUTOMATIC_TAX`), éteint par défaut.

### A.2 Le parcours

1. Dans l'app desktop, Réglages, Account, « Upgrade to Team » : la période, les sièges avec le total hors taxes, et le
   nom de l'équipe quand le paiement la crée. L'interface demande la page de paiement à la coque ; la coque vérifie le
   choix (mensuel ou annuel, 2 à 9999 sièges, un nom de 120 caractères au plus), l'envoie au service avec la session
   du poste (`POST /api/auth/desktop/billing/checkout`), puis n'ouvre dans le navigateur qu'une adresse https de
   `checkout.stripe.com`. Le jeton de session n'atteint jamais la page.
2. Stripe Checkout crée l'abonnement, puis renvoie le navigateur sur `/billing/done` (ou `/billing/cancelled`) du
   service en ligne : ces pages disent seulement de retourner dans l'app.
3. Stripe prévient le service par son webhook (`POST /api/stripe/webhook`, signé). Le service relit l'abonnement chez
   Stripe et écrit l'offre de l'équipe : `TEAM`, les sièges, la fin de la période couverte, le renouvellement, le
   statut.
4. Pendant ce temps, l'app relit sa licence toutes les 10 secondes, un quart d'heure au plus (fermer le dialogue
   n'arrête pas l'attente), et dit quand l'offre est là ; passé ce délai, « Check again ». Les autres membres la
   reçoivent avec leur licence, dans la journée.
5. Le propriétaire gère l'abonnement dans le portail client de Stripe (« Manage subscription »,
   `POST /api/auth/desktop/billing/portal`, `billing.stripe.com`) : la carte, les factures, l'autre période, la
   résiliation. Au retour du portail, l'app relit sa licence en ligne, une fois.

### A.3 Les webhooks

- **Six événements** : `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`,
  `customer.subscription.deleted`, `invoice.paid`, `invoice.payment_failed`. La signature (HMAC,
  `STRIPE_WEBHOOK_SECRET`) est vérifiée d'abord : un événement mal signé est refusé (400).
- **Dans n'importe quel ordre** : chaque événement nomme un abonnement, que le service relit chez Stripe sous un verrou
  par abonnement, puis il écrit son état sur l'équipe. L'événement est noté une fois (`stripe_events`) dans la même
  transaction : une seconde livraison ne change rien, un échec laisse Stripe relivrer. Les événements notés sont
  gardés 30 jours ; Stripe ne relivre plus après trois jours.
- **Ce que l'abonnement donne** (`SubscriptionTerms`) :

| Statut Stripe | L'équipe | Active jusqu'à (`paid_until`) | Ce que l'app dit |
|---|---|---|---|
| `active`, `trialing`, qui se renouvelle | paie | la fin de la période, plus 7 jours (un webhook de renouvellement en retard) | « Renews on » et la date, sans avis de fin |
| `active`, `trialing`, résilié | paie | la date de résiliation, ou la fin de la période | « Ends on », et l'avis 14 jours avant |
| `past_due`, `unpaid` (Stripe réessaie) | paie | le début de la période impayée, plus 14 jours | l'avis tout de suite : mettre à jour la carte |
| `canceled`, `paused` | ne paie plus | la date d'arrêt | l'offre finie |
| `incomplete`, `incomplete_expired`, inconnu | rien ne change | | |

- **Un second abonnement** pour une équipe qui paie déjà ne change pas l'équipe : le journal dit de le résilier et de
  le rembourser depuis le tableau de bord.

### A.4 Les garde-fous

- **L'offre à la main** (`grant-license.sh`) ne remplace jamais un abonnement qui court (actif, en essai, ou un paiement
  que Stripe réessaie) : le script refuse et dit de changer l'abonnement dans le tableau de bord. L'abonnement fini,
  l'offre à la main redevient possible, 366 jours au plus.
- **L'effacement d'un compte** (RGPD) : quand le propriétaire part, les identifiants Stripe quittent l'équipe, et
  l'abonnement qui court est résilié chez Stripe une fois la purge validée. L'équipe passée au membre suivant garde la
  période déjà payée, sans renouvellement : l'app en dit la fin, et le nouveau propriétaire s'abonne pour continuer. Si
  Stripe ne répond pas, la purge se fait quand même, et le journal dit de résilier depuis le tableau de bord.
- **Les routes** de Checkout et du portail partagent la limite stricte de débit : chacune ouvre une session chez
  Stripe. Sans clé ou sans prix, le paiement n'est pas proposé (503) ; sans secret de webhook, les webhooks sont
  refusés.
- **Le client Stripe** est un petit client REST figé sur une version de l'API (`2025-03-31.basil`), sans la
  bibliothèque de Stripe. Les essais le simulent et tirent leur secret de webhook : aucune clé, aucun appel réseau.

### A.5 Les données (V141)

`organizations` gagne `stripe_customer_id` et `stripe_subscription_id` (uniques), `subscription_status` (le statut tel
que Stripe l'écrit, sans liste fermée) et `renews_at` (le prochain renouvellement, vide sinon) ; `stripe_events` note
les événements traités. `plan`, `seats` et `paid_until` gardent leur sens de V138. Voir [[Dictionnaire_Donnees]] §4.5.

### A.6 La mise en route en mode test, pour le CEO

Le pas à pas complet est l'étape 11 du guide `ops/cloud/README.md` (dépôt de code). En bref :

**Les réglages** viennent de l'environnement, dans un fichier que git ignore. Jamais une clé dans le dépôt ni dans un
message.

| Où | Fichier | Lu par |
|---|---|---|
| Le poste, avec `docker-compose.dev.yml` | `.env.dev` à la racine, fait depuis `.env.example` | le backend, profil `dev` (`application-dev.yml`) |
| Le serveur | `.env.cloud` (étape 5 du guide) | le backend, profils `prod,cloud` (`application-prod.yml`) |

- `STRIPE_SECRET_KEY` : la clé secrète du mode test, `sk_test_...` ;
- `STRIPE_WEBHOOK_SECRET` : le secret de signature du webhook, `whsec_...` (sur le poste, celui que `stripe listen`
  affiche ; sur le serveur, celui de l'endpoint) ;
- `STRIPE_PRICE_TEAM_MONTHLY` et `STRIPE_PRICE_TEAM_YEARLY` : les identifiants des deux prix, `price_...` ;
- `STRIPE_AUTOMATIC_TAX` : `false` tant que le statut TVA n'est pas tranché ;
- `STRIPE_PORTAL_CONFIGURATION` : facultatif, une configuration du portail (`bpc_...`).

Le backend les lit au démarrage : `.\scripts\docker.ps1 rebuild backend` sur le poste ;
`docker compose -f docker-compose.cloud.yml --env-file .env.cloud up -d backend` sur le serveur.

**Dans le tableau de bord, en mode test** :

1. le produit Équipe et ses deux prix récurrents, en euros, par unité (un siège), hors taxes : 12,00 € par mois et
   120,00 € par an ;
2. le portail client : changer de moyen de paiement, voir les factures, passer d'un prix à l'autre du produit, résilier
   en fin de période ; pas de changement de quantité, que TaskForce vérifie contre les membres ;
3. sur le serveur seulement, le webhook `https://api.<domaine>/api/stripe/webhook`, avec les six événements de A.3.

**Sur le poste**, la CLI Stripe, que le CEO connecte à son compte de test (`stripe login`), relaie les webhooks :
`stripe listen --forward-to localhost:8080/api/stripe/webhook --events` suivi des six événements, séparés par des
virgules. Son secret va dans `STRIPE_WEBHOOK_SECRET` de `.env.dev`. La licence demande aussi une clé :
`ENV_FILE=.env.dev bash ops/cloud/license-key.sh`, puis l'app desktop lancée depuis les sources avec
`TF_DESKTOP_LICENSE_KEYS` (la clé publique affichée), `TF_DESKTOP_WEB_URL`, `TF_DESKTOP_API_URL` et un
`TF_DESKTOP_USER_DATA` à part de l'app installée.

**L'essai de bout en bout** :

1. dans l'app, Upgrade to Team : mensuel, 2 sièges, un nom d'équipe ;
2. sur la page de Stripe, la carte `4242 4242 4242 4242`, une date future, un CVC quelconque : le navigateur dit
   « Thank you, your payment went through », et `stripe listen` montre les événements, chacun à 200 ;
3. en une dizaine de secondes, le dialogue dit « Your team plan is active », et la carte « Renews on » ;
4. Manage subscription ouvre le portail et sa facture ; passer à l'annuel, puis résilier : la carte dit « Ends on » ;
5. l'avis en haut de la fenêtre vient deux semaines avant cette fin (pour le voir tout de suite, fixer la fin à moins
   de deux semaines dans le tableau de bord, puis relancer l'app) ; un paiement qui échoue donne le même avis, qui
   demande alors de mettre à jour la carte.

---

## B. La facturation V1 (retirée le 16/10/2026)

> Ce qui suit décrit la V1 telle qu'elle était : des forfaits par personne et par espace, payés à l'inscription. Elle a
> été retirée avec le module `sales` (ADR-016) ; ses tables (`subscriptions`, `subscription_history`) restent en base
> sans que rien ne les lise.
>
> **Fichiers de référence de l'époque** :
> - `core/api/StripeController.java`
> - `core/api/StripeWebhookController.java`
> - `core/api/BillingController.java`
> - `core/service/StripeWebhookService.java`
> - `core/service/AuthService.java` (completeRegistrationAfterPayment)
> - Migrations : `V8__subscriptions.sql` · `V9__subscription_history.sql`

---

## 1. Plans tarifaires

| Plan | Prix | Limites | Cible |
|---|---|---|---|
| **FREE** | 0 € | 3 projets · 5 membres · pas d'IA | Équipes solo / test |
| **PRO** | 13 €/user/mois | Illimité · IA incluse · toutes intégrations | PME / startups |
| **ENTERPRISE** | 18–25 €/user/mois | Illimité + SSO + SLA + support dédié | Grandes entreprises |

**Source** : `PlanType` enum · `Business_Model_Pricing.md` · landing page `landing-page/`.

---

## 2. Architecture de l'intégration

```
Utilisateur                Backend                    Stripe
──────────                 ───────                    ──────
  Inscription étape 2
  Choix du plan ─────────▶ POST /api/auth/select-plan
                            (stocké en session/DB)

  Stripe Checkout
  (plan PRO/Enterprise) ──▶ AuthService
                              .completeRegistrationAfterPayment()
                              ──▶ Stripe.Session.retrieve(sessionId)
                              ──▶ Subscription créée en DB

  POST /api/webhooks/stripe ◀─────────────────────── Stripe (événements)
  (signature vérifiée)       StripeWebhookController
                              .handleStripeWebhook()
                              ──▶ StripeWebhookService.handle*()

  POST /api/billing/portal ──▶ BillingController ──▶ Stripe.BillingPortal
                                                    ──▶ URL session portail
  ← redirect portail Stripe
```

---

## 3. Flux d'inscription avec paiement

```
1. GET /api/stripe/verify-session?session_id={id}
   └─▶ Stripe.Session.retrieve(id)
   └─▶ AuthService.completeRegistrationAfterPayment(sessionId)
       ├─▶ Crée l'utilisateur en DB (User.save())
       ├─▶ Crée le compte Keycloak
       ├─▶ Crée la Subscription { planType: PRO, status: ACTIVE,
       │       stripeCustomerId, stripeSubscriptionId }
       └─▶ compte activé → redirect app /auth/login (tokens émis par Keycloak au login, ADR-011)
```

**Idempotence** : `stripe_event_id` (UNIQUE) sur `subscription_history` — un événement
traité deux fois ne double pas l'effet.

---

## 4. Webhook Stripe — signature et traitement

### 4.1 Vérification de signature

```java
// StripeWebhookController.java
Event event = Webhook.constructEvent(payload, sigHeader, webhookSecret);
```

Stripe signe chaque payload avec un secret HMAC (`STRIPE_WEBHOOK_SECRET`). Si la signature
est invalide → `400 Bad Request` (rejet immédiat). Si valide → dispatch par type d'événement.

### 4.2 Événements gérés

| Événement Stripe | Traitement |
|---|---|
| `checkout.session.completed` | Finalise inscription + `PlanStatus → ACTIVE` |
| `customer.subscription.updated` | Met à jour `Subscription.planStatus` + `planType` |
| `customer.subscription.deleted` | Passe le workspace en `FREE`, `PlanStatus → CANCELLED` |
| `invoice.payment_succeeded` | Enregistre le paiement dans `subscription_history` |
| `invoice.payment_failed` | Notifie l'OWNER + `PlanStatus → PAST_DUE` |

### 4.3 Stratégie d'erreur

```java
// StripeWebhookController.java — commentaire Javadoc
// Erreur de traitement (souvent transitoire : DB indisponible…) → 500 pour que Stripe
// RÉ-ESSAIE (backoff ~3j). Le traitement est idempotent (alreadyProcessed via
// stripe_event_id unique), donc un retry ne double jamais l'effet.
// Renvoyer 200 ici perdrait l'événement sur un échec transitoire (FIX-005).
return ResponseEntity.status(HttpStatus.INTERNAL_SERVER_ERROR).body("Webhook processing error");
```

Stripe réessaie automatiquement les webhooks sur les codes 5xx (backoff exponentiel, jusqu'à 3 jours).

---

## 5. Cycle de vie des abonnements (`PlanStatus`)

```
            ┌──────────┐
            │ PENDING  │  (sélection plan, avant paiement)
            └────┬─────┘
                 │ checkout.session.completed
                 ▼
            ┌──────────┐
            │  ACTIVE  │◀────────────────────────────┐
            └────┬─────┘                             │
                 │ invoice.payment_failed             │ invoice.payment_succeeded
                 ▼                                   │  (renouvellement OK)
            ┌──────────┐                             │
            │ PAST_DUE │─────────────────────────────┘
            └────┬─────┘
                 │ customer.subscription.deleted
                 ▼
           ┌───────────┐
           │ CANCELLED │
           └───────────┘
                 │
                 ▼
             (downgrade FREE)
```

**Source** : `PlanStatus` enum · `StripeWebhookService.handleSubscriptionUpdated()` ·
[[Diagramme_Etats_UML]] §4.

---

## 6. Portail de facturation (self-service)

```java
// BillingController.java
@PostMapping("/portal")
public ResponseEntity<ApiResponse<Map<String, String>>> createPortalSession(...) {
    // Stripe.BillingPortal.Session.create()
    // Retourne { url: "https://billing.stripe.com/session/..." }
}
```

L'OWNER peut depuis le portail Stripe :
- Changer de plan (upgrade / downgrade)
- Mettre à jour le moyen de paiement
- Télécharger les factures
- Annuler l'abonnement

---

## 7. Modèle de données Stripe (DB)

### Table `subscriptions` (V8)

| Colonne | Type | Description |
|---|---|---|
| `id` | BIGSERIAL | Clé primaire |
| `user_id` | BIGINT | FK → `users.id` (Long, pas @ManyToOne — ADR-008) |
| `workspace_id` | BIGINT | FK → `workspaces.id` |
| `plan_type` | VARCHAR | `FREE` / `PRO` / `ENTERPRISE` |
| `plan_status` | VARCHAR | `PENDING` / `ACTIVE` / `PAST_DUE` / `CANCELLED` |
| `stripe_customer_id` | VARCHAR | Identifiant client Stripe (`cus_…`) |
| `stripe_subscription_id` | VARCHAR | Identifiant abonnement Stripe (`sub_…`) |
| `current_period_start` | TIMESTAMP | Début de la période courante |
| `current_period_end` | TIMESTAMP | Fin de la période courante |

### Table `subscription_history` (V9)

Trace chaque changement de statut. Colonne `stripe_event_id` UNIQUE — garantit l'idempotence
des webhooks.

---

## 8. Variables d'environnement requises

| Variable | Usage |
|---|---|
| `STRIPE_SECRET_KEY` | API Stripe (sk_live_… / sk_test_…) |
| `STRIPE_WEBHOOK_SECRET` | Vérification signature webhook (whsec_…) |
| `STRIPE_PRO_PRICE_ID` | ID du prix PRO dans le catalogue Stripe (price_…) |
| `STRIPE_ENTERPRISE_PRICE_ID` | ID du prix Enterprise |

**Aucune clé n'est committée** — toutes dans `.env.prod` (non versionné) ou secrets CI/CD.

---

## 9. Checklist test paiement (mode test Stripe)

```
stripe listen --forward-to localhost:8080/api/webhooks/stripe
stripe trigger checkout.session.completed
stripe trigger customer.subscription.updated
stripe trigger invoice.payment_failed
```

Cartes de test : `4242 4242 4242 4242` (succès) · `4000 0000 0000 0341` (paiement refusé).

> 🔗 Voir aussi : [[Business_Model_Pricing]] §3 — [[Auth_Autorisation]] §3 (inscription)
> [[Diagrammes_Sequence_UML]] §5 (séquence Stripe) — [[ADR-001]] (tech stack) —
> [[Spec_API_OpenAPI]] §17
