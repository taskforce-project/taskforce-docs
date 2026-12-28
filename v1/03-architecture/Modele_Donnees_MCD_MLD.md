---
id: modele-donnees
title: "Modèle de données : MCD / MLD (MERISE)"
doc_type: reference
statut: active
version: 2.0
date: "28/12/2026"
auteur: Pierre MICHEL
tags: [architecture, donnees, mcd, mld, merise, erd, postgresql, flyway, e8]
---

# Modèle de données : MCD / MLD (MERISE)

> **Livrable E8** (dossier de conception, compétences C8 et C9). Modèle entité-association de la
> base TaskForce.
>
> **Ce document est GÉNÉRÉ**, il ne se modifie pas à la main. Source de vérité : le schéma réel de
> PostgreSQL, obtenu par introspection d'`information_schema` après application des migrations
> Flyway. Aucune table ni relation n'est inventée : tout provient du schéma exécuté.
>
> Régénération : `node scripts/generate-schema-docs.mjs` (voir §5).

## 1. Périmètre et méthode

- **101 tables** métier (hors `flyway_schema_history`), **1082 colonnes**, **185 clés étrangères**.
- **138 migrations Flyway** appliquées avec succès.
- **MERISE** : le MCD (§3) décrit les domaines et leur poids ; le MLD (§4) est le schéma relationnel
  réel, table par table. Le MPD (physique) est PostgreSQL 18 avec l'extension pgvector.
- Diagrammes en **Mermaid**, rendus nativement par GitHub et Obsidian.

### Légende

| Marque | Signification |
|---|---|
| `PK` | Clé primaire |
| `FK` | Clé étrangère |
| `UK` | Contrainte d'unicité |
| `||--||` | Association obligatoire (colonne non nulle) |
| `||--o{` | Association facultative (colonne nullable) |

Chaque relation porte le nom de sa colonne porteuse et, le cas échéant, son comportement
`ON DELETE`. Ce comportement n'est pas cosmétique : c'est lui qui détermine si la suppression
d'un workspace emporte ses données ou si un journal d'audit survit à l'anonymisation d'un compte.

## 2. Conventions transverses

- Clés primaires techniques (`id`), auto-incrémentées ou UUID selon la table.
- Horodatage `created_at` et `updated_at` sur les entités auditables.
- Isolation multi-tenant : les tables métier portent un rattachement direct ou transitif au workspace.
- Les colonnes portant un secret sont chiffrées applicativement en AES-256-GCM avant persistance.

## 3. MCD : modèle conceptuel

Niveau **conceptuel** : les entités et leurs associations, sans détail technique. Le vocabulaire
est celui du cahier des charges, pas celui des tables, afin que le modèle reste lisible par le
demandeur. Les associations sont nommées par un verbe, conformément à MERISE.

```mermaid
erDiagram
  WORKSPACE ||--o{ PROJET : "contient"
  WORKSPACE ||--o{ EQUIPE : "organise"
  WORKSPACE ||--o{ UTILISATEUR : "réunit"
  WORKSPACE ||--o{ PAGE : "documente"
  EQUIPE }o--o{ UTILISATEUR : "regroupe"
  PROJET ||--o{ TACHE : "décompose en"
  PROJET ||--o{ CYCLE : "planifie"
  CYCLE }o--o{ TACHE : "cadence"
  UTILISATEUR ||--o| PROFIL_COMPETENCES : "possède"
  UTILISATEUR ||--o{ ABSENCE : "déclare"
  UTILISATEUR ||--o{ TACHE : "se voit affecter"
  UTILISATEUR ||--o{ NOTIFICATION : "reçoit"
  UTILISATEUR ||--o| ABONNEMENT : "souscrit"
  TACHE ||--o{ DECISION_AFFECTATION : "justifie"
  PROFIL_COMPETENCES ||--o{ DECISION_AFFECTATION : "pondère"
```

| Entité conceptuelle | Table support | Rôle |
|---|---|---|
| **UTILISATEUR** | `users` | Le collaborateur du cahier des charges |
| **WORKSPACE** | `workspaces` | Espace de travail d'une organisation |
| **EQUIPE** | `teams` | Regroupement de collaborateurs |
| **PROJET** | `projects` | Regroupement de tâches |
| **TACHE** | `issues` | L'unité de travail à répartir |
| **CYCLE** | `cycles` | Itération de travail bornée dans le temps |
| **PROFIL_COMPETENCES** | `member_skill_profiles` | Compétences, séniorité et capacité d'un collaborateur |
| **ABSENCE** | `member_leaves` | Indisponibilité déclarée, entrant dans le calcul de charge |
| **DECISION_AFFECTATION** | `assignment_events` | Trace d'une affectation et de son motif |
| **NOTIFICATION** | `notifications` | Alerte de surcharge ou d'échéance |
| **ABONNEMENT** | `subscriptions` | Plan souscrit par un utilisateur |
| **PAGE** | `pages` | Documentation collaborative |

Chaque entité conceptuelle est adossée à une table réelle, et ce rattachement est **vérifié à la
génération** : un concept sans support en base serait une invention, et le script refuserait de
produire le document.

### Répartition du schéma par domaine

Le passage au logique fait apparaître des tables de liaison, d'historisation et de configuration
qui n'ont pas d'existence conceptuelle. D'où l'écart entre 12 entités et
101 tables. Leur poids relatif dit où se concentre la complexité, et il correspond à
ce qu'on attend : le coeur métier des projets et des tâches est de loin le plus lourd.

| Domaine | Tables |
|---|:--:|
| 4.1 IAM et Workspace | 7 |
| 4.2 Projets et Issues (coeur métier) | 22 |
| 4.3 IA, affectation intelligente et graphe de connaissances | 19 |
| 4.4 Authentification et sécurité | 7 |
| 4.5 Facturation et licences | 7 |
| 4.6 Intégrations et communications | 13 |
| 4.7 Documentation, tableaux de bord, prospects et retours | 4 |
| 4.8 Délégation aux agents de code | 12 |
| 4.9 Règles du harnais, dossiers de Cortex et évaluations | 10 |
| **Total métier** | **101** |

## 4. MLD : schéma relationnel réel, par domaine

Chaque diagramme ne montre que les **colonnes porteuses de clés** (primaire, étrangère, unicité) :
au-delà, le rendu devient illisible. Le détail exhaustif des colonnes vit dans le
[dictionnaire de données](./Dictionnaire_Donnees.md), généré par le même script.

### 4.1 IAM et Workspace

Le socle multi-tenant. Toute donnée métier est rattachée à un workspace, et l'appartenance à un workspace conditionne l'accès.

**7 tables** : `users`, `workspaces`, `workspace_members`, `workspace_invitations`, `teams`, `team_members`, `companies`.

```mermaid
erDiagram
  users {
    int8 id PK
    varchar keycloak_id UK
    varchar email UK
    int8 company_id FK
    varchar stripe_customer_id UK
    varchar stripe_subscription_id UK
    varchar passkey_handle UK
  }
  workspaces {
    int8 id PK
    varchar slug UK
    int8 owner_id FK
    uuid uuid UK
  }
  workspace_members {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
    int8 invited_by FK
  }
  workspace_invitations {
    int8 id PK
    int8 workspace_id FK
    int8 invited_by FK
    varchar token UK
    int8 project_id FK
  }
  teams {
    int8 id PK
    int8 workspace_id FK
    int8 created_by FK
  }
  team_members {
    int8 id PK
    int8 team_id FK
    int8 user_id FK
  }
  companies {
    int8 id PK
  }
  companies ||--o{ users : "company_id / ON DELETE SET NULL"
  users ||--|{ workspaces : "owner_id / ON DELETE RESTRICT"
  workspaces ||--|{ workspace_members : "workspace_id / ON DELETE CASCADE"
  users ||--|{ workspace_members : "user_id / ON DELETE CASCADE"
  users ||--o{ workspace_members : "invited_by / ON DELETE SET NULL"
  workspaces ||--|{ workspace_invitations : "workspace_id / ON DELETE CASCADE"
  users ||--o{ workspace_invitations : "invited_by / ON DELETE SET NULL"
  projects ||--o{ workspace_invitations : "project_id / ON DELETE CASCADE"
  workspaces ||--|{ teams : "workspace_id / ON DELETE CASCADE"
  users ||--o{ teams : "created_by / ON DELETE SET NULL"
  teams ||--|{ team_members : "team_id / ON DELETE CASCADE"
  users ||--|{ team_members : "user_id / ON DELETE CASCADE"
```

### 4.2 Projets et Issues (coeur métier)

Le domaine que le cahier des charges décrit : les tâches, leur affectation, la charge et les compétences qui la conditionnent. Chaque texte qu'un agent peut lire dit d'où il vient (ADR-032, V140 et V142), par un niveau, du moins sûr au plus sûr : `TEXT` (un agent l'a écrit, un import l'a apporté, ou un modèle l'a rédigé depuis un tel texte), `TITLES` (un modèle l'a rédigé depuis des titres ou des noms seuls, dont l'un était marqué), `PEOPLE` (des personnes l'ont écrit). Seul le serveur le pose, et il ne descend jamais : une personne qui modifie un texte garde sa marque, et une approbation ne l'efface pas. Une issue le dit par `written_by_agent` (`TEXT`) et `text_from_titles` (`TITLES`), lus ensemble, et `imported_from` nomme l'outil d'où elle vient ; un commentaire par `written_by_agent` ; une ligne de liste à cocher et un projet par `origin`. `spec_draft_origin` garde le pire niveau des brouillons de spec rédigés depuis la dernière approbation : l'approbation le donne à ses copies (la note, la description, la liste à cocher), `TEXT` sans brouillon connu, puis le remet à null. Le run qui a écrit un texte (`text_written_by_run_id`, `written_by_run_id`) n'est posé que si le texte n'avait aucune marque d'agent ou portait déjà ce run ; sinon il est vidé. Sans clé étrangère : la mission de ce run ne compte pas ce qu'elle seule a écrit, toute autre mission le compte comme un contenu du dehors.

**22 tables** : `projects`, `project_members`, `project_teams`, `project_labels`, `project_favorites`, `issues`, `issue_statuses`, `issue_types`, `issue_comments`, `issue_activity`, `issue_checklist_items`, `issue_relations`, `issue_label_assignments`, `issue_worklogs`, `issue_sequence_counters`, `cycles`, `cycle_issues`, `attachments`, `member_leaves`, `member_skill_profiles`, `assignment_events`, `project_objectives`.

```mermaid
erDiagram
  projects {
    int8 id PK
    int8 workspace_id FK
    varchar identifier UK
    int8 created_by FK
  }
  project_members {
    int8 id PK
    int8 project_id FK
    int8 user_id FK
    int8 added_by FK
  }
  project_teams {
    int8 id PK
    int8 project_id FK
    int8 team_id FK
  }
  project_labels {
    int8 id PK
    int8 project_id FK
    varchar name UK
  }
  project_favorites {
    int8 id PK
    int8 user_id FK
    int8 project_id FK
  }
  issues {
    int8 id PK
    int8 project_id FK
    int4 sequence_number UK
    int8 status_id FK
    int8 type_id FK
    int8 assignee_id FK
    int8 reporter_id FK
    int8 parent_id FK
    int8 assignment_assigned_by_id FK
  }
  issue_statuses {
    int8 id PK
    int8 project_id FK
    varchar name UK
  }
  issue_types {
    int8 id PK
    int8 project_id FK
    varchar name UK
  }
  issue_comments {
    int8 id PK
    int8 issue_id FK
    int8 author_id FK
  }
  issue_activity {
    int8 id PK
    int8 issue_id FK
    int8 actor_id FK
  }
  issue_checklist_items {
    int8 id PK
    int8 issue_id FK
  }
  issue_relations {
    int8 id PK
    int8 source_id FK
    int8 target_id FK
    vector relation_type UK
    int8 created_by FK
  }
  issue_label_assignments {
    int8 issue_id PK
    int8 label_id PK
  }
  issue_worklogs {
    int8 id PK
    int8 issue_id FK
    int8 user_id FK
  }
  issue_sequence_counters {
    int8 project_id PK
  }
  cycles {
    int8 id PK
    int8 project_id FK
    varchar name UK
    int8 created_by FK
  }
  cycle_issues {
    int8 id PK
    int8 cycle_id FK
    int8 issue_id FK
    int8 added_by FK
  }
  attachments {
    int8 id PK
    int8 issue_id FK
    int8 uploaded_by FK
    varchar stored_key UK
  }
  member_leaves {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
  }
  member_skill_profiles {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
  }
  assignment_events {
    int8 id PK
    int8 workspace_id FK
    int8 issue_id FK
    int8 assignee_user_id FK
    int8 assigned_by_user_id FK
  }
  project_objectives {
    int8 project_id PK
    int8 updated_by FK
  }
  workspaces ||--|{ projects : "workspace_id / ON DELETE CASCADE"
  users ||--|{ projects : "created_by / ON DELETE RESTRICT"
  projects ||--|{ project_members : "project_id / ON DELETE CASCADE"
  users ||--|{ project_members : "user_id / ON DELETE CASCADE"
  users ||--o{ project_members : "added_by / ON DELETE SET NULL"
  projects ||--|{ project_teams : "project_id / ON DELETE CASCADE"
  teams ||--|{ project_teams : "team_id / ON DELETE CASCADE"
  projects ||--|{ project_labels : "project_id / ON DELETE CASCADE"
  users ||--|{ project_favorites : "user_id / ON DELETE CASCADE"
  projects ||--|{ project_favorites : "project_id / ON DELETE CASCADE"
  projects ||--|{ issues : "project_id / ON DELETE CASCADE"
  issue_statuses ||--|{ issues : "status_id / ON DELETE RESTRICT"
  issue_types ||--o{ issues : "type_id / ON DELETE SET NULL"
  users ||--o{ issues : "assignee_id / ON DELETE SET NULL"
  users ||--|{ issues : "reporter_id / ON DELETE RESTRICT"
  issues ||--o{ issues : "parent_id / ON DELETE SET NULL"
  users ||--o{ issues : "assignment_assigned_by_id / ON DELETE SET NULL"
  projects ||--|{ issue_statuses : "project_id / ON DELETE CASCADE"
  projects ||--|{ issue_types : "project_id / ON DELETE CASCADE"
  issues ||--|{ issue_comments : "issue_id / ON DELETE CASCADE"
  users ||--|{ issue_comments : "author_id / ON DELETE RESTRICT"
  issues ||--|{ issue_activity : "issue_id / ON DELETE CASCADE"
  users ||--o{ issue_activity : "actor_id / ON DELETE SET NULL"
  issues ||--|{ issue_checklist_items : "issue_id / ON DELETE CASCADE"
  issues ||--|{ issue_relations : "source_id / ON DELETE CASCADE"
  issues ||--|{ issue_relations : "target_id / ON DELETE CASCADE"
  users ||--|{ issue_relations : "created_by / ON DELETE RESTRICT"
  issues ||--|{ issue_label_assignments : "issue_id / ON DELETE CASCADE"
  project_labels ||--|{ issue_label_assignments : "label_id / ON DELETE CASCADE"
  issues ||--|{ issue_worklogs : "issue_id / ON DELETE CASCADE"
  users ||--|{ issue_worklogs : "user_id / ON DELETE CASCADE"
  projects ||--|{ issue_sequence_counters : "project_id / ON DELETE CASCADE"
  projects ||--|{ cycles : "project_id / ON DELETE CASCADE"
  users ||--|{ cycles : "created_by / ON DELETE RESTRICT"
  cycles ||--|{ cycle_issues : "cycle_id / ON DELETE CASCADE"
  issues ||--|{ cycle_issues : "issue_id / ON DELETE CASCADE"
  users ||--|{ cycle_issues : "added_by / ON DELETE RESTRICT"
  issues ||--|{ attachments : "issue_id / ON DELETE CASCADE"
  users ||--o{ attachments : "uploaded_by / ON DELETE SET NULL"
  workspaces ||--|{ member_leaves : "workspace_id / ON DELETE CASCADE"
  users ||--|{ member_leaves : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ member_skill_profiles : "workspace_id / ON DELETE CASCADE"
  users ||--|{ member_skill_profiles : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ assignment_events : "workspace_id / ON DELETE CASCADE"
  issues ||--o{ assignment_events : "issue_id / ON DELETE SET NULL"
  users ||--|{ assignment_events : "assignee_user_id / ON DELETE RESTRICT"
  users ||--o{ assignment_events : "assigned_by_user_id / ON DELETE SET NULL"
  projects ||--|{ project_objectives : "project_id / ON DELETE CASCADE"
  users ||--o{ project_objectives : "updated_by / ON DELETE SET NULL"
```

### 4.3 IA, affectation intelligente et graphe de connaissances

Le moteur d'affectation et sa mémoire. `knowledge_nodes` porte les vecteurs d'embedding utilisés par la recherche sémantique, et le niveau de chaque note (`origin`, V142) : une note importée, ou rédigée par un modèle depuis un texte du dehors, est `TEXT` ; la note d'un cycle dont un titre est marqué est `TITLES` ; une note que l'ingestion réécrit en entier prend le niveau de ses nouvelles entrées. Ce que Cortex écrit prend le pire niveau de ce que sa réponse a lu, l'historique compris : la clé `origin` de `ai_message.reading` le garde pour une réponse, `ai_conversation.summary_origin` pour le résumé d'une conversation, `decision_brief.origin` pour le brief d'une analyse, que l'issue d'une priorité acceptée prend. Un résumé ou un brief d'avant V142 (null) compte comme un contenu du dehors. Le choix du modèle, ce que sait faire chaque modèle et le banc des modèles, avec ses essais à l'aveugle, sont gardés ici aussi.

**19 tables** : `ai_conversation`, `ai_message`, `ai_documents`, `ai_runs`, `ai_generations`, `ai_token_usage`, `ai_insight_snapshots`, `brain_workspaces`, `knowledge_nodes`, `knowledge_edges`, `analysis_job`, `decision_brief`, `decision_priority`, `saved_chart`, `ai_model_choices`, `model_capability_runs`, `model_capability_results`, `model_blind_trials`, `model_blind_trial_answers`.

```mermaid
erDiagram
  ai_conversation {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
    int8 project_id FK
  }
  ai_message {
    int8 id PK
    int8 conversation_id FK
  }
  ai_documents {
    int8 id PK
    int8 workspace_id FK
    varchar source_type UK
    int8 source_id UK
    int4 chunk_index UK
  }
  ai_runs {
    int8 id PK
    int8 workspace_id FK
  }
  ai_generations {
    int8 id PK
    int8 workspace_id FK
  }
  ai_token_usage {
    int8 id PK
    int8 account_id FK
  }
  ai_insight_snapshots {
    int8 id PK
    int8 workspace_id FK
    date snapshot_date UK
  }
  brain_workspaces {
    int8 id PK
    int8 workspace_id FK
  }
  knowledge_nodes {
    int8 id PK
    uuid uuid UK
    int8 workspace_id FK
    int8 brain_id FK
    int8 parent_node_id FK
  }
  knowledge_edges {
    int8 id PK
    int8 workspace_id FK
    int8 from_node_id FK
    int8 to_node_id FK
    varchar relation_type UK
  }
  analysis_job {
    int8 id PK
    int8 workspace_id FK
    int8 project_id FK
    int8 user_id FK
    int8 brief_id FK
  }
  decision_brief {
    int8 id PK
    int8 workspace_id FK
    int8 project_id FK
  }
  decision_priority {
    int8 id PK
    int8 brief_id FK
    int8 issue_id FK
  }
  saved_chart {
    int8 id PK
    int8 workspace_id FK
    int8 created_by_id FK
  }
  ai_model_choices {
    int8 user_id PK
  }
  model_capability_runs {
    int8 id PK
    int8 workspace_id FK
    int8 started_by FK
  }
  model_capability_results {
    int8 id PK
    int8 run_id FK
    varchar case_key UK
    int8 person_id FK
  }
  model_blind_trials {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
    int8 issue_id FK
  }
  model_blind_trial_answers {
    int8 id PK
    int8 trial_id FK
    varchar letter UK
  }
  workspaces ||--|{ ai_conversation : "workspace_id / ON DELETE CASCADE"
  users ||--|{ ai_conversation : "user_id / ON DELETE CASCADE"
  projects ||--o{ ai_conversation : "project_id / ON DELETE SET NULL"
  ai_conversation ||--|{ ai_message : "conversation_id / ON DELETE CASCADE"
  workspaces ||--|{ ai_documents : "workspace_id / ON DELETE CASCADE"
  workspaces ||--|{ ai_runs : "workspace_id / ON DELETE CASCADE"
  workspaces ||--|{ ai_generations : "workspace_id / ON DELETE CASCADE"
  users ||--|{ ai_token_usage : "account_id / ON DELETE CASCADE"
  workspaces ||--|{ ai_insight_snapshots : "workspace_id / ON DELETE CASCADE"
  workspaces ||--|{ brain_workspaces : "workspace_id / ON DELETE CASCADE"
  workspaces ||--|{ knowledge_nodes : "workspace_id / ON DELETE CASCADE"
  brain_workspaces ||--o{ knowledge_nodes : "brain_id / ON DELETE CASCADE"
  knowledge_nodes ||--o{ knowledge_nodes : "parent_node_id / ON DELETE SET NULL"
  workspaces ||--|{ knowledge_edges : "workspace_id / ON DELETE CASCADE"
  knowledge_nodes ||--|{ knowledge_edges : "from_node_id / ON DELETE CASCADE"
  knowledge_nodes ||--|{ knowledge_edges : "to_node_id / ON DELETE CASCADE"
  workspaces ||--|{ analysis_job : "workspace_id / ON DELETE CASCADE"
  projects ||--|{ analysis_job : "project_id / ON DELETE CASCADE"
  users ||--o{ analysis_job : "user_id / ON DELETE SET NULL"
  decision_brief ||--o{ analysis_job : "brief_id / ON DELETE SET NULL"
  workspaces ||--|{ decision_brief : "workspace_id / ON DELETE CASCADE"
  projects ||--|{ decision_brief : "project_id / ON DELETE CASCADE"
  decision_brief ||--|{ decision_priority : "brief_id / ON DELETE CASCADE"
  issues ||--o{ decision_priority : "issue_id / ON DELETE SET NULL"
  workspaces ||--|{ saved_chart : "workspace_id / ON DELETE CASCADE"
  users ||--o{ saved_chart : "created_by_id / ON DELETE SET NULL"
  users ||--|{ ai_model_choices : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ model_capability_runs : "workspace_id / ON DELETE CASCADE"
  users ||--o{ model_capability_runs : "started_by / ON DELETE SET NULL"
  model_capability_runs ||--|{ model_capability_results : "run_id / ON DELETE CASCADE"
  users ||--o{ model_capability_results : "person_id / ON DELETE SET NULL"
  workspaces ||--|{ model_blind_trials : "workspace_id / ON DELETE CASCADE"
  users ||--|{ model_blind_trials : "user_id / ON DELETE CASCADE"
  issues ||--|{ model_blind_trials : "issue_id / ON DELETE CASCADE"
  model_blind_trials ||--|{ model_blind_trial_answers : "trial_id / ON DELETE CASCADE"
```

### 4.4 Authentification et sécurité

Les comptes et les mots de passe sont délégués à Keycloak. L'application garde ce qu'elle gère elle-même : double authentification (TOTP), clés d'accès (passkeys), jetons d'accès personnels, sessions de l'app desktop, codes à usage unique, jetons anti-CSRF et journal d'audit.

**7 tables** : `otp_verification`, `oauth_states`, `audit_logs`, `user_two_factor`, `user_credentials`, `personal_access_tokens`, `desktop_sessions`.

```mermaid
erDiagram
  otp_verification {
    uuid id PK
    int8 user_id FK
  }
  oauth_states {
    varchar state PK
    int8 workspace_id FK
    int8 user_id FK
  }
  audit_logs {
    int8 id PK
    int8 workspace_id FK
    int8 actor_user_id FK
  }
  user_two_factor {
    int8 id PK
    int8 user_id FK
  }
  user_credentials {
    varchar credential_id PK
    varchar user_entity_user_id FK
  }
  personal_access_tokens {
    int8 id PK
    int8 user_id FK
    varchar token_hash UK
  }
  desktop_sessions {
    int8 id PK
    int8 user_id FK
    varchar token_hash UK
  }
  users ||--o{ otp_verification : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ oauth_states : "workspace_id / ON DELETE CASCADE"
  users ||--o{ oauth_states : "user_id / ON DELETE SET NULL"
  workspaces ||--o{ audit_logs : "workspace_id / ON DELETE SET NULL"
  users ||--o{ audit_logs : "actor_user_id / ON DELETE SET NULL"
  users ||--|{ user_two_factor : "user_id / ON DELETE CASCADE"
  users ||--|{ user_credentials : "user_entity_user_id / ON DELETE CASCADE"
  users ||--|{ personal_access_tokens : "user_id / ON DELETE CASCADE"
  users ||--|{ desktop_sessions : "user_id / ON DELETE CASCADE"
```

### 4.5 Facturation et licences

Les organisations du service en ligne : une équipe, son offre (un essai, une offre donnée à la main, une offre payée), ses sièges, la fin de la période couverte, et ses membres avec leur rôle. Le nom d'une équipe n'est pas fait que de blancs : la licence le porte et l'app le montre. Une personne est dans une organisation au plus. Le service signe la licence de l'app desktop d'après elles, à chaque demande, sans la garder. Une organisation s'efface avec ses membres 90 jours après la fin de son offre ; à l'effacement d'un compte, la personne quitte la sienne ; celle qu'elle possède passe à son membre le plus ancien, un admin d'abord, et une organisation sans personne d'autre part avec le compte. Le propriétaire est le membre `OWNER`, un seul par organisation, écrit là seulement. Une équipe payée par Stripe garde son client et son abonnement Stripe, le statut de l'abonnement, sa période (au mois ou à l'année) et son prochain renouvellement, tels que les webhooks les écrivent (V141) ; seul le propriétaire paie, et une offre donnée à la main ne remplace pas un abonnement qui court. La dernière page de paiement que chaque personne a ouverte est retenue, pour qu'une seule puisse se payer à la fois. L'effacement du propriétaire efface ces identifiants et fait effacer le client chez Stripe, qui arrête l'abonnement : jusqu'à ce que Stripe l'ait fait, seuls ces identifiants restent, et la demande se refait chaque heure. Chaque événement de Stripe traité est noté une fois, et gardé 30 jours. Les abonnements de l'ancienne facturation (`subscriptions`, `subscription_history`, avant le 16/10/2026) restent en base sans que rien ne les lise. Aucune donnée de carte n'est stockée : le paiement est délégué au prestataire.

**7 tables** : `organizations`, `organization_members`, `stripe_events`, `stripe_checkouts`, `stripe_erasures`, `subscriptions`, `subscription_history`.

```mermaid
erDiagram
  organizations {
    int8 id PK
    uuid uuid UK
    varchar stripe_customer_id UK
    varchar stripe_subscription_id UK
  }
  organization_members {
    int8 id PK
    int8 organization_id FK
    int8 user_id FK
  }
  stripe_events {
    varchar id PK
  }
  stripe_checkouts {
    int8 user_id PK
  }
  stripe_erasures {
    int8 id PK
  }
  subscriptions {
    int8 id PK
    int8 user_id FK
    varchar stripe_subscription_id UK
  }
  subscription_history {
    uuid id PK
    int8 user_id FK
  }
  organizations ||--|{ organization_members : "organization_id / ON DELETE CASCADE"
  users ||--|{ organization_members : "user_id / ON DELETE CASCADE"
  users ||--|{ stripe_checkouts : "user_id / ON DELETE CASCADE"
  users ||--|{ subscriptions : "user_id / ON DELETE CASCADE"
  users ||--|{ subscription_history : "user_id / ON DELETE CASCADE"
```

### 4.6 Intégrations et communications

Connecteurs externes, webhooks et leurs envois, notifications et leurs préférences. Les identifiants de connecteurs sont chiffrés en base (AES-256-GCM). Une connexion appartient à une personne ; l'entreprise choisit où TaskForce range ce qu'il écrit.

**13 tables** : `integrations`, `connector_connection`, `mcp_oauth_states`, `webhooks`, `webhook_deliveries`, `slack_channels`, `issue_github_links`, `notifications`, `notification_preferences`, `connector_app`, `mcp_oauth_client`, `storage_targets`, `stored_documents`.

```mermaid
erDiagram
  integrations {
    int8 id PK
    int8 workspace_id FK
    varchar provider UK
    int8 installed_by FK
  }
  connector_connection {
    int8 id PK
    int8 workspace_id FK
    int8 connected_by FK
    int8 owner_id FK
  }
  mcp_oauth_states {
    varchar state PK
    int8 workspace_id FK
    int8 user_id FK
  }
  webhooks {
    int8 id PK
    int8 workspace_id FK
    int8 created_by FK
  }
  webhook_deliveries {
    int8 id PK
    int8 webhook_id FK
    uuid delivery_id UK
  }
  slack_channels {
    int8 id PK
    int8 workspace_id FK
  }
  issue_github_links {
    int8 id PK
    int8 issue_id FK
    int8 linked_by FK
  }
  notifications {
    int8 id PK
    int8 recipient_id FK
    int8 workspace_id FK
    int8 actor_id FK
  }
  notification_preferences {
    int8 id PK
    int8 user_id FK
    varchar event_key UK
  }
  connector_app {
    int8 id PK
    int8 workspace_id FK
    int8 saved_by FK
  }
  mcp_oauth_client {
    int8 id PK
  }
  storage_targets {
    int8 id PK
    int8 workspace_id FK
    int8 project_id FK
    int8 chosen_by FK
  }
  stored_documents {
    int8 id PK
    int8 workspace_id FK
    int8 project_id FK
    int8 requested_by FK
    int8 approved_by FK
  }
  workspaces ||--|{ integrations : "workspace_id / ON DELETE CASCADE"
  users ||--o{ integrations : "installed_by / ON DELETE SET NULL"
  workspaces ||--|{ connector_connection : "workspace_id / ON DELETE CASCADE"
  users ||--o{ connector_connection : "connected_by / ON DELETE SET NULL"
  users ||--o{ connector_connection : "owner_id / ON DELETE CASCADE"
  workspaces ||--|{ mcp_oauth_states : "workspace_id / ON DELETE CASCADE"
  users ||--o{ mcp_oauth_states : "user_id / ON DELETE SET NULL"
  workspaces ||--|{ webhooks : "workspace_id / ON DELETE CASCADE"
  users ||--o{ webhooks : "created_by / ON DELETE SET NULL"
  webhooks ||--|{ webhook_deliveries : "webhook_id / ON DELETE CASCADE"
  workspaces ||--|{ slack_channels : "workspace_id / ON DELETE CASCADE"
  issues ||--|{ issue_github_links : "issue_id / ON DELETE CASCADE"
  users ||--o{ issue_github_links : "linked_by / ON DELETE SET NULL"
  users ||--|{ notifications : "recipient_id / ON DELETE CASCADE"
  workspaces ||--|{ notifications : "workspace_id / ON DELETE CASCADE"
  users ||--o{ notifications : "actor_id / ON DELETE SET NULL"
  users ||--|{ notification_preferences : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ connector_app : "workspace_id / ON DELETE CASCADE"
  users ||--o{ connector_app : "saved_by / ON DELETE SET NULL"
  workspaces ||--|{ storage_targets : "workspace_id / ON DELETE CASCADE"
  projects ||--o{ storage_targets : "project_id / ON DELETE CASCADE"
  users ||--o{ storage_targets : "chosen_by / ON DELETE SET NULL"
  workspaces ||--|{ stored_documents : "workspace_id / ON DELETE CASCADE"
  projects ||--o{ stored_documents : "project_id / ON DELETE SET NULL"
  users ||--o{ stored_documents : "requested_by / ON DELETE SET NULL"
  users ||--o{ stored_documents : "approved_by / ON DELETE SET NULL"
```

### 4.7 Documentation, tableaux de bord, prospects et retours

Pages de documentation collaborative, composition du tableau de bord par utilisateur, demandes commerciales, et retours envoyés depuis l'app.

**4 tables** : `pages`, `dashboard_cards`, `enterprise_inquiries`, `feedback`.

```mermaid
erDiagram
  pages {
    int8 id PK
    int8 project_id FK
    int8 created_by FK
  }
  dashboard_cards {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
  }
  enterprise_inquiries {
    uuid id PK
  }
  feedback {
    int8 id PK
    int8 user_id FK
  }
  projects ||--|{ pages : "project_id / ON DELETE CASCADE"
  users ||--o{ pages : "created_by / ON DELETE SET NULL"
  workspaces ||--|{ dashboard_cards : "workspace_id / ON DELETE CASCADE"
  users ||--|{ dashboard_cards : "user_id / ON DELETE CASCADE"
  users ||--|{ feedback : "user_id / ON DELETE CASCADE"
```

### 4.8 Délégation aux agents de code

Les tickets confiés à un agent de code (Claude Code par le runner local, ou GitHub Copilot) : chaque exécution, sa chronologie, les actions de l'agent qui attendent la décision de la personne qui a délégué, et le dossier de preuve de la mission. Ce dossier est un journal chaîné, ajouté et jamais modifié : chaque événement porte l'empreinte du précédent, et celle du dernier, posée sur `delivery_runs.evidence_root`, le scelle. Depuis TF-J2-7 (V135), le dossier tient à sa propre ligne, `mission_dossiers`, qui ne dépend que de l'espace et survit à l'issue ; ses sceaux signés (`mission_dossier_seals`), les textes gardés à côté de la chaîne (`mission_dossier_texts`) et les identifiants opaques des personnes (`mission_people`) l'accompagnent, et la base refuse de changer ou d'effacer un événement, un sceau ou la ligne du dossier : un dossier ne part qu'avec son espace. `delivery_run_reads` garde ce qu'une mission a lu par le serveur MCP, une ligne par outil (V142) : le nombre d'appels, et les textes du dehors que ses réponses ont rendus, chacun avec sa clé, d'où il vient et son niveau (`text` rendu en entier, `titles` vu par son titre seul).

**12 tables** : `delivery_runs`, `delivery_run_events`, `delivery_run_approvals`, `delivery_run_approval_signatures`, `delivery_run_evidence`, `delivery_run_changes`, `delivery_run_commands`, `delivery_run_reads`, `mission_dossiers`, `mission_dossier_seals`, `mission_dossier_texts`, `mission_people`.

```mermaid
erDiagram
  delivery_runs {
    int8 id PK
    int8 issue_id FK
    int8 started_by FK
    int8 outcome_by FK
    int8 parent_run_id FK
  }
  delivery_run_events {
    int8 id PK
    int8 run_id FK
    int4 seq UK
  }
  delivery_run_approvals {
    int8 id PK
    int8 run_id FK
    int8 decided_by FK
  }
  delivery_run_approval_signatures {
    int8 id PK
    int8 approval_id FK
    int8 user_id FK
  }
  delivery_run_evidence {
    int8 id PK
    int8 run_id FK
    int4 seq UK
  }
  delivery_run_changes {
    int8 id PK
    int8 run_id FK
  }
  delivery_run_commands {
    int8 id PK
    int8 run_id FK
    int8 requested_by FK
  }
  delivery_run_reads {
    int8 id PK
    int8 run_id FK
    varchar tool UK
  }
  mission_dossiers {
    int8 run_id PK
    int8 workspace_id FK
    int8 delegated_by FK
    varchar link_id UK
  }
  mission_dossier_seals {
    int8 id PK
    int8 run_id FK
    int4 seq UK
  }
  mission_dossier_texts {
    int8 id PK
    int8 run_id FK
    varchar hash UK
    int8 erased_by FK
  }
  mission_people {
    int8 id PK
    int8 workspace_id FK
    int8 user_id FK
    varchar person UK
  }
  issues ||--|{ delivery_runs : "issue_id / ON DELETE CASCADE"
  users ||--o{ delivery_runs : "started_by / ON DELETE SET NULL"
  users ||--o{ delivery_runs : "outcome_by / ON DELETE SET NULL"
  delivery_runs ||--o{ delivery_runs : "parent_run_id / ON DELETE SET NULL"
  delivery_runs ||--|{ delivery_run_events : "run_id / ON DELETE CASCADE"
  delivery_runs ||--|{ delivery_run_approvals : "run_id / ON DELETE CASCADE"
  users ||--o{ delivery_run_approvals : "decided_by / ON DELETE SET NULL"
  delivery_run_approvals ||--|{ delivery_run_approval_signatures : "approval_id / ON DELETE CASCADE"
  users ||--o{ delivery_run_approval_signatures : "user_id / ON DELETE SET NULL"
  mission_dossiers ||--|{ delivery_run_evidence : "run_id / ON DELETE CASCADE"
  delivery_runs ||--|{ delivery_run_changes : "run_id / ON DELETE CASCADE"
  delivery_runs ||--|{ delivery_run_commands : "run_id / ON DELETE CASCADE"
  users ||--o{ delivery_run_commands : "requested_by / ON DELETE SET NULL"
  delivery_runs ||--|{ delivery_run_reads : "run_id / ON DELETE CASCADE"
  workspaces ||--|{ mission_dossiers : "workspace_id / ON DELETE CASCADE"
  users ||--o{ mission_dossiers : "delegated_by / ON DELETE SET NULL"
  mission_dossiers ||--|{ mission_dossier_seals : "run_id / ON DELETE CASCADE"
  mission_dossiers ||--|{ mission_dossier_texts : "run_id / ON DELETE CASCADE"
  users ||--o{ mission_dossier_texts : "erased_by / ON DELETE SET NULL"
  workspaces ||--|{ mission_people : "workspace_id / ON DELETE CASCADE"
  users ||--|{ mission_people : "user_id / ON DELETE CASCADE"
```

### 4.9 Règles du harnais, dossiers de Cortex et évaluations

Ce qui encadre les agents au-delà d'une mission. Les processus de l'espace, chaque version immuable avec son auteur et son empreinte. Les règles de l'espace, versionnées, jugent à la fois les actions des agents de code et les outils que Cortex veut lancer ; sans version enregistrée, la table par défaut s'applique. Les sources de l'espace sont les adresses du web que ses propriétaires et administrateurs donnent aux agents, qui les lisent sans demander (ADR-032, V139). Chaque réponse de Cortex qui appelle un outil garde un dossier chaîné, au format de celui d'une mission, et la banque d'évaluations fige des cas tirés de ces dossiers pour les rejouer avec un modèle nommé, sans jamais toucher l'espace.

**10 tables** : `harness_rule_sets`, `workspace_sources`, `process_definitions`, `process_versions`, `cortex_records`, `cortex_record_events`, `eval_cases`, `eval_runs`, `eval_results`, `eval_bank_settings`.

```mermaid
erDiagram
  harness_rule_sets {
    int8 id PK
    int8 workspace_id FK
    int4 version UK
    int8 created_by FK
    int8 project_id FK
    int8 user_id FK
  }
  workspace_sources {
    int8 id PK
    int8 workspace_id FK
    varchar url UK
    int8 added_by FK
  }
  process_definitions {
    int8 id PK
    int8 workspace_id FK
    int8 project_id FK
    varchar process_key UK
    int8 created_by FK
  }
  process_versions {
    int8 id PK
    int8 definition_id FK
    int4 version UK
    int8 created_by FK
  }
  cortex_records {
    uuid id PK
    int8 workspace_id FK
    int8 user_id FK
  }
  cortex_record_events {
    int8 id PK
    uuid record_id FK
    int4 seq UK
  }
  eval_cases {
    int8 id PK
    int8 workspace_id FK
    int8 created_by FK
    uuid source_record FK
  }
  eval_runs {
    int8 id PK
    int8 workspace_id FK
    int8 started_by FK
  }
  eval_results {
    int8 id PK
    int8 run_id FK
    int8 case_id FK
  }
  eval_bank_settings {
    int8 workspace_id PK
    int8 updated_by FK
  }
  workspaces ||--|{ harness_rule_sets : "workspace_id / ON DELETE CASCADE"
  users ||--o{ harness_rule_sets : "created_by / ON DELETE SET NULL"
  projects ||--o{ harness_rule_sets : "project_id / ON DELETE CASCADE"
  users ||--o{ harness_rule_sets : "user_id / ON DELETE CASCADE"
  workspaces ||--|{ workspace_sources : "workspace_id / ON DELETE CASCADE"
  users ||--o{ workspace_sources : "added_by / ON DELETE SET NULL"
  workspaces ||--|{ process_definitions : "workspace_id / ON DELETE CASCADE"
  projects ||--|{ process_definitions : "project_id / ON DELETE CASCADE"
  users ||--o{ process_definitions : "created_by / ON DELETE SET NULL"
  process_definitions ||--|{ process_versions : "definition_id / ON DELETE CASCADE"
  users ||--o{ process_versions : "created_by / ON DELETE SET NULL"
  workspaces ||--|{ cortex_records : "workspace_id / ON DELETE CASCADE"
  users ||--|{ cortex_records : "user_id / ON DELETE CASCADE"
  cortex_records ||--|{ cortex_record_events : "record_id / ON DELETE CASCADE"
  workspaces ||--|{ eval_cases : "workspace_id / ON DELETE CASCADE"
  users ||--o{ eval_cases : "created_by / ON DELETE SET NULL"
  cortex_records ||--o{ eval_cases : "source_record / ON DELETE SET NULL"
  workspaces ||--|{ eval_runs : "workspace_id / ON DELETE CASCADE"
  users ||--o{ eval_runs : "started_by / ON DELETE SET NULL"
  eval_runs ||--|{ eval_results : "run_id / ON DELETE CASCADE"
  eval_cases ||--|{ eval_results : "case_id / ON DELETE CASCADE"
  workspaces ||--|{ eval_bank_settings : "workspace_id / ON DELETE CASCADE"
  users ||--o{ eval_bank_settings : "updated_by / ON DELETE SET NULL"
```

## 5. Régénération

```bash
node scripts/generate-schema-docs.mjs
```

Le script interroge la base de développement en cours d'exécution et réécrit ce document ainsi que
le dictionnaire de données. Il **échoue volontairement** si une table de la base n'est classée dans
aucun domaine, ou si un domaine référence une table disparue.

Ce blocage est la leçon du 23/07/2026 : la consigne « régénérer plutôt qu'éditer à la main »
figurait déjà ici, mais **aucun script ne l'accompagnait**. Entre le 05/07 et le 23/07,
10 tables ont été ajoutées sans jamais apparaître dans ces documents, une table supprimée y est
restée, et tous les totaux étaient faux. Une consigne sans outil dérive.

Variante non destructive, utilisable en intégration continue :

```bash
node scripts/generate-schema-docs.mjs --check
```

> Voir aussi : [[Dictionnaire_Donnees]] · [[Architecture]] · [[Modules]] · [[Diagramme_Classes_UML]].
