---
id: registre-traitements-rgpd
title: Registre des traitements de données personnelles — Art. 30 RGPD
doc_type: rgpd
statut: valide
version: 1.0
date: "05/07/2026"
auteur: Pierre MICHEL
tags: [rgpd, registre, traitements, donnees-personnelles, art30, conformite, memoire, rncp, soutenance]
---

# 📋 Registre des traitements de données personnelles — Article 30 RGPD

> Registre des activités de traitement, conformément à l'**Art. 30 du RGPD**.
> Toutes les données listées sont dérivées des migrations Flyway (V1–V56) et du code réel
> (`GdprService`, `UserRepository`, migrations DB). Rien n'est inventé.
>
> **Responsable du traitement** : Pierre MICHEL — pierre.michel.work@gmail.com  
> **Contexte** : projet pédagogique RNCP Metz Numeric School 2025-2026 (SaaS de gestion de projet)  
> **Base légale générale** : Exécution d'un contrat (Art. 6.1.b) · Intérêt légitime (Art. 6.1.f) · Obligation légale (Art. 6.1.c)

---

## Traitement n°1 — Gestion des comptes utilisateurs

| Champ | Valeur |
|---|---|
| **Finalité** | Création et gestion du compte, authentification, identification dans l'application |
| **Base légale** | Exécution du contrat (Art. 6.1.b) |
| **Catégories de personnes** | Utilisateurs inscrits (OWNER, ADMIN, MEMBER) |
| **Données collectées** | `email` · `display_name` · `avatar_url` · `keycloak_id` · `is_active` · `created_at` · `plan_type` |
| **Source** | Saisie directe à l'inscription + OTP (V6 `otp_verification`) |
| **Durée de conservation** | Durée de vie du compte · Anonymisation à la demande (`GdprService.deleteMyAccount`) |
| **Destinataires** | Keycloak (identité) · Backend Spring Boot (sessions) |
| **Transferts hors UE** | Keycloak auto-hébergé (pas de transfert) |
| **Mesures de sécurité** | Hash bcrypt Keycloak · JWT **RS256 (OIDC Keycloak)** · Rate limiting · OTP |
| **Preuve** | `V1__init_schema.sql` · `V2__auth_and_subscriptions.sql` · `GdprService` |

---

## Traitement n°2 : facturation de l'offre Équipe par Stripe (23/12/2026)

La facturation V1 (forfaits par personne, payés à l'inscription) a été retirée le 16/10/2026 (ADR-016) ; ses tables
(`subscriptions`, `subscription_history`) et les identifiants Stripe de `users` restent en base sans que rien ne les
lise, et l'effacement d'un compte efface ces derniers. Le traitement d'aujourd'hui est celui de l'offre Équipe de l'app
desktop ([[Systeme_Paiement_Stripe]], partie A).

| Champ | Valeur |
|---|---|
| **Finalité** | Faire payer l'offre Équipe (les prix posés chez Stripe, pour l'instant 12 € HT par siège et par mois, ou 120 € HT par an) et tenir l'offre de l'équipe à jour d'après son abonnement Stripe |
| **Base légale** | Exécution du contrat (Art. 6.1.b) · Obligation légale comptable (Art. 6.1.c), pour les factures que Stripe tient |
| **Catégories de personnes** | Le propriétaire d'une équipe payée, seul payeur ; les membres en reçoivent l'offre (traitement n°10) |
| **Données collectées** | Sur l'équipe (V141) : `stripe_customer_id` · `stripe_subscription_id` · `subscription_status` · `subscription_interval` · `renews_at` ; la dernière page de paiement de chaque personne (`stripe_checkouts` : l'identifiant de la session Stripe et son heure, effacés avec le compte) ; après l'effacement du payeur, ses seuls identifiants Stripe, le temps que Stripe efface le client (`stripe_erasures`), et, après l'effacement de toute personne, l'identifiant de sa dernière page de paiement, le temps que Stripe la ferme ; les événements de Stripe traités (`stripe_events` : identifiant, type, date de réception, sans leur contenu). La carte reste chez Stripe, et l'adresse de facturation et le numéro de TVA quand Stripe les demande (avec la TVA automatique) |
| **Source** | Stripe Checkout et le portail client, ouverts depuis l'app desktop par le propriétaire ; les webhooks de Stripe (6 événements), signés |
| **Durée de conservation** | Les identifiants vivent avec l'équipe (traitement n°10) et la quittent avec le compte du propriétaire ; ceux d'un payeur effacé, jusqu'à ce que Stripe ait effacé son client (une demande par heure) ; les événements, 30 jours (`StripeEventRetention`). Les factures sont tenues par Stripe, durée légale des pièces comptables (10 ans en France) |
| **Destinataires** | Stripe (prestataire de paiement) : l'adresse e-mail du payeur à son premier paiement, l'identifiant de son compte ou de l'équipe, le nom de l'équipe et les sièges |
| **Transferts hors UE** | Les sociétés européennes de Stripe sont en Irlande (Stripe Technology Company Limited a la responsabilité première des données hors des Amériques, Centre de confidentialité de Stripe) ; Stripe peut traiter les données hors de l'UE, notamment aux États-Unis et en Inde, sous les garanties de sa politique de confidentialité (EU-US Data Privacy Framework, clauses contractuelles types de la Commission ; lue le 23/12/2026) |
| **Mesures de sécurité** | Signature HMAC des webhooks, vérifiée avant tout · chaque événement compté une fois · clé et secret dans l'environnement du serveur · aucune donnée de carte chez TaskForce · seul le propriétaire ouvre Checkout et le portail, avec la session de son poste, que la page ne voit jamais |
| **Preuve** | `V141__team_subscriptions.sql` · `StripeWebhookService` · `TeamBilling` · `ErasedPayerSubscriptions` · `GdprService` (effacement, export `team` avec `renewsAt`, et, pour le propriétaire, les identifiants Stripe et le statut de l'abonnement) |

---

## Traitement n°3 — Données de travail collaboratif (contenu métier)

| Champ | Valeur |
|---|---|
| **Finalité** | Permettre la collaboration (gestion de projets, issues, pages, discussions, chat) |
| **Base légale** | Exécution du contrat (Art. 6.1.b) |
| **Catégories de personnes** | Membres des workspaces |
| **Données collectées** | Contenu des issues (titre, description, commentaires) · pages wiki · messages de discussion · messages de chat · pièces jointes (MinIO) · worklogs (temps saisi) |
| **Source** | Création directe par les utilisateurs |
| **Durée de conservation** | Durée de vie du workspace · Suppression en cascade à la fermeture du workspace (ON DELETE CASCADE) |
| **Destinataires** | Membres du même workspace (isolation multi-tenant garantie par `WorkspaceAccessInterceptor`) |
| **Transferts hors UE** | Stockage : aucun (VM/Render EU Frankfurt). Traitement IA : aucun par défaut (modèle local Ollama) ; si le provider Groq est activé, le contexte de tâche soumis à l'IA est transféré aux USA (Groq, Inc.) sous CCT/DPF — cf. traitement n°8 |
| **Mesures de sécurité** | Isolation `workspace_id` · RBAC · TLS · Pas d'accès inter-workspace |
| **Preuve** | `V15__projects.sql` · `V16__issues.sql` · `V25__pages.sql` · `V27__discussions.sql` · `V28__chat.sql` · `V29__attachments.sql` · `V47__issue_worklogs.sql` |

---

## Traitement n°4 — Profils de compétences membres (Smart Assign)

| Champ | Valeur |
|---|---|
| **Finalité** | Automatisation de l'assignation des tâches (Smart Assign) — analyse des compétences déclarées et de la disponibilité |
| **Base légale** | Intérêt légitime (Art. 6.1.f) — optimisation de la gestion de projet |
| **Catégories de personnes** | Membres des workspaces avec profil renseigné |
| **Données collectées** | `skills_json` (compétences déclarées) · `seniority` · `capacity_hours_per_week` · `profile_text` · `growth_enabled` · `growth_target_skills` · `embedding` (vecteur pgvector 384d — représentation mathématique) |
| **Source** | Saisie directe + calcul automatique (`SmartAssignService`, `MemberSkillProfileService`) |
| **Durée de conservation** | Durée de vie du workspace ou du membership |
| **Destinataires** | Backend (calcul Smart Assign). **Par défaut : modèle local Ollama/Qwen auto-hébergé — aucun tiers.** Groq, Inc. (USA) **seulement si le provider Groq est activé** (`GROQ_API_KEY`, cf. `ai-service/app/config.py` `use_groq`) : reçoit alors le contexte de la tâche pour l'inférence (libellés/métriques des candidats), pas de PII directes. Les embeddings (pgvector) restent calculés en local dans tous les cas |
| **Transferts hors UE** | **Aucun par défaut** (inférence locale Ollama). Si le provider Groq est activé → **Groq, Inc. (USA)** reçoit le contexte de la tâche (pas de PII directes) sous **clauses contractuelles types (CCT)** ou **EU-US Data Privacy Framework** |
| **Mesures de sécurité** | Accès restreint aux membres du workspace · `embedding` non exposé en API |
| **Preuve** | `V33__member_skill_profiles.sql` · `V44__member_skill_capacity_seniority.sql` · `V46__member_growth_objectives.sql` |

---

## Traitement n°5 — Journal d'audit (traçabilité sécurité/RGPD)

| Champ | Valeur |
|---|---|
| **Finalité** | Traçabilité des actions sensibles (sécurité, conformité RGPD, imputabilité) |
| **Base légale** | Obligation légale / Intérêt légitime (Art. 6.1.c / 6.1.f) |
| **Catégories de personnes** | Tous les utilisateurs ayant effectué des actions auditées |
| **Données collectées** | `actor_user_id` · `action` · `entity_type/id` · `details` · `ip_address` · `created_at` |
| **Actions tracées** | login · changement de rôle · suppression · export RGPD (`GDPR_EXPORT`) · effacement (`GDPR_DELETE`) · redistribution |
| **Source** | Hooks applicatifs (`AuditService.record()`) |
| **Durée de conservation** | `ON DELETE SET NULL` (le log survit à l'anonymisation de l'utilisateur) — durée de conservation à définir en prod |
| **Destinataires** | Responsable du traitement (via `GET /api/audit`) · SigNoz (logs) |
| **Transferts hors UE** | Aucun |
| **Mesures de sécurité** | Table immuable (pas d'UPDATE/DELETE via l'API) · Accès restreint OWNER |
| **Preuve** | `V48__audit_log.sql` · `AuditService.java` |

---

## Traitement n°6 — Demandes de contact Enterprise (leads sales)

| Champ | Valeur |
|---|---|
| **Finalité** | Traitement des demandes de contact pour le plan Enterprise (prospection commerciale) |
| **Base légale** | Intérêt légitime (Art. 6.1.f) — suivi commercial |
| **Catégories de personnes** | Prospects ayant rempli le formulaire Enterprise |
| **Données collectées** | `full_name` · `email` · `team_size` · `message` (chiffré AES-256-GCM) · `status` · `notes` (chiffrées) · `contacted_at` · `converted_at` |
| **Source** | Formulaire de contact Enterprise (`/api/sales/inquiry`) |
| **Durée de conservation** | Durée de vie de la relation commerciale + délai légal |
| **Destinataires** | Équipe commerciale (accès `assigned_to`) |
| **Transferts hors UE** | Aucun |
| **Mesures de sécurité** | Chiffrement AES-256-GCM colonnes `message` + `notes` (`EncryptedStringConverter`) |
| **Preuve** | `V9__create_enterprise_inquiries_table.sql` · `V11__add_audit_columns_to_enterprise_inquiries.sql` · `EncryptedStringConverter` |

---

## Traitement n°7 — Tokens OAuth / intégrations (GitHub, Slack)

| Champ | Valeur |
|---|---|
| **Finalité** | Permettre les intégrations avec GitHub (liens PR/commits) et Slack (notifications) |
| **Base légale** | Exécution du contrat / Consentement (Art. 6.1.b / 6.1.a) |
| **Catégories de personnes** | Membres ADMIN/OWNER ayant activé une intégration |
| **Données collectées** | `access_token` (OAuth) · `meta` (login GitHub, team_id Slack) · `installed_by` |
| **Source** | Flux OAuth (GitHub/Slack callbacks) |
| **Durée de conservation** | Durée de vie de l'intégration (révocable) |
| **Destinataires** | GitHub API · Slack API (services tiers) |
| **Transferts hors UE** | GitHub Inc. (USA) · Slack Technologies (USA) — DPA respectifs |
| **Mesures de sécurité** | Token stocké en DB (chiffrement volume cible en prod) · Pas d'exposition API |
| **Preuve** | `V30__integrations.sql` · `GitHubIntegrationService` · `SlackIntegrationService` |

---

## Droits des personnes exercés via l'application

| Droit RGPD | Article | Implémentation | Preuve |
|---|---|---|---|
| **Portabilité** | Art. 20 | `GET /api/gdpr/export` → JSON (profil, memberships, skillProfiles, worklogs ; depuis le 22/12/2026, l'équipe : `team`) | `GdprService.exportMyData` |
| **Effacement / oubli** | Art. 17 | `DELETE /api/gdpr/delete-account` → anonymisation + révocation tokens | `GdprService.deleteMyAccount` |
| **Accès** | Art. 15 | Export JSON = accès complet aux données | `GdprService.exportMyData` |
| **Rectification** | Art. 16 | Modification profil via `PUT /api/users/me` | `UserService` |
| **Opposition Smart Assign** | Art. 21 | Profil de compétences facultatif | `MemberSkillProfileService` |

**Données anonymisées à l'effacement** (code réel `GdprService.deleteMyAccount`) :
- `email` → `deleted-{id}@anonymized.invalid`
- `display_name` → `null`
- `avatar_url` → `null`
- `stripe_customer_id` → `null`
- `stripe_subscription_id` → `null`
- `plan_status` → `CANCELED`
- l'équipe payée dont la personne est propriétaire : ses identifiants Stripe et son statut → `null`, `renews_at` →
  `null` (l'équipe garde la période déjà payée, sans renouvellement), et la purge note dans sa transaction ce qu'il
  faut effacer chez Stripe (`stripe_erasures`) : une fois la purge validée, le client est effacé chez Stripe, qui
  retire la carte et arrête l'abonnement (`ErasedPayerSubscriptions`) ; un échec se retente toutes les heures, et
  la ligne part dès que Stripe l'a fait
- la dernière page de paiement de la personne, propriétaire ou non : effacée de `stripe_checkouts`, et notée dans
  `stripe_erasures` pour être fermée chez Stripe, où elle se paierait encore ; payée, le client qu'elle a créé
  s'efface aussi, sauf si une équipe paie encore par son abonnement
- `is_active` → `false`
- Refresh tokens → révoqués (`jwtService.revokeAllUserTokens`)

> ⚠️ **Gap connu** : la suppression du compte Keycloak associé n'est pas encore automatisée
> (commentaire dans `GdprService.deleteMyAccount` — côté IdP, l'accès est déjà coupé via
> `isActive=false` + tokens révoqués). → [[Roadmap_Backlog]] TF-RGPD-003.

---

## Traitement n°8 — Assistance par modèle de langage (Cortex, spécifications, décisions)

| Champ | Valeur |
|---|---|
| **Finalité** | Génération de spécifications d'issue, briefs de décision, réponses de l'assistant, classement des candidats au smart-assign |
| **Base légale** | Exécution du contrat (Art. 6.1.b) — fonctionnalité du service souscrit |
| **Catégories de personnes** | Membres d'un workspace dont le contenu de travail est soumis au modèle |
| **Données transmises** | Titre et description d'issue, libellés, noms d'affichage des candidats, métriques de charge. **Pas de mot de passe, ni jeton, ni donnée de paiement** |
| **Source** | Contenu saisi par les utilisateurs dans l'application |
| **Durée de conservation** | **Aucune conservation par le modèle** : l'inférence est sans état, rien n'est réutilisé pour un entraînement |
| **Destinataires** | **Par défaut : aucun tiers.** Le modèle (Qwen3 via Ollama) est **auto-hébergé** ; l'application ne parle qu'à `ai-service`, qui parle au modèle local. **Provider optionnel : Groq, Inc. (USA)** — activé seulement si `GROQ_API_KEY` est configuré (cf. `ai-service/app/config.py` `use_groq`) ; reçoit alors le contexte de la tâche pour l'inférence (pas de mot de passe, jeton ni donnée de paiement) |
| **Transferts hors UE** | **Aucun par défaut** (modèle local). Si le provider Groq est activé → **Groq, Inc. (USA)** sous **CCT** ou **EU-US Data Privacy Framework** |
| **Mesures de sécurité** | Passerelle interne unique (`AiGatewayClient` → `ai-service`), jamais d'appel direct depuis les services métier · quotas par compte (`AiMeter`) · dégradation en repli déterministe si le modèle est injoignable |
| **Preuve** | `LlmConfig` · `AiGatewayClient` · `ai-service/app/services/ollama_gateway.py` · `SmartAssignService` (repli `java-fallback`) |

> **Point notable pour la conformité.** Par défaut, le modèle de langage est **auto-hébergé** (Qwen
> via Ollama) : aucune donnée de travail ne quitte le périmètre maîtrisé pour alimenter un service
> d'IA externe — c'est le mode par défaut et l'argument le plus fort du registre.
>
> **Provider tiers optionnel (décision du 16/08/2026).** Un provider hébergé, **Groq, Inc. (USA)**,
> peut être activé (bascule automatique sur présence de `GROQ_API_KEY` — cf. `ai-service/app/config.py`
> `use_groq`) pour faire tourner le chat sur une petite VM sans GPU local. **Il reste désactivé par
> défaut.** Lorsqu'il est activé, le contexte de tâche est transféré aux USA sous CCT/DPF ; les
> embeddings (pgvector) restent en local dans tous les cas. **Anthropic et OpenAI ne sont pas utilisés.**

---

## Traitement n°9 — Mesure d'audience (site vitrine et application)

| Champ | Valeur |
|---|---|
| **Finalité** | Mesure d'audience du site vitrine et de l'application : pages consultées, provenance, type d'appareil. Sert à évaluer le référencement, l'intérêt suscité par les pages produit et l'usage de l'application pour l'améliorer |
| **Base légale** | **Consentement (Art. 6.1.a)** — l'outil dépose des cookies/identifiants ; il n'est chargé qu'après opt-in explicite du visiteur |
| **Catégories de personnes** | Visiteurs du site vitrine (non authentifiés) et utilisateurs de l'application ayant consenti |
| **Données collectées** | URL de la page, référent, type d'appareil, navigateur, pays (dérivé de l'IP côté PostHog, non stockée en clair), identifiant de dispositif/session PostHog, évènements de navigation (`$pageview`). **Aucune donnée collectée avant consentement** |
| **Source** | Navigation, **uniquement après consentement analytics** |
| **Durée de conservation** | Selon la rétention configurée sur le projet PostHog EU (statistiques d'usage, non finalisées à des fins de profilage publicitaire) |
| **Destinataires** | **PostHog (PostHog Inc.), offre EU Cloud** — données hébergées dans l'UE (Francfort). Éditeur de droit américain, transfert encadré (cf. sous-traitants) |
| **Transferts hors UE** | **Aucun transfert de données** : l'ingestion et le stockage se font sur `eu.i.posthog.com` (UE). L'accès potentiel de l'éditeur US est encadré par le DPA/CCT PostHog |
| **Mesures de sécurité** | **Consentement préalable (opt-in)**, aucun cookie/traceur avant l'acceptation · révocable à tout moment (« Manage cookies » → `opt_out_capturing`) · clé projet publique write-only (`phc_...`) · host forcé sur l'UE · rien n'est émis sans clé (no-op) |
| **Preuve** | **Landing** : `landing-page/src/lib/analytics.ts` + `src/lib/consent.ts` + `src/components/site/CookieConsent.tsx`. **App** : `frontend/components/analytics/posthog-provider.tsx` + `lib/analytics/consent.ts` + `components/common/cookie-consent.tsx` |

> **Pourquoi PostHog EU avec un bandeau de consentement, et pas l'ancien traceur exempté.**
> Le site utilisait auparavant un plan pour un traceur auto-hébergé cookieless (Umami), exempté de
> consentement par la CNIL car il ne déposait aucun identifiant persistant. Ce plan est **retiré**
> (`AudienceTracking.astro` supprimé) au profit de **PostHog en offre EU Cloud** (décision CEO), qui
> apporte une vraie analyse produit mais **dépose des cookies/identifiants** : le consentement
> préalable redevient donc **obligatoire**. C'est ce que fait le bandeau à catégories déployé sur
> l'app (v0.32.0) et la landing (v0.33.0) : la catégorie **Analytics** est en opt-in, décochée par
> défaut, et rien n'est chargé tant qu'elle n'est pas acceptée.
>
> **Le choix de l'offre EU reste guidé par la même logique que partout ailleurs ici** : garder les
> données dans l'UE (aucun transfert hors UE), comme l'IA **locale par défaut** (Ollama) et le
> provider tiers (Groq) **optionnel et inactif par défaut**. La première clé fournie était sur la
> région US (rejetée par l'endpoint EU) ; une organisation **EU** a été recréée pour garantir la
> résidence des données en UE.

---

## Traitement n°10 : équipes et licences du service en ligne (22/12/2026)

| Champ | Valeur |
|---|---|
| **Finalité** | Donner à une équipe son offre (un essai, une offre donnée à la main pour le pilote, une offre payée par Stripe : traitement n°2) et signer pour l'app desktop de chaque membre la licence qui la dit |
| **Base légale** | Exécution du contrat (Art. 6.1.b) |
| **Catégories de personnes** | Les membres d'une équipe qui a une offre ; une personne seule n'en a pas besoin |
| **Données collectées** | L'équipe : `name`, `plan`, `seats`, `paid_until` (fin de l'offre) ; chaque membre : son compte (`user_id`) et son `role`, le propriétaire étant le membre `OWNER`. La licence, signée à chaque demande, n'est pas gardée sur le serveur ; elle porte l'identifiant du compte, l'équipe, le rôle, l'offre et ses dates, et l'empreinte de la session du poste, jamais l'adresse e-mail |
| **Source** | `ops/cloud/grant-license.sh` sur le serveur (offre donnée à la main), ou l'abonnement Stripe de l'équipe (traitement n°2) |
| **Durée de conservation** | Jusqu'à 90 jours après la fin de l'offre, effacée la nuit suivante (`TeamRetention`). À l'effacement d'un compte, la personne quitte son équipe ; une équipe qu'elle possède passe à son membre le plus ancien, un admin d'abord, et une équipe sans personne d'autre est effacée |
| **Destinataires** | Le service en ligne ; la licence va à l'app desktop du membre, sur son poste (`license.json`, et `license-ended.json` quand le service ne la rend plus, pour dire que l'offre a pris fin ; les deux s'effacent quand le compte se détache du poste) |
| **Transferts hors UE** | Gardées en France, sur le serveur du service en ligne (Oracle, Paris ou Marseille) ; les requêtes passent par Cloudflare, comme toutes celles du service (`ops/cloud/README.md`, politique de confidentialité) |
| **Mesures de sécurité** | Licence liée à la session du poste (empreinte SHA-256), sans adresse e-mail ; ses fichiers sur le poste ne sont lisibles que par leur propriétaire hors de Windows ; clé privée tirée sur le serveur et lue dans une variable d'environnement ; la copie des données ne donne pas les autres membres |
| **Preuve** | `V138__organizations_and_licenses.sql` · `V141__team_subscriptions.sql` · `LicenseIssuer` · `TeamRetention` · `GdprService` (export `team`, effacement) · `ops/cloud/check-service.sh` |

---

## Synthèse des sous-traitants (Art. 28)

| Sous-traitant | Pays | Données transmises | Garantie |
|---|---|---|---|
| **Keycloak** (auto-hébergé) | EU (VM école / Render Frankfurt) | Credentials, keycloakId | Auto-hébergé — pas de tiers |
| **Stripe** | Irlande pour l'Europe ; peut traiter aux États-Unis, en Inde et ailleurs | Le payeur d'une équipe : son adresse e-mail, l'identifiant de son compte ou de l'équipe, le nom de l'équipe, les sièges et les montants ; sa carte, et son adresse et son numéro de TVA quand Stripe les demande, saisis chez Stripe | DPA Stripe ; EU-US DPF et CCT pour les transferts |
| **Groq, Inc.** *(optionnel)* | USA | Contexte de tâche pour l'inférence (pas de PII directes) — **seulement si `GROQ_API_KEY` est configuré** | **Sous-traitant OPTIONNEL** ; par défaut IA locale → aucun transfert. Si activé : **DPA** + **CCT** ou EU-US DPF |
| **GitHub Inc.** | USA | OAuth token, meta workspace | DPA GitHub (SCCs) |
| **Slack Technologies** | USA | OAuth token, channel meta | DPA Slack (SCCs) |
| **PostHog, Inc.** *(EU Cloud)* | **EU (Francfort)** ; éditeur USA | Évènements d'audience (pages vues, appareil, pays dérivé) — **uniquement après consentement** | Hébergement **UE** (`eu.i.posthog.com`, aucun transfert hors UE) + **consentement préalable** (opt-in) + DPA PostHog (SCCs, à signer → TF-RGPD-010) |
| **Cloudflare (Turnstile)** *(optionnel)* | USA / mondial | **Adresse IP** + signaux navigateur du visiteur (anti-robot à l'inscription) — **seulement si `security.turnstile.secret-key` est configuré** | **Sous-traitant OPTIONNEL** (processeur de sécurité) ; inactif tant que la clé n'est pas fournie (repli sur le défi signé maison, sans tiers). Si activé : **DPA Cloudflare** + **CCT/DPF** |
| **MinIO** (auto-hébergé) | EU (VM école / Render Frankfurt) | Fichiers uploadés | Auto-hébergé |
| **Ollama / Qwen3** (auto-hébergé) | EU / poste de développement | Contenu d'issue soumis à l'inférence | Auto-hébergé — **aucun tiers, aucun transfert** |

> **Mise à jour du 16/08/2026.** Groq est **réintroduit comme provider IA OPTIONNEL** (et non plus
> « retiré »). L'`ai-service` bascule le chat (smart-assign, Cortex, orchestration) sur **Groq, Inc.
> (USA)** uniquement lorsque `GROQ_API_KEY` est configuré, sinon il reste sur le modèle local Ollama
> — bascule automatique par détection de la clé (`ai-service/app/config.py`, propriété `use_groq`).
> Groq figure donc de nouveau au registre, mais **comme sous-traitant conditionnel** : aucun transfert
> tant que la clé n'est pas fournie. **Anthropic et OpenAI ne sont pas utilisés.** Un registre doit
> déclarer le transfert **possible** sans le présenter comme systématique — d'où la mention
> « optionnel » portée partout ci-dessus.

### Application des durées de conservation

**Mise à jour du 22/07/2026.** Les durées de conservation étaient jusqu'ici **déclarées mais jamais
appliquées** : les méthodes de purge existaient sans être cadencées, les seuls `@Scheduled` du
projet portant sur les alertes métier (échéances, surcharge). `RetentionScheduler` comble ce vide.

| Donnée | Échéance appliquée | Preuve |
|---|---|---|
| Codes OTP | Expirés depuis plus de 7 jours | `OtpService.cleanupExpiredOtps()` |
| States OAuth | Dès l'expiration (jeton anti-CSRF à usage unique) | `OAuthStateRepository.deleteByExpiresAtBefore` |
| Invitations sans suite | Expirées depuis plus de 30 jours (`taskforce.retention.invitation-grace-days`) | `WorkspaceInvitationRepository.deleteStaleInvitations` |
| Équipes et leurs membres (22/12/2026) | 90 jours après la fin de leur offre, à la même heure (`taskforce.retention.cron`) | `TeamRetention` · `OrganizationRepository.deleteEndedBefore` |
| Inscriptions par GitHub ou Google jamais confirmées (27/12/2026, en ligne) | La nuit qui suit leurs 24 premières heures, dans Keycloak, si le compte n'a ni mot de passe ni place dans TaskForce | `UnfinishedSignUpRetention` · `UnfinishedSignUpRetentionTest` |

Le job tourne quotidiennement à 03:30 (`taskforce.retention.cron`), décalé des jobs d'alerte de
08:00 et 08:30. Chaque purge est isolée des autres : un incident sur une table ne gèle pas la
rétention entière. Preuve : `RetentionScheduler.java` + `RetentionSchedulerTest` (6 cas).

Ces trois traitements ont en commun de **porter leur propre date d'expiration**. Les purger une fois
expirés n'invente aucune politique de conservation : cela applique l'échéance que la donnée déclare
déjà. L'invitation est le cas le plus sensible des trois — elle porte l'adresse d'une personne qui
n'est jamais devenue utilisatrice.

#### Reste ouvert — durée de conservation du journal d'audit

Le traitement n°5 porte la mention « durée à définir en prod », et sa table est déclarée
**immuable**. Fixer cette durée relève du **responsable de traitement**, pas du développeur :
la trancher dans le code reviendrait à inventer une politique et à contredire une mesure de
sécurité annoncée au registre. Le journal d'audit est donc **volontairement hors du périmètre**
de `RetentionScheduler`, et la décision reste à prendre avant une exploitation réelle.

---

> 🔗 [[PSSI]] §4 (protection données) — [[Auth_Autorisation]] §7 (secrets) —
> [[Plan_Securisation_SSDLC]] (S-SDLC) — [[Problemes_Connus]] (PC-019) —
> [[Roadmap_Backlog]] (TF-RGPD-001→006)
