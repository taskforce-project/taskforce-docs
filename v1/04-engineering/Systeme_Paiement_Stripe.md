---
id: systeme-paiement-stripe
title: Système de paiement Stripe de TaskForce
doc_type: technique
statut: valide
version: 2.3
date: "27/12/2026"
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
> `TeamPrices`, `StripeWebhookController`, `StripeWebhookService`, `TeamSubscriptions`, `SubscriptionTerms`,
> `ErasedPayerSubscriptions`, `StripeEventRetention`, `AppReturn`, `StripeRestGateway`, `StripeSettings`) ; la coque
> desktop (`desktop/src/account.ts`, `billing-return.ts`, `license.ts`) ; l'interface
> (`components/desktop/desktop-upgrade-dialog.tsx`, `lib/desktop-billing.ts`, `lib/store/license-store.ts`,
> `app/billing/[outcome]`). Migration : `V141__team_subscriptions.sql`. La licence que l'offre ouvre :
> [[Specification_App_Desktop]] §5.11. v2.1 : les deux relectures de la PR (R159, la logique ; R161, les écrans) et
> l'essai du CEO en mode test. v2.3 : le troisième tour (les relectures de l'app, la fin de session), et R1, obligatoire
> avant les vrais paiements (A.7). v2.4 (27/12/2026) : l'offre hors vente par défaut (A.1).

### A.1 L'offre

- **Hors vente par défaut** (27/12/2026, PR #605) : l'app publiée ne vend pas l'offre (Pierre : pas de vente avant les
  validations à plusieurs). À qui pourrait la prendre, avec ou sans compte, la carte du plan dit en une phrase ce que
  l'équipe apportera, puis l'adresse où dire son intérêt (`contact@taskforce-project.fr`, lisible, en lien vers un
  e-mail à l'objet « TaskForce Team ») ; à qui a déjà une équipe offerte ou payée qui court, rien. Un abonnement qui
  court se gère toujours (« Manage subscription »). Une construction allume la vente par
  `NEXT_PUBLIC_TEAM_ON_SALE=true` (`TEAM_ON_SALE`, `lib/desktop-billing.ts`), figée au build : le kit d'essai du
  paiement le fait, l'app publiée non. Sans réglages Stripe, le service refuse de toute façon la page de paiement (503,
  `UNAVAILABLE`) : l'interrupteur évite d'y mener. Les avis de fin (fin prévue, offre finie, paiement échoué) ne mènent
  à aucun paiement : le paiement échoué suppose un abonnement, qui se gère.
- **Le prix** est celui des deux prix Stripe que le CEO pose (`STRIPE_PRICE_TEAM_MONTHLY`, `STRIPE_PRICE_TEAM_YEARLY`),
  pour l'instant 12 € HT par personne et par mois, ou 120 € HT par an. Le service les lit chez Stripe au démarrage
  (`TeamPrices`, `GET /v1/prices/{id}`) et l'app montre ceux-là, jamais un montant écrit dans l'interface. Deux prix qui
  ne sont pas ceux d'une offre d'équipe (archivés, de la mauvaise période, par paliers, mesurés, sans montant, ou en
  deux devises) ne se montrent pas : le journal dit pourquoi, et le dialogue dit seulement que Stripe montre le montant
  avant le paiement. La quantité de l'abonnement est le nombre de sièges : 2 au moins, jamais moins que les membres de
  l'équipe, 9999 au plus ; une quantité baissée sous 2 dans le tableau de bord donne 2 sièges, et le journal dit quand une équipe a plus de
  membres que de sièges, pour que sa quantité se change dans le tableau de bord.
- **L'essai** de 30 jours se fait sans carte : c'est une offre que TaskForce donne (`grant-license.sh`, `TRIAL`), pas
  un essai Stripe. Payer pendant un essai ou une offre donnée qui court encore 49 heures ou plus ne fait pas payer ces
  jours : Stripe ne prend rien avant leur fin (`subscription_data[trial_end]`, au moins 48 heures d'après Stripe), et
  le dialogue dit la date du premier paiement.
- **Qui paie** : le propriétaire de l'équipe (`OWNER`) seul paie et gère l'abonnement, pour que la personne dont la
  carte paie soit celle dont le compte porte l'équipe. Une personne sans équipe en obtient une, créée par le premier
  webhook, dont elle est le propriétaire. Un admin ou un membre lit que le propriétaire gère l'offre. L'héritier d'une
  équipe payée (le propriétaire effacé) peut la payer avant la fin de la période héritée (« Pay for Team »).
- **La carte seule** : la page de paiement ne propose que la carte (`payment_method_types[0]=card`), pour que l'offre
  ne vienne jamais avant l'argent, comme avec un prélèvement à confirmation différée.
- **La TVA** dépend du statut du vendeur (franchise ou non) et de l'avis du juriste : la TVA automatique de Stripe et la
  collecte du numéro de TVA passent par un réglage (`STRIPE_AUTOMATIC_TAX`), éteint par défaut. L'app dit « excl. VAT »
  seulement quand ce réglage est allumé et que les deux prix l'excluent, « VAT included » s'ils la comprennent, et rien
  sinon.

### A.2 Le parcours

1. Dans l'app desktop, Réglages, Account, « Upgrade to Team » (ou « Pay for Team » pour une équipe offerte) : la
   période et le prix d'un siège (l'année dit les mois qu'elle offre), les sièges (« Seats (people) ») avec le total,
   et le nom de l'équipe quand le paiement la crée. L'interface demande la page de paiement à la coque ; la coque
   vérifie le choix (mensuel ou annuel, 2 à 9999 sièges, un nom de 120 caractères au plus), l'envoie au service avec la
   session du poste (`POST /api/auth/desktop/billing/checkout`), puis n'ouvre dans le navigateur qu'une adresse https
   de `checkout.stripe.com` ou de `billing.stripe.com` exactement. Le jeton de session n'atteint jamais la page.
2. **Une page de paiement à la fois** : le service retient la dernière page que chaque personne a ouverte
   (`stripe_checkouts`). Avant d'en ouvrir une autre, il la relit chez Stripe : encore ouverte, il la ferme ; payée
   sans que son abonnement soit arrivé, il refuse (409, `PAYMENT_PENDING`) et l'app attend au lieu de proposer un
   second paiement. Moins de sièges que de membres : 409 `TOO_FEW_SEATS`, que le dialogue met sur le champ des sièges,
   avec le focus. **Une page se paie une heure** (`expires_at`), et non les 24 heures de Stripe : le temps que le retour
   vers l'app l'attend, et moins de temps pour que la personne qui paie soit effacée ou cesse d'être la propriétaire
   avant le paiement. La fin d'essai d'une offre qui court, à 49 heures au moins à l'ouverture, reste ainsi à 48 heures
   au moins du paiement, comme Stripe le veut. **Chaque page porte la personne qui paie** (`tf_owner`), pour une équipe
   qui existe aussi.
3. Stripe Checkout crée l'abonnement, puis renvoie le navigateur sur `/billing/done` (ou `/billing/cancelled`) du
   service en ligne : ces pages ne disent rien du paiement qu'elles ne savent pas, et proposent « Return to TaskForce »
   quand la coque écoute le retour (`AppReturn` : un port local et une clé tirée pour cette page, que la page retire
   de la barre d'adresse ; la clé ne fait que ramener la fenêtre et relire l'offre, une heure au plus, et le tableau
   de bord de Stripe montre l'adresse de retour qui la porte, ce qui est accepté).
4. Stripe prévient le service par son webhook (`POST /api/stripe/webhook`, signé). Le service relit l'abonnement chez
   Stripe et écrit l'offre de l'équipe : `TEAM`, les sièges, la période, la fin de la période couverte, le
   renouvellement, le statut.
5. Pendant ce temps, l'app relit sa licence au retour sur la fenêtre, et toutes les 30 secondes tant que le dialogue
   est ouvert, un quart d'heure au plus, et dit quand l'offre est là. Une seule relecture en ligne à la fois : demandée
   pendant qu'une autre attend le service, elle en prend la réponse ; et chaque relecture arrête le minuteur de la
   suivante, si bien qu'il n'y a qu'une chaîne de relectures, quel que soit le nombre de retours (à deux demandes par
   relecture, sous la limite de 20 par minute du service). Passé le quart d'heure, « Check again » : la vue du retard
   dit qu'une page de paiement sert une heure, et que « Start again » paie maintenant ; un paiement fait que Stripe n'a
   pas confirmé (`PAYMENT_PENDING`, son quart d'heure partant du refus) ne promet plus « quelques minutes » et dit
   d'écrire à l'adresse de contact. La carte de l'offre a aussi « Check for changes » ; la session du poste finie en
   ligne, le compte se relit, et ni la carte du compte ni celle de l'offre ne disent plus la personne connectée. Les
   autres membres reçoivent l'offre avec leur licence, dans la journée.
6. Le propriétaire gère l'abonnement dans le portail client de Stripe (« Manage subscription »,
   `POST /api/auth/desktop/billing/portal`) : la carte, les factures, l'autre période, la résiliation. Au retour du
   portail, l'app relit sa licence en ligne pendant un quart d'heure.

### A.3 Les webhooks

- **Six événements** : `checkout.session.completed`, `customer.subscription.created`, `customer.subscription.updated`,
  `customer.subscription.deleted`, `invoice.paid`, `invoice.payment_failed`. La signature (HMAC,
  `STRIPE_WEBHOOK_SECRET`) est vérifiée d'abord : un événement mal signé est refusé (400). Le corps est lu jusqu'à
  256 Kio. Sans secret de webhook, aucune page de paiement ne s'ouvre.
- **Dans n'importe quel ordre** : chaque événement nomme un abonnement, que le service relit chez Stripe sous un verrou
  par abonnement, puis il écrit son état sur l'équipe. L'événement est noté (`stripe_events`) dans la même transaction,
  et seulement une fois traité : un abonnement que Stripe ne connaît pas (une clé d'un autre compte ou de l'autre mode)
  laisse l'événement à relivrer. Les événements notés sont gardés 30 jours ; Stripe ne relivre plus après trois jours.
  La facture porte son abonnement à l'ancienne place ou sous `parent.subscription_details` : le service lit les deux,
  et l'endpoint est créé en `2025-03-31.basil`.
- **Ce que l'abonnement donne** (`SubscriptionTerms`) :

| Statut Stripe | L'équipe | Active jusqu'à (`paid_until`) | Ce que l'app dit |
|---|---|---|---|
| `active`, `trialing`, qui se renouvelle | paie | la fin de la période, plus 7 jours (un webhook de renouvellement en retard) | « Renews monthly on » (ou « yearly ») et la date, sans avis de fin |
| `active`, `trialing`, résilié | paie | la date de résiliation, ou la fin de la période | « Ends on », et l'avis 14 jours avant |
| `past_due` (Stripe réessaie) | paie | le début de la période impayée, plus 14 jours ; les périodes suivantes, ouvertes même impayées, ne regagnent aucun jour | l'avis tout de suite, au ton d'alerte : au propriétaire, mettre à jour la carte ; aux autres, que le propriétaire le fasse |
| `unpaid` (relances épuisées) | fini | tout de suite | l'offre finie |
| `canceled`, `paused` | ne paie plus | la date d'arrêt | l'offre finie |
| `incomplete`, `incomplete_expired`, inconnu | rien ne change | | |

- **Seule la propriétaire paie** : une équipe ne prend un nouvel abonnement que si la personne qui l'a payé en est encore
  la propriétaire, active, à son arrivée (l'équipe verrouillée, comme la purge la verrouille). La personne qui a payé
  sans équipe et en a rejoint une depuis, admin ou simple membre, ne la fait pas payer. Une page qui nommait une équipe
  ne crée jamais d'équipe à la place. Un abonnement fait à la main dans le tableau de bord, sans personne, va à
  l'équipe qu'il nomme.
- **Un abonnement qu'aucune équipe ne peut prendre** (un second pour la même équipe, payé par une personne qui n'en est
  pas ou plus la propriétaire, un compte effacé depuis, une équipe disparue) est résilié chez Stripe dès son webhook,
  sans prorata, et le journal dit de rembourser son premier paiement dans le tableau de bord. Payé par un compte effacé
  depuis, c'est son client qui s'efface chez Stripe, avec la carte et l'adresse que la page lui a données. Un
  abonnement d'un autre produit, ou déjà fini, n'est pas touché.
- **Un événement tardif** d'un abonnement fini ne retire pas une offre donnée à la main depuis.

### A.4 Les garde-fous

- **L'offre à la main** (`grant-license.sh`) ne remplace jamais un abonnement qui court (actif, en essai, ou un paiement
  que Stripe réessaie) : le script refuse et dit de changer l'abonnement dans le tableau de bord. L'abonnement fini,
  l'offre à la main redevient possible, 366 jours au plus.
- **L'effacement d'un compte** (RGPD) : quand le propriétaire part, les identifiants Stripe quittent l'équipe, et la
  purge note dans sa transaction ce qu'il faut effacer chez Stripe (`stripe_erasures`). Une fois la purge validée, le
  service efface le client chez Stripe (« Deleting customers removes all credit card details » et arrête aussitôt ses
  abonnements, d'après la doc de l'API), ou, sans client, arrête l'abonnement. Un échec se retente toutes les heures ;
  au bout de 24 essais, chaque échec est une erreur au journal. Un client que Stripe dit ne pas avoir (404) compte
  comme effacé. **La dernière page de paiement** de la personne, propriétaire ou non, va sur la même ligne : la même
  reprise la ferme chez Stripe ; payée, avant la purge ou pendant qu'on la fermait, le client qu'elle a payé s'efface,
  sauf si une équipe paie encore par son abonnement ; une page que Stripe dit encore ouverte est un échec, repris. Un
  renouvellement qui arrive pendant la purge attend son verrou, et l'abonnement d'un payeur effacé ne se rattache
  jamais à l'équipe. L'équipe passée au membre suivant garde la période déjà payée, sans renouvellement.
  L'export du propriétaire porte les identifiants Stripe et le statut de l'équipe.
- **Les routes** de Checkout et du portail partagent la limite stricte de débit (10 par minute et par adresse) : chacune
  ouvre une session chez Stripe. Un refus pour trop d'appels (429) se lit « plus tard ». La lecture des prix
  (`GET /api/auth/desktop/billing/prices`) est dans la même limite, sans session : les prix ne sont à personne. Sans ses
  réglages (la clé, les deux prix, le secret du webhook), aucune page de paiement ne s'ouvre (503).
- **Le client Stripe** est un petit client REST figé sur une version de l'API (`2025-03-31.basil`), sans la
  bibliothèque de Stripe. Les essais le simulent : aucune clé réelle, aucun appel réseau, un secret de webhook jetable.

### A.5 Les données (V141)

`organizations` gagne `stripe_customer_id` et `stripe_subscription_id` (uniques), `subscription_status` (le statut tel
que Stripe l'écrit, sans liste fermée), `subscription_interval` (`MONTH` ou `YEAR`, d'après le prix) et `renews_at` (le
prochain renouvellement, vide sinon) ; `stripe_events` note les événements traités ; `stripe_checkouts`, la dernière page
de paiement de chaque personne, effacée avec son compte ; `stripe_erasures`, ce qui reste à effacer chez Stripe après
une purge (le client, l'abonnement, et la dernière page, `stripe_checkout_session_id`). `plan`, `seats` et
`paid_until` gardent leur sens de V138. V141 a changé pendant les deux tours de relecture : une base de développement
ou d'essai qui l'a déjà prise est à recréer. Voir [[Dictionnaire_Donnees]] §4.5.

### A.6 La mise en route en mode test, pour le CEO

Le pas à pas complet est l'étape 11 du guide `ops/cloud/README.md` (dépôt de code), écrit pour Windows et PowerShell.
En bref :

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

Tant que l'app ne sait pas ajouter quelqu'un à une équipe (la PR 5), ces réglages restent hors de `.env.cloud` : une
personne seule paierait des sièges que personne d'autre ne peut prendre. Le backend les lit au démarrage :
`.\scripts\docker.ps1 rebuild backend` sur le poste ;
`docker compose -f docker-compose.cloud.yml --env-file .env.cloud up -d backend` sur le serveur.

**Dans le tableau de bord, en mode test** :

1. le produit Équipe et ses deux prix récurrents, en euros, par unité (un siège), hors taxes, le même comportement
   fiscal sur les deux (Exclusive) : 12,00 € par mois et 120,00 € par an. Le journal du backend dit au démarrage
   « Team prices read at Stripe », ou ce qui ne va pas ;
2. le portail client : changer de moyen de paiement, voir les factures, passer d'un prix à l'autre du produit, résilier
   en fin de période ; pas de changement de quantité, que TaskForce vérifie contre les membres ;
3. Billing, Revenue recovery, Retries : les relances en 2 semaines au plus (le réglage de Stripe : jusqu'à 8 relances en
   2 semaines), puis « Cancel the subscription » quand elles échouent toutes : la grâce de l'équipe est de 14 jours ;
4. sur le serveur seulement, le webhook `https://api.<domaine>/api/stripe/webhook`, avec les six événements de A.3 et la
   version d'API `2025-03-31.basil`.

**Sur le poste**, la CLI Stripe, que le CEO connecte à son compte de test (`stripe login`), relaie les webhooks. Sous
Windows, elle s'appelle par son chemin (`& "$env:LOCALAPPDATA\stripe-cli\stripe.exe" listen ...`, sur une ligne, avec
les six événements séparés par des virgules). Son secret va dans `STRIPE_WEBHOOK_SECRET` de `.env.dev`. La licence
demande aussi une clé : `ENV_FILE=.env.dev bash ops/cloud/license-key.sh`, dans Git Bash, puis l'app desktop lancée
depuis les sources avec, en PowerShell, `$env:TF_DESKTOP_LICENSE_KEYS` (la clé publique affichée),
`$env:TF_DESKTOP_WEB_URL`, `$env:TF_DESKTOP_API_URL` et un `$env:TF_DESKTOP_USER_DATA` à part de l'app installée.

**L'essai de bout en bout** (fait par le CEO le 23/12/2026 : 7 événements, tous à 200 ; l'offre mensuelle de 2 sièges,
renouvelée au 23/01/2027 ; l'annuelle au 23/12/2027 ; la résiliation vide `renews_at` et met `paid_until` à la fin de
la période) :

1. dans l'app, Upgrade to Team : mensuel, 2 sièges, un nom d'équipe ;
2. sur la page de Stripe, la carte `4242 4242 4242 4242`, une date future, un CVC quelconque : `stripe listen` montre
   les événements, chacun à 200, et la page de retour propose « Return to TaskForce » ;
3. en une dizaine de secondes, le dialogue dit « Your team plan is active », et la carte « Renews monthly on » ;
4. Manage subscription ouvre le portail et sa facture ; passer à l'annuel, puis résilier : la carte dit « Ends on » ;
5. l'avis en haut de la fenêtre vient deux semaines avant cette fin (pour le voir tout de suite, fixer la fin à moins
   de deux semaines dans le tableau de bord, puis relancer l'app) ; un paiement qui échoue donne un avis d'alerte, qui
   demande au propriétaire de mettre à jour la carte.

**Avant le mode réel**, deux réglages que le mode test ne montre pas, et que les réseaux de cartes demandent quand un
essai devient un paiement (payer pendant un essai ou une offre donnée) : le rappel avant la fin d'un essai, dans les
réglages des e-mails de facturation (Stripe l'envoie 7 jours avant, jamais en mode test), et un libellé de relevé
abrégé de 10 caractères au plus (par exemple `TASKFORCE`), pour que `* TRIAL OVER` tienne dans les 22 caractères du
relevé. Une offre donnée à la main dure 366 jours au plus, loin des deux ans que Stripe permet pour une fin d'essai.

### A.7 Pour la suite

- **Obligatoire avant les vrais paiements (R1, en tête de la PR 5)** : la purge d'un compte et l'abonnement qui crée
  une équipe à son arrivée (`created()`) prennent le verrou de la ligne du compte, au début de chacune et dans le même
  ordre partout ; le journal écrit une erreur quand le client Stripe d'un compte effacé est gardé. L'essai fait courir
  les deux transactions pour de vrai, sans les simuler. Aucune clé Stripe de production avant ce correctif. La phrase
  de la politique de confidentialité sur la dernière page de paiement n'est tout à fait exacte qu'avec lui.
- **La PR 5** (l'équipe) : avec des équipes, les appels authentifiés de la coque devraient se compter par session
  plutôt que par adresse, pour qu'une équipe derrière une même adresse ne se partage pas la limite.
- **Le montant sur la carte payée** : la carte dit le rythme, pas le montant. Le montant juste est celui de la prochaine
  facture de Stripe (TVA, prorata, remises), pas les sièges fois le prix du jour, qu'un abonnement sur un ancien prix
  ne paie pas : à lire chez Stripe le jour où la carte le dira.
- **Le nom du propriétaire** pour un membre : la licence ne le porte pas ; à ajouter avec les invitations.
- **Rejoindre une équipe** (PR 5) doit fermer la page de paiement que la personne a encore ouverte, comme la purge le
  fait. D'ici là, une page payée après avoir rejoint une équipe, admin ou membre, ne se relie à rien et s'arrête chez
  Stripe.
- **La limite de la route des prix**, avec la limite par session de la PR 5.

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
