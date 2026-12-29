---
id: dictionnaire-donnees
title: Dictionnaire de données
doc_type: reference
statut: active
version: 2.0
date: "28/12/2026"
auteur: Pierre MICHEL
tags: [architecture, donnees, dictionnaire, postgresql, e8]
---

# Dictionnaire de données

> **Document GÉNÉRÉ**, il ne se modifie pas à la main. Régénération :
> `node scripts/generate-schema-docs.mjs`.
>
> Périmètre : **101 tables** métier, **1082 colonnes**, **185 clés étrangères**,
> **138 migrations Flyway** appliquées. Introspection d'`information_schema` sur la base réelle.

La colonne **ON DELETE** n'est renseignée que lorsqu'elle diffère du comportement par défaut.
C'est une information de conception, pas un détail : elle dit si la suppression d'un parent
emporte ses enfants, les détache, ou est refusée.

## 4.1 IAM et Workspace

Le socle multi-tenant. Toute donnée métier est rattachée à un workspace, et l'appartenance à un workspace conditionne l'accès.

### `users`

25 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('users_id_seq'::regclass)` |  |
| `keycloak_id` | varchar(255) | non | UK |  |  |
| `email` | varchar(255) | non | UK |  |  |
| `company_id` | int8 | oui | FK → `companies.id` |  | SET NULL |
| `is_active` | bool | non |  | `true` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `plan_type` | varchar(20) | non |  | `'FREE'::character varying` |  |
| `plan_status` | vector | oui |  |  |  |
| `stripe_customer_id` | varchar(255) | oui | UK |  |  |
| `stripe_subscription_id` | varchar(255) | oui | UK |  |  |
| `subscription_start_date` | timestamp | oui |  |  |  |
| `subscription_end_date` | timestamp | oui |  |  |  |
| `trial_end_date` | timestamp | oui |  |  |  |
| `enterprise_interest` | bool | oui |  | `false` |  |
| `display_name` | varchar(150) | oui |  |  |  |
| `avatar_url` | varchar(500) | oui |  |  |  |
| `onboarding_completed` | bool | non |  | `false` |  |
| `job_title` | varchar(150) | oui |  |  |  |
| `beta_cohort` | varchar(50) | oui |  |  |  |
| `beta_context` | varchar(20) | oui |  |  |  |
| `deletion_scheduled_at` | timestamp | oui |  |  |  |
| `passkey_handle` | varchar(128) | oui | UK |  |  |

### `workspaces`

11 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('workspaces_id_seq'::regclass)` |  |
| `name` | varchar(100) | non |  |  |  |
| `slug` | varchar(100) | non | UK |  |  |
| `description` | varchar(500) | oui |  |  |  |
| `logo_url` | varchar(1000) | oui |  |  |  |
| `owner_id` | int8 | non | FK → `users.id` |  | RESTRICT |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `uuid` | uuid | non | UK | `uuid_generate_v4()` |  |
| `ai_learning_enabled` | bool | non |  | `false` |  |
| `activity` | varchar(500) | oui |  |  |  |

### `workspace_members`

6 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('workspace_members_id_seq'::regc` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `role` | varchar(20) | non |  | `'MEMBER'::character varying` |  |
| `invited_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `joined_at` | timestamp | non |  | `now()` |  |

### `workspace_invitations`

15 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('workspace_invitations_id_seq'::` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `invited_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `email` | varchar(255) | non |  |  |  |
| `role` | varchar(20) | non |  | `'MEMBER'::character varying` |  |
| `token` | varchar(100) | non | UK |  |  |
| `status` | varchar(20) | non |  | `'PENDING'::character varying` |  |
| `expires_at` | timestamp | non |  |  |  |
| `accepted_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `project_id` | int8 | oui | FK → `projects.id` |  | CASCADE |
| `project_role` | varchar(20) | oui |  |  |  |

### `teams`

9 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('teams_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `name` | varchar(200) | non |  |  |  |
| `description` | text | oui |  |  |  |
| `emoji` | varchar(10) | non |  | `'👥'::character varying` |  |
| `color` | varchar(50) | non |  | `'bg-primary'::character varying` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |

### `team_members`

5 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('team_members_id_seq'::regclass)` |  |
| `team_id` | int8 | non | FK → `teams.id`, UK |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `role` | varchar(20) | non |  | `'MEMBER'::character varying` |  |
| `joined_at` | timestamp | non |  | `now()` |  |

### `companies`

9 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('companies_id_seq'::regclass)` |  |
| `name` | varchar(255) | non |  |  |  |
| `email` | varchar(255) | oui |  |  |  |
| `phone` | varchar(50) | oui |  |  |  |
| `address` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

## 4.2 Projets et Issues (coeur métier)

Le domaine que le cahier des charges décrit : les tâches, leur affectation, la charge et les compétences qui la conditionnent. Chaque texte qu'un agent peut lire dit d'où il vient (ADR-032, V140 et V142), par un niveau, du moins sûr au plus sûr : `TEXT` (un agent l'a écrit, un import l'a apporté, ou un modèle l'a rédigé depuis un tel texte), `TITLES` (un modèle l'a rédigé depuis des titres ou des noms seuls, dont l'un était marqué), `PEOPLE` (des personnes l'ont écrit). Seul le serveur le pose, et il ne descend jamais : une personne qui modifie un texte garde sa marque, et une approbation ne l'efface pas. Une issue le dit par `written_by_agent` (`TEXT`) et `text_from_titles` (`TITLES`), lus ensemble, et `imported_from` nomme l'outil d'où elle vient ; un commentaire par `written_by_agent` ; une ligne de liste à cocher et un projet par `origin`. `spec_draft_origin` garde le pire niveau des brouillons de spec rédigés depuis la dernière approbation : l'approbation le donne à ses copies (la note, la description, la liste à cocher), `TEXT` sans brouillon connu, puis le remet à null. Le run qui a écrit un texte (`text_written_by_run_id`, `written_by_run_id`) n'est posé que si le texte n'avait aucune marque d'agent ou portait déjà ce run ; sinon il est vidé. Sans clé étrangère : la mission de ce run ne compte pas ce qu'elle seule a écrit, toute autre mission le compte comme un contenu du dehors.

### `projects`

17 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('projects_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `name` | varchar(150) | non |  |  |  |
| `identifier` | varchar(10) | non | UK |  |  |
| `description` | varchar(1000) | oui |  |  |  |
| `status` | vector | non |  | `'ACTIVE'::project_status` |  |
| `is_public` | bool | non |  | `false` |  |
| `created_by` | int8 | non | FK → `users.id` |  | RESTRICT |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `icon_url` | text | oui |  |  |  |
| `color` | varchar(50) | non |  | `'bg-primary'::character varying` |  |
| `growth_mode` | bool | non |  | `false` |  |
| `repo_provider` | varchar(30) | oui |  |  |  |
| `repo_full_name` | varchar(255) | oui |  |  |  |
| `test_command` | varchar(500) | oui |  |  |  |
| `origin` | varchar(10) | non |  | `'PEOPLE'::character varying` |  |

### `project_members`

6 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('project_members_id_seq'::regcla` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `role` | vector | non |  | `'MEMBER'::project_role` |  |
| `added_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `joined_at` | timestamp | non |  | `now()` |  |

### `project_teams`

4 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('project_teams_id_seq'::regclass` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `team_id` | int8 | non | FK → `teams.id`, UK |  | CASCADE |
| `created_at` | timestamp | non |  | `now()` |  |

### `project_labels`

6 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('project_labels_id_seq'::regclas` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `name` | varchar(50) | non | UK |  |  |
| `color` | varchar(30) | non |  | `'#6366f1'::character varying` |  |
| `description` | varchar(200) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `project_favorites`

4 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('project_favorites_id_seq'::regc` |  |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `created_at` | timestamp | non |  | `now()` |  |

### `issues`

27 colonnes · 7 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issues_id_seq'::regclass)` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `sequence_number` | int4 | non | UK |  |  |
| `title` | varchar(500) | non |  |  |  |
| `description` | text | oui |  |  |  |
| `priority` | vector | non |  | `'NONE'::issue_priority` |  |
| `status_id` | int8 | non | FK → `issue_statuses.id` |  | RESTRICT |
| `type_id` | int8 | oui | FK → `issue_types.id` |  | SET NULL |
| `assignee_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `reporter_id` | int8 | non | FK → `users.id` |  | RESTRICT |
| `parent_id` | int8 | oui | FK → `issues.id` |  | SET NULL |
| `start_date` | date | oui |  |  |  |
| `due_date` | date | oui |  |  |  |
| `completed_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `position` | int4 | non |  | `0` |  |
| `story_points` | int4 | oui |  |  |  |
| `archived_at` | timestamp | oui |  |  |  |
| `pinned` | bool | non |  | `false` |  |
| `assignment_status` | varchar(20) | oui |  |  |  |
| `assignment_assigned_by_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `imported_from` | varchar(64) | oui |  |  |  |
| `written_by_agent` | bool | non |  | `false` |  |
| `text_from_titles` | bool | non |  | `false` |  |
| `text_written_by_run_id` | int8 | oui |  |  |  |
| `spec_draft_origin` | varchar(10) | oui |  |  |  |

### `issue_statuses`

8 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_statuses_id_seq'::regclas` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `name` | varchar(50) | non | UK |  |  |
| `color` | varchar(30) | non |  | `'#6366f1'::character varying` |  |
| `category` | vector | non |  |  |  |
| `position` | smallint | non |  | `0` |  |
| `is_default` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `issue_types`

7 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_types_id_seq'::regclass)` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `name` | varchar(50) | non | UK |  |  |
| `color` | varchar(30) | non |  | `'#6366f1'::character varying` |  |
| `icon` | varchar(50) | non |  | `'circle-dot'::character varying` |  |
| `is_default` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `issue_comments`

11 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_comments_id_seq'::regclas` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `author_id` | int8 | non | FK → `users.id` |  | RESTRICT |
| `content` | text | non |  |  |  |
| `is_edited` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `via` | varchar(60) | oui |  |  |  |
| `model` | varchar(128) | oui |  |  |  |
| `written_by_agent` | bool | non |  | `false` |  |
| `written_by_run_id` | int8 | oui |  |  |  |

### `issue_activity`

9 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_activity_id_seq'::regclas` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `actor_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `action` | vector | non |  |  |  |
| `old_value` | varchar(500) | oui |  |  |  |
| `new_value` | varchar(500) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `via` | varchar(60) | oui |  |  |  |
| `model` | varchar(128) | oui |  |  |  |

### `issue_checklist_items`

12 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_checklist_items_id_seq'::` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `content` | varchar(500) | non |  |  |  |
| `is_done` | bool | non |  | `false` |  |
| `position` | int4 | non |  | `0` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `origin` | varchar(10) | non |  | `'PEOPLE'::character varying` |  |
| `written_by_run_id` | int8 | oui |  |  |  |
| `checked_by_run_id` | int8 | oui |  |  |  |
| `unchecked_by_person` | bool | non |  | `false` |  |
| `checked_by_agent` | bool | non |  | `false` |  |

### `issue_relations`

6 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_relations_id_seq'::regcla` |  |
| `source_id` | int8 | non | FK → `issues.id`, UK |  | CASCADE |
| `target_id` | int8 | non | FK → `issues.id`, UK |  | CASCADE |
| `relation_type` | vector | non | UK |  |  |
| `created_by` | int8 | non | FK → `users.id` |  | RESTRICT |
| `created_at` | timestamp | non |  | `now()` |  |

### `issue_label_assignments`

2 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `issue_id` | int8 | non | PK, FK → `issues.id` |  | CASCADE |
| `label_id` | int8 | non | PK, FK → `project_labels.id` |  | CASCADE |

### `issue_worklogs`

7 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_worklogs_id_seq'::regclas` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `minutes` | int4 | non |  |  |  |
| `description` | varchar(500) | oui |  |  |  |
| `logged_at` | date | non |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `issue_sequence_counters`

2 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `project_id` | int8 | non | PK, FK → `projects.id` |  | CASCADE |
| `last_number` | int4 | non |  | `0` |  |

### `cycles`

10 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('cycles_id_seq'::regclass)` |  |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `name` | varchar(255) | non | UK |  |  |
| `description` | text | oui |  |  |  |
| `start_date` | date | oui |  |  |  |
| `end_date` | date | oui |  |  |  |
| `status` | vector | non |  | `'DRAFT'::cycle_status` |  |
| `created_by` | int8 | non | FK → `users.id` |  | RESTRICT |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |

### `cycle_issues`

5 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('cycle_issues_id_seq'::regclass)` |  |
| `cycle_id` | int8 | non | FK → `cycles.id`, UK |  | CASCADE |
| `issue_id` | int8 | non | FK → `issues.id`, UK |  | CASCADE |
| `added_by` | int8 | non | FK → `users.id` |  | RESTRICT |
| `added_at` | timestamp | non |  | `now()` |  |

### `attachments`

8 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('attachments_id_seq'::regclass)` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `uploaded_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `original_name` | varchar(255) | non |  |  |  |
| `stored_key` | varchar(512) | non | UK |  |  |
| `content_type` | varchar(128) | non |  |  |  |
| `file_size` | int8 | non |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `member_leaves`

11 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('member_leaves_id_seq'::regclass` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `type` | varchar(20) | non |  |  |  |
| `start_date` | date | non |  |  |  |
| `end_date` | date | non |  |  |  |
| `note` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `member_skill_profiles`

12 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('member_skill_profiles_id_seq'::` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `profile_text` | text | oui |  |  |  |
| `skills_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `stats_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `embedding` | vector | oui |  |  |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `capacity_hours_per_week` | int4 | oui |  |  |  |
| `seniority` | varchar(20) | oui |  |  |  |
| `growth_enabled` | bool | non |  | `false` |  |
| `growth_target_skills` | jsonb | non |  | `'[]'::jsonb` |  |

### `assignment_events`

10 colonnes · 4 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('assignment_events_id_seq'::regc` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `issue_id` | int8 | oui | FK → `issues.id` |  | SET NULL |
| `assignee_user_id` | int8 | non | FK → `users.id` |  | RESTRICT |
| `assigned_by_user_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `decision_source` | varchar(32) | non |  |  |  |
| `accepted` | bool | oui |  |  |  |
| `resolved_successfully` | bool | oui |  |  |  |
| `features_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `project_objectives`

6 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `project_id` | int8 | non | PK, FK → `projects.id` |  | CASCADE |
| `goal` | varchar(280) | non |  |  |  |
| `target_date` | date | oui |  |  |  |
| `criteria` | jsonb | non |  |  |  |
| `updated_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `updated_at` | timestamp | non |  |  |  |

## 4.3 IA, affectation intelligente et graphe de connaissances

Le moteur d'affectation et sa mémoire. `knowledge_nodes` porte les vecteurs d'embedding utilisés par la recherche sémantique, et le niveau de chaque note (`origin`, V142) : une note importée, ou rédigée par un modèle depuis un texte du dehors, est `TEXT` ; la note d'un cycle dont un titre est marqué est `TITLES` ; une note que l'ingestion réécrit en entier prend le niveau de ses nouvelles entrées. Ce que Cortex écrit prend le pire niveau de ce que sa réponse a lu, l'historique compris : la clé `origin` de `ai_message.reading` le garde pour une réponse, `ai_conversation.summary_origin` pour le résumé d'une conversation, `decision_brief.origin` pour le brief d'une analyse, que l'issue d'une priorité acceptée prend. Un résumé ou un brief d'avant V142 (null) compte comme un contenu du dehors. Le choix du modèle, ce que sait faire chaque modèle et le banc des modèles, avec ses essais à l'aveugle, sont gardés ici aussi.

### `ai_conversation`

12 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_conversation_id_seq'::regcla` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `title` | varchar(200) | non |  | `'Nouvelle conversation'::character varyi` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `summary` | text | oui |  |  |  |
| `summary_upto_id` | int8 | oui |  |  |  |
| `project_id` | int8 | oui | FK → `projects.id` |  | SET NULL |
| `summary_origin` | varchar(10) | oui |  |  |  |

### `ai_message`

9 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_message_id_seq'::regclass)` |  |
| `conversation_id` | int8 | non | FK → `ai_conversation.id` |  | CASCADE |
| `role` | varchar(16) | non |  |  |  |
| `content` | text | non |  |  |  |
| `mode` | varchar(16) | oui |  |  |  |
| `total_tokens` | int8 | non |  | `0` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `model` | varchar(128) | oui |  |  |  |
| `reading` | jsonb | oui |  |  |  |

### `ai_documents`

11 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_documents_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `source_type` | varchar(32) | non | UK |  |  |
| `source_id` | int8 | non | UK |  |  |
| `chunk_index` | int4 | non | UK | `0` |  |
| `title` | varchar(500) | oui |  |  |  |
| `content` | text | non |  |  |  |
| `metadata_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `embedding` | vector | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |

### `ai_runs`

14 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_runs_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `feature_name` | varchar(64) | non |  |  |  |
| `provider` | varchar(32) | non |  |  |  |
| `model_name` | varchar(128) | non |  |  |  |
| `latency_ms` | int4 | oui |  |  |  |
| `input_tokens` | int4 | oui |  |  |  |
| `output_tokens` | int4 | oui |  |  |  |
| `status` | varchar(32) | non |  |  |  |
| `fallback_used` | bool | non |  | `false` |  |
| `request_hash` | varchar(128) | oui |  |  |  |
| `meta_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `expires_at` | timestamp | non |  | `(now() + '90 days'::interval)` |  |

### `ai_generations`

15 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_generations_id_seq'::regclas` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `kind` | varchar(32) | non |  |  |  |
| `request_ref` | varchar(128) | oui |  |  |  |
| `context_refs` | jsonb | non |  | `'[]'::jsonb` |  |
| `draft` | jsonb | non |  | `'{}'::jsonb` |  |
| `final` | jsonb | oui |  |  |  |
| `signal` | varchar(16) | oui |  |  |  |
| `edit_distance` | int4 | oui |  |  |  |
| `model` | varchar(64) | oui |  |  |  |
| `latency_ms` | int4 | oui |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |

### `ai_token_usage`

11 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_token_usage_id_seq'::regclas` |  |
| `period` | varchar(7) | non |  |  |  |
| `prompt_tokens` | int8 | non |  | `0` |  |
| `completion_tokens` | int8 | non |  | `0` |  |
| `total_tokens` | int8 | non |  | `0` |  |
| `request_count` | int4 | non |  | `0` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `account_id` | int8 | non | FK → `users.id` |  | CASCADE |

### `ai_insight_snapshots`

9 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('ai_insight_snapshots_id_seq'::r` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `snapshot_date` | date | non | UK |  |  |
| `summary_text` | text | oui |  |  |  |
| `exceptions_json` | jsonb | non |  | `'[]'::jsonb` |  |
| `agents_json` | jsonb | non |  | `'[]'::jsonb` |  |
| `source_metrics_json` | jsonb | non |  | `'{}'::jsonb` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `expires_at` | timestamp | non |  | `(now() + '180 days'::interval)` |  |

### `brain_workspaces`

8 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('brain_workspaces_id_seq'::regcl` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `template_type` | varchar(40) | non |  | `'BLANK'::character varying` |  |
| `version_label` | varchar(20) | non |  | `'v1'::character varying` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `knowledge_nodes`

22 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('knowledge_nodes_id_seq'::regcla` |  |
| `uuid` | uuid | non | UK | `gen_random_uuid()` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `brain_id` | int8 | oui | FK → `brain_workspaces.id` |  | CASCADE |
| `type` | varchar(40) | non |  |  |  |
| `domain` | varchar(40) | non |  |  |  |
| `title` | varchar(300) | non |  |  |  |
| `content` | text | oui |  |  |  |
| `content_url` | varchar(1000) | oui |  |  |  |
| `status` | varchar(20) | non |  | `'ACTIVE'::character varying` |  |
| `version_label` | varchar(20) | non |  | `'v1'::character varying` |  |
| `ref_type` | varchar(20) | oui |  |  |  |
| `ref_id` | int8 | oui |  |  |  |
| `metadata` | jsonb | non |  | `'{}'::jsonb` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `embedding` | vector | oui |  |  |  |
| `parent_node_id` | int8 | oui | FK → `knowledge_nodes.id` |  | SET NULL |
| `embedding_model` | varchar(120) | oui |  |  |  |
| `origin` | varchar(10) | non |  | `'PEOPLE'::character varying` |  |

### `knowledge_edges`

9 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('knowledge_edges_id_seq'::regcla` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `from_node_id` | int8 | non | FK → `knowledge_nodes.id`, UK |  | CASCADE |
| `to_node_id` | int8 | non | FK → `knowledge_nodes.id`, UK |  | CASCADE |
| `relation_type` | varchar(40) | non | UK |  |  |
| `weight` | float8 | non |  | `1.0` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `auto` | bool | non |  | `false` |  |

### `analysis_job`

15 colonnes · 4 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('analysis_job_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | non | FK → `projects.id` |  | CASCADE |
| `user_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `depth` | varchar(8) | non |  | `'QUICK'::character varying` |  |
| `status` | varchar(24) | non |  | `'QUEUED'::character varying` |  |
| `question` | text | oui |  |  |  |
| `answer` | text | oui |  |  |  |
| `error` | text | oui |  |  |  |
| `brief_id` | int8 | oui | FK → `decision_brief.id` |  | SET NULL |
| `dismissed` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `decision_brief`

17 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('decision_brief_id_seq'::regclas` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | non | FK → `projects.id` |  | CASCADE |
| `situation` | text | non |  | `''::text` |  |
| `risks_json` | text | non |  | `'[]'::text` |  |
| `snapshot_total` | int8 | non |  | `0` |  |
| `snapshot_open` | int8 | non |  | `0` |  |
| `snapshot_in_progress` | int8 | non |  | `0` |  |
| `snapshot_completed` | int8 | non |  | `0` |  |
| `snapshot_overdue` | int8 | non |  | `0` |  |
| `snapshot_due_soon` | int8 | non |  | `0` |  |
| `mode` | varchar(16) | non |  | `'generated'::character varying` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `origin` | varchar(10) | oui |  |  |  |

### `decision_priority`

12 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('decision_priority_id_seq'::regc` |  |
| `brief_id` | int8 | non | FK → `decision_brief.id` |  | CASCADE |
| `level` | varchar(8) | non |  | `'MEDIUM'::character varying` |  |
| `title` | varchar(500) | non |  |  |  |
| `rationale` | text | non |  | `''::text` |  |
| `status` | varchar(16) | non |  | `'NEW'::character varying` |  |
| `issue_id` | int8 | oui | FK → `issues.id` |  | SET NULL |
| `position` | int4 | non |  | `0` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `saved_chart`

9 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('saved_chart_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `title` | varchar(200) | non |  |  |  |
| `spec_json` | text | non |  |  |  |
| `created_by_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `ai_model_choices`

3 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `user_id` | int8 | non | PK, FK → `users.id` |  | CASCADE |
| `model` | varchar(128) | non |  |  |  |
| `chosen_at` | timestamp | non |  |  |  |

### `model_capability_runs`

14 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('model_capability_runs_id_seq'::` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `started_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `started_at` | timestamp | non |  |  |  |
| `finished_at` | timestamp | oui |  |  |  |
| `model` | varchar(128) | non |  |  |  |
| `suite_version` | int4 | non |  |  |  |
| `total` | int4 | non |  |  |  |
| `passed` | int4 | non |  | `0` |  |
| `suite` | varchar(32) | non |  | `'capability'::character varying` |  |
| `load_ms` | int8 | oui |  |  |  |
| `memory_bytes` | int8 | oui |  |  |  |
| `gpu_bytes` | int8 | oui |  |  |  |
| `load_problem` | varchar(16) | oui |  |  |  |

### `model_capability_results`

12 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('model_capability_results_id_seq` |  |
| `run_id` | int8 | non | FK → `model_capability_runs.id`, UK |  | CASCADE |
| `case_key` | varchar(64) | non | UK |  |  |
| `capability` | varchar(32) | non |  |  |  |
| `passed` | bool | non |  |  |  |
| `details` | text | non |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `duration_ms` | int8 | oui |  |  |  |
| `person_passed` | bool | oui |  |  |  |
| `person_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `person_at` | timestamp | oui |  |  |  |
| `too_slow` | bool | non |  | `false` |  |

### `model_blind_trials`

10 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('model_blind_trials_id_seq'::reg` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `project_id` | int8 | non |  |  |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `issue_key` | varchar(64) | non |  |  |  |
| `task` | varchar(32) | non |  |  |  |
| `started_at` | timestamp | non |  |  |  |
| `decided_at` | timestamp | oui |  |  |  |
| `chosen_letter` | varchar(1) | oui |  |  |  |

### `model_blind_trial_answers`

7 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('model_blind_trial_answers_id_se` |  |
| `trial_id` | int8 | non | FK → `model_blind_trials.id`, UK |  | CASCADE |
| `letter` | varchar(1) | non | UK |  |  |
| `model` | varchar(128) | non |  |  |  |
| `answer` | text | oui |  |  |  |
| `duration_ms` | int8 | oui |  |  |  |
| `too_slow` | bool | non |  | `false` |  |

## 4.4 Authentification et sécurité

Les comptes et les mots de passe sont délégués à Keycloak. L'application garde ce qu'elle gère elle-même : double authentification (TOTP), clés d'accès (passkeys), jetons d'accès personnels, sessions de l'app desktop, codes à usage unique, jetons anti-CSRF et journal d'audit.

### `otp_verification`

17 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | uuid | non | PK | `uuid_generate_v4()` |  |
| `user_id` | int8 | oui | FK → `users.id` |  | CASCADE |
| `otp_code` | varchar(10) | non |  |  |  |
| `otp_type` | varchar(30) | non |  |  |  |
| `otp_status` | varchar(20) | non |  | `'PENDING'::otp_status` |  |
| `email` | varchar(255) | non |  |  |  |
| `attempts` | int4 | non |  | `0` |  |
| `max_attempts` | int4 | non |  | `5` |  |
| `expires_at` | timestamp | non |  |  |  |
| `verified_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `keycloak_id` | varchar(100) | oui |  |  |  |
| `plan_type` | varchar(20) | oui |  |  |  |
| `company_name` | varchar(255) | oui |  |  |  |
| `phone_number` | varchar(20) | oui |  |  |  |
| `enterprise_message` | text | oui |  |  |  |

### `oauth_states`

7 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `state` | varchar(64) | non | PK |  |  |
| `provider` | varchar(32) | non |  |  |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `now()` |  |
| `expires_at` | timestamp | non |  |  |  |
| `return_to` | varchar(500) | oui |  |  |  |

### `audit_logs`

9 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('audit_logs_id_seq'::regclass)` |  |
| `workspace_id` | int8 | oui | FK → `workspaces.id` |  | SET NULL |
| `actor_user_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `action` | varchar(64) | non |  |  |  |
| `entity_type` | varchar(64) | oui |  |  |  |
| `entity_id` | varchar(64) | oui |  |  |  |
| `details` | text | oui |  |  |  |
| `ip_address` | varchar(45) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `user_two_factor`

6 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('user_two_factor_id_seq'::regcla` |  |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `secret` | varchar(64) | non |  |  |  |
| `enabled` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `confirmed_at` | timestamp | oui |  |  |  |

### `user_credentials`

14 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `credential_id` | varchar(1000) | non | PK |  |  |
| `user_entity_user_id` | varchar(128) | non | FK → `users.passkey_handle` |  | CASCADE |
| `public_key` | bytea | non |  |  |  |
| `signature_count` | int8 | oui |  |  |  |
| `uv_initialized` | bool | oui |  |  |  |
| `backup_eligible` | bool | non |  |  |  |
| `authenticator_transports` | varchar(1000) | oui |  |  |  |
| `public_key_credential_type` | varchar(100) | oui |  |  |  |
| `backup_state` | bool | non |  |  |  |
| `attestation_object` | bytea | oui |  |  |  |
| `attestation_client_data_json` | bytea | oui |  |  |  |
| `created` | timestamp | oui |  |  |  |
| `last_used` | timestamp | oui |  |  |  |
| `label` | varchar(1000) | non |  |  |  |

### `personal_access_tokens`

12 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('personal_access_tokens_id_seq':` |  |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `name` | varchar(80) | non |  |  |  |
| `token_hash` | varchar(64) | non | UK |  |  |
| `token_hint` | varchar(16) | non |  |  |  |
| `expires_at` | timestamp | oui |  |  |  |
| `last_used_at` | timestamp | oui |  |  |  |
| `revoked_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `desktop_sessions`

11 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('desktop_sessions_id_seq'::regcl` |  |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `name` | varchar(80) | non |  |  |  |
| `token_hash` | varchar(64) | non | UK |  |  |
| `expires_at` | timestamp | non |  |  |  |
| `last_used_at` | timestamp | oui |  |  |  |
| `revoked_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

## 4.5 Facturation et licences

Les organisations du service en ligne : une équipe, son offre (un essai, une offre donnée à la main, une offre payée), ses sièges, la fin de la période couverte, et ses membres avec leur rôle. Le nom d'une équipe n'est pas fait que de blancs : la licence le porte et l'app le montre. Une personne est dans une organisation au plus. Le service signe la licence de l'app desktop d'après elles, à chaque demande, sans la garder. Une organisation s'efface avec ses membres 90 jours après la fin de son offre ; à l'effacement d'un compte, la personne quitte la sienne ; celle qu'elle possède passe à son membre le plus ancien, un admin d'abord, et une organisation sans personne d'autre part avec le compte. Le propriétaire est le membre `OWNER`, un seul par organisation, écrit là seulement. Une équipe payée par Stripe garde son client et son abonnement Stripe, le statut de l'abonnement, sa période (au mois ou à l'année) et son prochain renouvellement, tels que les webhooks les écrivent (V141) ; seul le propriétaire paie, et une offre donnée à la main ne remplace pas un abonnement qui court. La dernière page de paiement que chaque personne a ouverte est retenue, pour qu'une seule puisse se payer à la fois. L'effacement du propriétaire efface ces identifiants et fait effacer le client chez Stripe, qui arrête l'abonnement : jusqu'à ce que Stripe l'ait fait, seuls ces identifiants restent, et la demande se refait chaque heure. Chaque événement de Stripe traité est noté une fois, et gardé 30 jours. Les abonnements de l'ancienne facturation (`subscriptions`, `subscription_history`, avant le 16/10/2026) restent en base sans que rien ne les lise. Aucune donnée de carte n'est stockée : le paiement est délégué au prestataire.

### `organizations`

15 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('organizations_id_seq'::regclass` |  |
| `uuid` | uuid | non | UK |  |  |
| `name` | varchar(120) | non |  |  |  |
| `plan` | varchar(16) | non |  |  |  |
| `seats` | int4 | non |  |  |  |
| `paid_until` | timestamp | non |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `stripe_customer_id` | varchar(255) | oui | UK |  |  |
| `stripe_subscription_id` | varchar(255) | oui | UK |  |  |
| `subscription_status` | varchar(24) | oui |  |  |  |
| `subscription_interval` | varchar(5) | oui |  |  |  |
| `renews_at` | timestamp | oui |  |  |  |

### `organization_members`

8 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('organization_members_id_seq'::r` |  |
| `organization_id` | int8 | non | FK → `organizations.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `role` | varchar(16) | non |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `stripe_events`

3 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | varchar(255) | non | PK |  |  |
| `type` | varchar(100) | non |  |  |  |
| `received_at` | timestamp | non |  |  |  |

### `stripe_checkouts`

3 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `user_id` | int8 | non | PK, FK → `users.id` |  | CASCADE |
| `session_id` | varchar(255) | non |  |  |  |
| `opened_at` | timestamp | non |  |  |  |

### `stripe_erasures`

7 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('stripe_erasures_id_seq'::regcla` |  |
| `stripe_customer_id` | varchar(255) | oui |  |  |  |
| `stripe_subscription_id` | varchar(255) | oui |  |  |  |
| `stripe_checkout_session_id` | varchar(255) | oui |  |  |  |
| `attempts` | int4 | non |  | `0` |  |
| `created_at` | timestamp | non |  |  |  |
| `tried_at` | timestamp | oui |  |  |  |

### `subscriptions`

19 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('subscriptions_id_seq'::regclass` |  |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `plan_type` | varchar(20) | non |  |  |  |
| `status` | vector | non |  | `'ACTIVE'::plan_status` |  |
| `stripe_subscription_id` | varchar(100) | oui | UK |  |  |
| `stripe_customer_id` | varchar(100) | oui |  |  |  |
| `stripe_price_id` | varchar(100) | oui |  |  |  |
| `amount` | numeric | oui |  |  |  |
| `currency` | varchar(3) | oui |  | `'EUR'::character varying` |  |
| `billing_interval` | varchar(20) | oui |  |  |  |
| `current_period_start` | timestamp | oui |  |  |  |
| `current_period_end` | timestamp | oui |  |  |  |
| `trial_end` | timestamp | oui |  |  |  |
| `cancel_at_period_end` | bool | non |  | `false` |  |
| `canceled_at` | timestamp | oui |  |  |  |
| `started_at` | timestamp | oui |  |  |  |
| `ended_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |

### `subscription_history`

14 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | uuid | non | PK | `uuid_generate_v4()` |  |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `plan_type` | varchar(20) | non |  |  |  |
| `plan_status` | vector | non |  |  |  |
| `stripe_subscription_id` | varchar(255) | oui |  |  |  |
| `stripe_invoice_id` | varchar(255) | oui |  |  |  |
| `amount_paid` | numeric | oui |  |  |  |
| `currency` | varchar(3) | oui |  | `'EUR'::character varying` |  |
| `period_start` | timestamp | oui |  |  |  |
| `period_end` | timestamp | oui |  |  |  |
| `event_type` | varchar(100) | non |  |  |  |
| `event_data` | jsonb | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `stripe_event_id` | varchar(100) | oui |  |  |  |

## 4.6 Intégrations et communications

Connecteurs externes, webhooks et leurs envois, notifications et leurs préférences. Les identifiants de connecteurs sont chiffrés en base (AES-256-GCM). Une connexion appartient à une personne ; l'entreprise choisit où TaskForce range ce qu'il écrit.

### `integrations`

7 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('integrations_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `provider` | varchar(32) | non | UK |  |  |
| `access_token` | text | non |  |  |  |
| `meta` | jsonb | non |  | `'{}'::jsonb` |  |
| `installed_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `connected_at` | timestamp | non |  | `now()` |  |

### `connector_connection`

15 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('connector_connection_id_seq'::r` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `connector_key` | varchar(64) | non |  |  |  |
| `config` | text | non |  | `'{}'::text` |  |
| `connected_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `owner_id` | int8 | oui | FK → `users.id` |  | CASCADE |
| `scope` | varchar(16) | non |  | `'WORKSPACE'::character varying` |  |
| `state` | varchar(24) | non |  | `'CONNECTED'::character varying` |  |
| `account_label` | varchar(255) | oui |  |  |  |
| `tools_pin` | text | oui |  |  |  |
| `pinned_at` | timestamp | oui |  |  |  |

### `mcp_oauth_states`

24 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `state` | varchar(64) | non | PK |  |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `connector_key` | varchar(64) | non |  |  |  |
| `mcp_url` | text | non |  |  |  |
| `code_verifier` | text | non |  |  |  |
| `token_endpoint` | text | non |  |  |  |
| `client_id` | varchar(255) | non |  |  |  |
| `client_secret` | text | oui |  |  |  |
| `redirect_uri` | text | non |  |  |  |
| `scope` | text | oui |  |  |  |
| `issuer` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `expires_at` | timestamp | non |  |  |  |
| `return_to` | varchar(500) | oui |  |  |  |
| `mcp_name` | varchar(60) | oui |  |  |  |
| `shared` | bool | non |  | `false` |  |
| `allow_writes` | bool | non |  | `false` |  |
| `resource` | text | oui |  |  |  |
| `revocation_endpoint` | text | oui |  |  |  |
| `client_source` | varchar(16) | oui |  |  |  |
| `iss_required` | bool | non |  | `false` |  |
| `code` | text | oui |  |  |  |
| `finish_hash` | varchar(64) | oui |  |  |  |

### `webhooks`

10 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('webhooks_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `url` | varchar(512) | non |  |  |  |
| `secret` | text | oui |  |  |  |
| `event_types` | ARRAY | non |  | `'{}'::text[]` |  |
| `active` | bool | non |  | `true` |  |
| `last_fired_at` | timestamp | oui |  |  |  |
| `last_status` | int4 | oui |  |  |  |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `now()` |  |

### `webhook_deliveries`

15 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('webhook_deliveries_id_seq'::reg` |  |
| `webhook_id` | int8 | non | FK → `webhooks.id` |  | CASCADE |
| `delivery_id` | uuid | non | UK |  |  |
| `event_type` | varchar(64) | non |  |  |  |
| `payload` | text | non |  |  |  |
| `status` | varchar(16) | non |  | `'PENDING'::character varying` |  |
| `attempts` | int4 | non |  | `0` |  |
| `next_attempt_at` | timestamp | non |  | `now()` |  |
| `last_status` | int4 | oui |  |  |  |
| `last_error` | varchar(500) | oui |  |  |  |
| `delivered_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `slack_channels`

7 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('slack_channels_id_seq'::regclas` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `channel_id` | varchar(64) | non |  |  |  |
| `channel_name` | varchar(128) | non |  |  |  |
| `event_types` | ARRAY | non |  | `'{}'::text[]` |  |
| `active` | bool | non |  | `true` |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `issue_github_links`

13 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('issue_github_links_id_seq'::reg` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `link_type` | varchar(16) | non |  |  |  |
| `repo_full_name` | varchar(255) | non |  |  |  |
| `pr_number` | int4 | oui |  |  |  |
| `pr_url` | varchar(512) | oui |  |  |  |
| `commit_sha` | varchar(40) | oui |  |  |  |
| `commit_url` | varchar(512) | oui |  |  |  |
| `title` | varchar(500) | oui |  |  |  |
| `status` | varchar(16) | non |  | `'OPEN'::character varying` |  |
| `linked_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `linked_at` | timestamp | non |  | `now()` |  |
| `status_checked_at` | timestamp | oui |  |  |  |

### `notifications`

15 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('notifications_id_seq'::regclass` |  |
| `recipient_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `actor_id` | int8 | oui | FK → `users.id` |  | SET NULL |
| `type` | varchar(50) | non |  |  |  |
| `urgency` | varchar(20) | non |  | `'info'::character varying` |  |
| `read` | bool | non |  | `false` |  |
| `acknowledged` | bool | non |  | `false` |  |
| `title` | varchar(512) | non |  |  |  |
| `body` | text | oui |  |  |  |
| `issue_identifier` | varchar(50) | oui |  |  |  |
| `issue_url` | varchar(512) | oui |  |  |  |
| `project_name` | varchar(255) | oui |  |  |  |
| `project_url` | varchar(512) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `notification_preferences`

9 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('notification_preferences_id_seq` |  |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `event_key` | varchar(50) | non | UK |  |  |
| `in_app` | bool | non |  | `true` |  |
| `email` | bool | non |  | `false` |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `connector_app`

11 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('connector_app_id_seq'::regclass` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `connector_key` | varchar(64) | non |  |  |  |
| `client_id` | varchar(512) | non |  |  |  |
| `client_secret` | text | oui |  |  |  |
| `saved_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `issuer` | text | oui |  |  |  |

### `mcp_oauth_client`

6 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('mcp_oauth_client_id_seq'::regcl` |  |
| `issuer` | text | non |  |  |  |
| `redirect_uri` | text | non |  |  |  |
| `client_id` | varchar(512) | non |  |  |  |
| `client_secret` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

### `storage_targets`

15 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('storage_targets_id_seq'::regcla` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | oui | FK → `projects.id` |  | CASCADE |
| `kind` | varchar(24) | non |  |  |  |
| `connector_key` | varchar(64) | oui |  |  |  |
| `drive_id` | varchar(255) | oui |  |  |  |
| `folder_id` | varchar(512) | oui |  |  |  |
| `folder_name` | varchar(255) | oui |  |  |  |
| `folder_url` | text | oui |  |  |  |
| `local_path` | text | oui |  |  |  |
| `chosen_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `stored_documents`

23 colonnes · 4 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('stored_documents_id_seq'::regcl` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | oui | FK → `projects.id` |  | SET NULL |
| `title` | varchar(255) | non |  |  |  |
| `file_name` | varchar(255) | non |  |  |  |
| `media_type` | varchar(127) | non |  |  |  |
| `size_bytes` | int8 | non |  |  |  |
| `sha256` | varchar(64) | non |  |  |  |
| `kind` | varchar(24) | non |  |  |  |
| `connector_key` | varchar(64) | oui |  |  |  |
| `location` | text | non |  |  |  |
| `drive_id` | varchar(255) | oui |  |  |  |
| `folder_name` | varchar(255) | oui |  |  |  |
| `web_url` | text | oui |  |  |  |
| `version` | varchar(255) | oui |  |  |  |
| `requested_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `approved_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `via` | varchar(24) | non |  |  |  |
| `record_id` | uuid | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

## 4.7 Documentation, tableaux de bord, prospects et retours

Pages de documentation collaborative, composition du tableau de bord par utilisateur, demandes commerciales, et retours envoyés depuis l'app.

### `pages`

8 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('pages_id_seq'::regclass)` |  |
| `project_id` | int8 | non | FK → `projects.id` |  | CASCADE |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `title` | varchar(500) | non |  |  |  |
| `emoji` | varchar(10) | non |  | `'📄'::character varying` |  |
| `content` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `updated_at` | timestamp | non |  | `now()` |  |

### `dashboard_cards`

12 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('dashboard_cards_id_seq'::regcla` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `card_type` | varchar(40) | non |  |  |  |
| `title` | varchar(200) | oui |  |  |  |
| `config` | jsonb | non |  | `'{}'::jsonb` |  |
| `time_range` | varchar(10) | oui |  |  |  |
| `position` | int4 | non |  | `0` |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `enterprise_inquiries`

16 colonnes · 0 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | uuid | non | PK | `uuid_generate_v4()` |  |
| `full_name` | varchar(255) | non |  |  |  |
| `email` | varchar(255) | non |  |  |  |
| `team_size` | varchar(50) | non |  |  |  |
| `message` | text | oui |  |  |  |
| `status` | varchar(50) | non |  | `'NEW'::character varying` |  |
| `created_account` | bool | oui |  | `false` |  |
| `user_id` | int8 | oui |  |  |  |
| `assigned_to` | varchar(100) | oui |  |  |  |
| `notes` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `updated_at` | timestamp | non |  | `CURRENT_TIMESTAMP` |  |
| `contacted_at` | timestamp | oui |  |  |  |
| `converted_at` | timestamp | oui |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `feedback`

6 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('feedback_id_seq'::regclass)` |  |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `category` | varchar(20) | non |  |  |  |
| `message` | text | non |  |  |  |
| `context` | varchar(255) | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

## 4.8 Délégation aux agents de code

Les tickets confiés à un agent de code (Claude Code par le runner local, ou GitHub Copilot) : chaque exécution, sa chronologie, les actions de l'agent qui attendent la décision de la personne qui a délégué, et le dossier de preuve de la mission. Ce dossier est un journal chaîné, ajouté et jamais modifié : chaque événement porte l'empreinte du précédent, et celle du dernier, posée sur `delivery_runs.evidence_root`, le scelle. Depuis TF-J2-7 (V135), le dossier tient à sa propre ligne, `mission_dossiers`, qui ne dépend que de l'espace et survit à l'issue ; ses sceaux signés (`mission_dossier_seals`), les textes gardés à côté de la chaîne (`mission_dossier_texts`) et les identifiants opaques des personnes (`mission_people`) l'accompagnent, et la base refuse de changer ou d'effacer un événement, un sceau ou la ligne du dossier : un dossier ne part qu'avec son espace. `delivery_run_reads` garde ce qu'une mission a lu par le serveur MCP, une ligne par outil (V142) : le nombre d'appels, et les textes du dehors que ses réponses ont rendus, chacun avec sa clé, d'où il vient et son niveau (`text` rendu en entier, `titles` vu par son titre seul).

### `delivery_runs`

44 colonnes · 4 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_runs_id_seq'::regclass` |  |
| `issue_id` | int8 | non | FK → `issues.id` |  | CASCADE |
| `provider_key` | varchar(40) | non |  |  |  |
| `model` | varchar(80) | oui |  |  |  |
| `status` | varchar(16) | non |  | `'QUEUED'::character varying` |  |
| `external_ref` | varchar(200) | oui |  |  |  |
| `summary` | text | oui |  |  |  |
| `result_url` | varchar(1000) | oui |  |  |  |
| `error` | text | oui |  |  |  |
| `started_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `claimed_by` | varchar(120) | oui |  |  |  |
| `claimed_at` | timestamp | oui |  |  |  |
| `heartbeat_at` | timestamp | oui |  |  |  |
| `rules_version` | int4 | oui |  |  |  |
| `rules_digest` | varchar(71) | oui |  |  |  |
| `evidence_root` | varchar(71) | oui |  |  |  |
| `refused` | bool | non |  | `false` |  |
| `branch` | varchar(255) | oui |  |  |  |
| `commits` | int4 | oui |  |  |  |
| `tests_command` | varchar(500) | oui |  |  |  |
| `tests_ran` | bool | oui |  |  |  |
| `tests_passed` | bool | oui |  |  |  |
| `tests_passed_count` | int4 | oui |  |  |  |
| `tests_total` | int4 | oui |  |  |  |
| `ended_at` | timestamp | oui |  |  |  |
| `outcome` | varchar(16) | oui |  |  |  |
| `outcome_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `outcome_at` | timestamp | oui |  |  |  |
| `outcome_reason` | varchar(2000) | oui |  |  |  |
| `parent_run_id` | int8 | oui | FK → `delivery_runs.id` |  | SET NULL |
| `base_sha` | varchar(64) | oui |  |  |  |
| `agent_session` | varchar(64) | oui |  |  |  |
| `work_mode` | varchar(8) | oui |  |  |  |
| `changes_more` | int4 | non |  | `0` |  |
| `branch_gone` | bool | non |  | `false` |  |
| `tests_stale` | bool | non |  | `false` |  |
| `follow_up` | jsonb | oui |  |  |  |
| `origin` | varchar(16) | oui |  |  |  |
| `origin_run_id` | int8 | oui |  |  |  |
| `evidence_runner_seq` | int4 | non |  | `0` |  |

### `delivery_run_events`

10 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_events_id_seq'::re` |  |
| `run_id` | int8 | non | FK → `delivery_runs.id`, UK |  | CASCADE |
| `seq` | int4 | non | UK |  |  |
| `kind` | varchar(16) | non |  |  |  |
| `tool` | varchar(120) | oui |  |  |  |
| `text` | varchar(2000) | non |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |

### `delivery_run_approvals`

29 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_approvals_id_seq':` |  |
| `run_id` | int8 | non | FK → `delivery_runs.id` |  | CASCADE |
| `tool` | varchar(120) | non |  |  |  |
| `summary` | varchar(4000) | non |  |  |  |
| `status` | varchar(16) | non |  | `'PENDING'::character varying` |  |
| `expires_at` | timestamp | non |  |  |  |
| `decided_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `decided_at` | timestamp | oui |  |  |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |
| `created_by` | varchar(255) | oui |  |  |  |
| `updated_by` | varchar(255) | oui |  |  |  |
| `asked_by` | varchar(16) | non |  | `'agent'::character varying` |  |
| `action` | varchar(40) | oui |  |  |  |
| `rule_id` | varchar(120) | oui |  |  |  |
| `rule_reason` | varchar(500) | oui |  |  |  |
| `scope` | varchar(16) | oui |  |  |  |
| `approvers` | jsonb | oui |  |  |  |
| `signatures` | int4 | non |  | `1` |  |
| `separate_roles` | bool | non |  | `false` |  |
| `binding` | bool | non |  | `false` |  |
| `covers` | varchar(32) | oui |  |  |  |
| `choice` | varchar(16) | oui |  |  |  |
| `delivery` | jsonb | oui |  |  |  |
| `covered_by` | int8 | oui |  |  |  |
| `used_at` | timestamp | oui |  |  |  |
| `not_covered` | varchar(16) | oui |  |  |  |
| `not_covered_by` | int8 | oui |  |  |  |
| `unshown_commits` | int4 | oui |  |  |  |

### `delivery_run_approval_signatures`

5 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_approval_signature` |  |
| `approval_id` | int8 | non | FK → `delivery_run_approvals.id`, UK |  | CASCADE |
| `user_id` | int8 | oui | FK → `users.id`, UK |  | SET NULL |
| `allow` | bool | non |  |  |  |
| `signed_at` | timestamp | non |  | `now()` |  |

### `delivery_run_evidence`

10 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_evidence_id_seq'::` |  |
| `run_id` | int8 | non | FK → `mission_dossiers.run_id`, UK |  | CASCADE |
| `seq` | int4 | non | UK |  |  |
| `at` | varchar(32) | non |  |  |  |
| `type` | varchar(32) | non |  |  |  |
| `actor_kind` | varchar(16) | non |  |  |  |
| `actor_id` | varchar(255) | non |  |  |  |
| `data` | text | non |  |  |  |
| `prev` | varchar(71) | non |  |  |  |
| `hash` | varchar(71) | non |  |  |  |

### `delivery_run_changes`

12 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_changes_id_seq'::r` |  |
| `run_id` | int8 | non | FK → `delivery_runs.id` |  | CASCADE |
| `path` | varchar(1024) | non |  |  |  |
| `status` | varchar(16) | non |  |  |  |
| `added` | int4 | oui |  |  |  |
| `removed` | int4 | oui |  |  |  |
| `is_binary` | bool | non |  | `false` |  |
| `truncated` | bool | non |  | `false` |  |
| `withheld` | bool | non |  | `false` |  |
| `revision` | varchar(64) | non |  |  |  |
| `body` | text | oui |  |  |  |
| `updated_at` | timestamp | non |  |  |  |

### `delivery_run_commands`

11 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_commands_id_seq'::` |  |
| `run_id` | int8 | non | FK → `delivery_runs.id` |  | CASCADE |
| `kind` | varchar(16) | non |  |  |  |
| `path` | varchar(1024) | oui |  |  |  |
| `text` | varchar(2000) | oui |  |  |  |
| `status` | varchar(16) | non |  | `'PENDING'::character varying` |  |
| `message` | varchar(1000) | oui |  |  |  |
| `requested_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  |  |  |
| `taken_at` | timestamp | oui |  |  |  |
| `ended_at` | timestamp | oui |  |  |  |

### `delivery_run_reads`

7 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('delivery_run_reads_id_seq'::reg` |  |
| `run_id` | int8 | non | FK → `delivery_runs.id`, UK |  | CASCADE |
| `tool` | varchar(64) | non | UK |  |  |
| `calls` | int4 | non |  | `0` |  |
| `origins` | jsonb | non |  | `'[]'::jsonb` |  |
| `created_at` | timestamp | non |  |  |  |
| `updated_at` | timestamp | non |  |  |  |

### `mission_dossiers`

11 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `run_id` | int8 | non | PK |  |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | oui |  |  |  |
| `issue_id` | int8 | oui |  |  |  |
| `issue_key` | varchar(80) | oui |  |  |  |
| `delegated_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `rules_bundle` | text | oui |  |  |  |
| `created_at` | timestamp | non |  | `now()` |  |
| `link_id` | varchar(32) | oui | UK |  |  |
| `witnessed_at` | timestamp | oui |  |  |  |
| `witness_tried_at` | timestamp | oui |  |  |  |

### `mission_dossier_seals`

8 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('mission_dossier_seals_id_seq'::` |  |
| `run_id` | int8 | non | FK → `mission_dossiers.run_id`, UK |  | CASCADE |
| `seq` | int4 | non | UK |  |  |
| `root` | varchar(71) | non |  |  |  |
| `sealed_at` | varchar(32) | non |  |  |  |
| `key_id` | varchar(71) | non |  |  |  |
| `envelope` | text | non |  |  |  |
| `late` | bool | non |  | `false` |  |

### `mission_dossier_texts`

9 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('mission_dossier_texts_id_seq'::` |  |
| `run_id` | int8 | non | FK → `mission_dossiers.run_id`, UK |  | CASCADE |
| `hash` | varchar(71) | non | UK |  |  |
| `kind` | varchar(16) | non |  |  |  |
| `salt` | varchar(32) | oui |  |  |  |
| `body` | text | oui |  |  |  |
| `person` | varchar(48) | oui |  |  |  |
| `erased_at` | timestamp | oui |  |  |  |
| `erased_by` | int8 | oui | FK → `users.id` |  | SET NULL |

### `mission_people`

5 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('mission_people_id_seq'::regclas` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id`, UK |  | CASCADE |
| `person` | varchar(48) | non | UK |  |  |
| `created_at` | timestamp | non |  | `now()` |  |

## 4.9 Règles du harnais, dossiers de Cortex et évaluations

Ce qui encadre les agents au-delà d'une mission. Les processus de l'espace, chaque version immuable avec son auteur et son empreinte. Les règles de l'espace, versionnées, jugent à la fois les actions des agents de code et les outils que Cortex veut lancer ; sans version enregistrée, la table par défaut s'applique. Les sources de l'espace sont les adresses du web que ses propriétaires et administrateurs donnent aux agents, qui les lisent sans demander (ADR-032, V139). Chaque réponse de Cortex qui appelle un outil garde un dossier chaîné, au format de celui d'une mission, et la banque d'évaluations fige des cas tirés de ces dossiers pour les rejouer avec un modèle nommé, sans jamais toucher l'espace.

### `harness_rule_sets`

12 colonnes · 4 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('harness_rule_sets_id_seq'::regc` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `version` | int4 | non | UK |  |  |
| `rules` | jsonb | non |  |  |  |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `now()` |  |
| `scope` | varchar(16) | non |  | `'WORKSPACE'::character varying` |  |
| `project_id` | int8 | oui | FK → `projects.id` |  | CASCADE |
| `process_key` | varchar(80) | oui |  |  |  |
| `role` | varchar(16) | oui |  |  |  |
| `user_id` | int8 | oui | FK → `users.id` |  | CASCADE |
| `digest` | varchar(71) | oui |  |  |  |

### `workspace_sources`

6 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('workspace_sources_id_seq'::regc` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id`, UK |  | CASCADE |
| `url` | varchar(2048) | non | UK |  |  |
| `note` | varchar(300) | oui |  |  |  |
| `added_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `added_at` | timestamp | non |  |  |  |

### `process_definitions`

6 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('process_definitions_id_seq'::re` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `project_id` | int8 | non | FK → `projects.id`, UK |  | CASCADE |
| `process_key` | varchar(80) | non | UK |  |  |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `now()` |  |

### `process_versions`

8 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('process_versions_id_seq'::regcl` |  |
| `definition_id` | int8 | non | FK → `process_definitions.id`, UK |  | CASCADE |
| `version` | int4 | non | UK |  |  |
| `name` | varchar(200) | non |  |  |  |
| `model` | jsonb | non |  |  |  |
| `digest` | varchar(71) | non |  |  |  |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  | `now()` |  |

### `cortex_records`

5 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | uuid | non | PK |  |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `user_id` | int8 | non | FK → `users.id` |  | CASCADE |
| `created_at` | timestamp | non |  |  |  |
| `root` | varchar(71) | oui |  |  |  |

### `cortex_record_events`

10 colonnes · 1 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('cortex_record_events_id_seq'::r` |  |
| `record_id` | uuid | non | FK → `cortex_records.id`, UK |  | CASCADE |
| `seq` | int4 | non | UK |  |  |
| `at` | varchar(32) | non |  |  |  |
| `type` | varchar(32) | non |  |  |  |
| `actor_kind` | varchar(16) | non |  |  |  |
| `actor_id` | varchar(255) | non |  |  |  |
| `data` | text | non |  |  |  |
| `prev` | varchar(71) | non |  |  |  |
| `hash` | varchar(71) | non |  |  |  |

### `eval_cases`

14 colonnes · 3 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('eval_cases_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `created_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `created_at` | timestamp | non |  |  |  |
| `criteria_at` | timestamp | non |  |  |  |
| `source_record` | uuid | oui | FK → `cortex_records.id` |  | SET NULL |
| `title` | varchar(200) | non |  |  |  |
| `question` | text | non |  |  |  |
| `asked_on` | date | non |  |  |  |
| `notes` | text | non |  |  |  |
| `cassette` | text | non |  |  |  |
| `criteria` | text | non |  |  |  |
| `archived` | bool | non |  | `false` |  |
| `context` | text | non |  | `'{}'::text` |  |

### `eval_runs`

8 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('eval_runs_id_seq'::regclass)` |  |
| `workspace_id` | int8 | non | FK → `workspaces.id` |  | CASCADE |
| `started_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `started_at` | timestamp | non |  |  |  |
| `finished_at` | timestamp | oui |  |  |  |
| `model` | varchar(128) | non |  |  |  |
| `total` | int4 | non |  |  |  |
| `passed` | int4 | non |  | `0` |  |

### `eval_results`

6 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `id` | int8 | non | PK | `nextval('eval_results_id_seq'::regclass)` |  |
| `run_id` | int8 | non | FK → `eval_runs.id`, UK |  | CASCADE |
| `case_id` | int8 | non | FK → `eval_cases.id`, UK |  | CASCADE |
| `passed` | bool | non |  |  |  |
| `details` | text | non |  |  |  |
| `created_at` | timestamp | non |  |  |  |

### `eval_bank_settings`

4 colonnes · 2 clé(s) étrangère(s).

| Colonne | Type | Nullable | Clés | Défaut | ON DELETE |
|---|---|:--:|---|---|---|
| `workspace_id` | int8 | non | PK, FK → `workspaces.id` |  | CASCADE |
| `enabled` | bool | non |  |  |  |
| `updated_by` | int8 | oui | FK → `users.id` |  | SET NULL |
| `updated_at` | timestamp | non |  |  |  |

> Voir aussi : [[Modele_Donnees_MCD_MLD]] · [[Table_Reconciliation]].
