---
id: accessibilite
title: Audit d'accessibilité (RGAA / WCAG 2.1 AA)
doc_type: reference
statut: active
version: 1.2
date: "23/12/2026"
auteur: Pierre MICHEL
tags: [accessibilite, rgaa, wcag, a11y, axe, c13, c15]
---

# Audit d'accessibilité — RGAA / WCAG 2.1 AA

> Compétences **C13 (UI accessible)** / **C15 (UX, accessibilité)** — Bloc 2. Audit **automatisé**
> (axe-core) sur l'app en marche + revue des composants. Base : shadcn/ui sur **Radix UI**
> (accessible par construction : rôles ARIA, navigation clavier, focus management natifs).

## 1. Méthode

- **Outil** : **axe-core 4.11** (moteur des DevTools accessibilité) injecté dans les pages via Playwright,
  jeu de règles **WCAG 2.1 A + AA** (`wcag2a, wcag2aa, wcag21a, wcag21aa`).
- **Script** : `frontend/e2e/a11y.spec.ts` — scanne les pages clés sur la stack réelle, journalise les
  violations par impact (critical / serious / moderate / minor) et échoue sur les **critiques**.
- **Rejouer** : `cd frontend && npm run e2e -- a11y.spec.ts`.

## 2. Résultats (05/07/2026)

| Page | critical | serious | Verdict |
| --- | :--: | :--: | --- |
| `/auth/login` | 0 | 0 | ✅ conforme |
| Dashboard | 0 | 0 | ✅ conforme |
| **Membres** | **26 → 0** (corrigé) | 2 | 🟡 |

- **✅ login & dashboard : aucune violation** — bon signal (Radix/shadcn + bonnes pratiques).
- **🔴→✅ Membres — `button-name` × 26 (critique)** : le **menu d'actions** de chaque ligne membre
  (`DropdownMenuTrigger` → bouton icône `MoreHorizontal` **sans texte**) n'avait pas de nom accessible.
  → **Corrigé** : `aria-label={"Actions pour {nom}"}` ajouté (un lecteur d'écran annonce désormais l'action).
- **🟡 `color-contrast` × 2 (serious)** : 2 éléments sous le ratio minimal (4.5:1). À localiser + ajuster
  (probable texte secondaire `text-muted-foreground` sur fond clair). Non critique.

## 3. Acquis « accessible par construction »

- **Radix UI** (dialogs, dropdowns, selects, tooltips) : focus-trap, `Esc`, rôles ARIA, `aria-*` gérés nativement.
- **Focus visible** conservé (pas de `outline:none` global), **navigation clavier** des dialogs/menus.
- **Formulaires** : `<label htmlFor>` associés (login/register), messages d'erreur liés.
- **Images** : logos avec `alt` ; icônes décoratives non lues.

## 4. Remédiation

**✅ Fait (05/07)** — sweep des menus d'action (bouton `⋯` sans nom) sur les pages V1 :
Membres (×26), Issues, Cycles, Membres projet + **X de fermeture** de l'issue-sheet → `aria-label` ajouté.

**Reste :**
1. **Contraste** : localiser les 2 éléments (via `axe` node targets) + remonter à ≥ 4.5:1.
2. **Sweep résiduel** : `settings` (2), `pages/[pageId]`, `roadmap-gantt` (4), `calendar` (shadcn) —
   mêmes `aria-label`. `messages`/`discussions` = **coming-soon** (différés).
3. **Revue manuelle** : parcours complet au clavier + lecteur d'écran (NVDA/VoiceOver) sur 1 parcours clé.
4. **Écoconception** (C16) : à traiter avec la perf/SEO (landing, C20).

## 5. Titres, focus et listes de la fenêtre (#594, 23/12/2026)

- **Titres** : la fenêtre a un seul `h1`, le titre de la conversation ; le volet titre en `h2` ; une page dans le
  volet (tableau de bord, note, membre, cycle) titre en `h3`, avec l'interlettrage serré des titres. Ses sections
  suivent le plan : une section sœur du titre de la page, sous le `h2` du volet, est un `h3` (« Analytics », à côté
  du héros du tableau de bord) ; une section sous le titre de la page est un `h4` (« Recent issues », « Skills » et
  « Availability » sous le nom d'un membre, « Cycle issues » sous celui d'un cycle). Les deux cartes, partagées avec
  les réglages, prennent leur niveau en prop (`headingLevel`), `h2` par défaut : dans les réglages, elles restent
  au niveau du titre de leur section.
- **Focus** : les réglages, que le store ouvre, rendent le focus à ce qui les a ouverts, ou au bouton du menu dont
  venait l'élément choisi. Si cela a quitté la page en les ouvrant (la palette de recherche, le menu de l'anneau
  d'utilisation, l'action d'un toast), ou si rien n'avait le focus, il va au compositeur.
- **Dialogues sans déclencheur** : Radix rend le focus au déclencheur du dialogue ; sans lui, le focus tombait sur la
  page. La palette (Ctrl+K), la création d'un projet, la légende du workflow (« ? ») et le tiroir de la zone de droite
  (sous `lg`) passent à leur contenu le `onCloseAutoFocus` de `useFocusReturn(open)`. Le hook note ce qui avait le
  focus quand `open` passe à vrai, avant que le contenu n'entre dans la page (un champ `autoFocus` le prend avant
  `onOpenAutoFocus`), le lui rend à la fermeture, ou au compositeur si cela a quitté la page, et laisse le focus
  qu'une action a déjà mis ailleurs. Les dialogues qu'un état local ouvre sans déclencheur ont le même défaut :
  repris au §6.
- **Texte bleu** : les liens d'un texte rendu (`Markdown`), les titres des notes qu'il cite et ses étiquettes prennent
  l'encre bleue (`text-ink-blue`), pas le bleu des boutons (`primary`, de 2,98:1 à 4,61:1 sur les fonds de la page) :
  au moins 4,94:1 sur le fond, les cartes, `muted` et les popovers, dans les deux thèmes, au repos et sous le
  pointeur. Un lien ne pâlit plus au survol (`hover:opacity-80` descendait à 4,23:1 en clair sur `muted`) : son
  soulignement s'épaissit. La variante `link` de `Button` et « Add » des cartes vides des compétences et des disponibilités
  (3,89:1 en sombre) sont passés à l'encre bleue au §6.
- **Liste du compositeur** : le champ garde le focus et nomme l'option active (`aria-activedescendant`) ; la liste
  défile jusqu'à elle, et elle seule : `scrollIntoView` ferait aussi défiler les conteneurs de l'app qui masquent
  leur débordement. Une option que la souris rend active ne la fait pas bouger. Revenue à la première option d'un
  groupe, par les flèches ou en bouclant, la liste montre aussi le titre du groupe. Quand la liste déborde, axe relève
  `scrollable-region-focusable` : la règle n'exempte que les listes d'un champ `combobox`, rôle qu'une zone de
  texte ne peut pas prendre. Le clavier atteint chaque option ; pas de `tabindex` sur la liste, qui ferait un arrêt
  de tabulation inutile avant le champ.

## 6. La suite de #594 : ce que ses deux relectures ont laissé (#599, 23/12/2026)

Une PR de suite, un commit et un essai par point, chaque essai tombant sans son correctif. Les contrastes sont mesurés
par les essais eux-mêmes, sur les jetons de `globals.css` (`lib/__tests__/contrast.ts`), dans les deux thèmes.

- **Indicateurs de focus, 3:1 au moins** (WCAG 1.4.11) :
  - le bouton partagé (`components/ui/button.tsx`) avait l'anneau à demi opaque, 2,03:1 en clair et 2,19:1 en
    sombre. Il est plein, 2 px, détaché du bouton par 2 px du fond de la page (`ring-offset-background`), pour se
    voir aussi autour d'un bouton de sa couleur : 4,61:1 en clair, 5,34:1 et 4,98:1 en sombre (page, carte). Les
    variantes destructives ont leur anneau rouge plein : 5,98:1, puis 7,51:1 et 7,00:1. Le bord d'un bouton `outline`
    garde sa couleur au focus : passé au bleu de l'anneau, il faisait un second cadre en dedans. L'essai lit, pour chaque
    variante, la couleur de l'anneau et du décalage, leur largeur (2 px chacun) et l'absence de bord au focus ;
  - le compositeur, où le focus revient le plus souvent : 1 px à 55 % (environ 2,2:1) devient 2 px de `--ring`
    plein (`.cortex-composer:focus-within`), 4,61:1 en clair, 4,98:1 et 5,34:1 en sombre ;
  - l'option active de la liste du compositeur n'avait qu'un fond `muted` (1,11:1 sur la liste en clair, 1,05:1 en
    sombre) : un filet de 3 px à l'encre bleue à gauche, sur un fond `tint-blue`, 6,36:1 et 7,07:1 en clair,
    8,47:1 et 9,18:1 en sombre.
- **Dialogues qu'un état local ouvre** : onze dialogues (Edit operation depuis le menu d'un projet, Add a card,
  l'objectif d'un projet, les confirmations de déconnexion, de webhook, de règle, de dépôt et de suppression, celles
  d'une mission, annuler ses changements et l'arrêter, et le menu des étapes de l'accueil sur un écran étroit) prennent `useFocusReturn` : fermés, ils rendent le focus au bouton
  du menu, ou au compositeur. Une confirmation de suppression qui a son déclencheur le laisse à Radix.
- **Noms** : le « … » de chaque ligne de la liste des projets se nomme « More actions on » et le nom du projet ; les
  barres de progression (un cycle, la liste des cycles, la liste des projets, My work) se nomment « Progress of » et
  ce qu'elles mesurent (`aria-progressbar-name`), et `Progress` passe sa valeur à Radix, qui pose `aria-valuenow`.
- **Réglages, Profile** : le bouton de la photo a un nom et se montre au focus clavier ; les champs sont nommés par
  leur libellé (`<label htmlFor>` dans `FormField`) ; « Add some » et « Add one » des cartes vides à l'encre bleue ;
  Skills et Availability en `h3` sous Profile (`headingLevel`).
- **La variante `link` de `Button`** est à l'encre bleue : le bleu `primary` faisait 4,17:1 sur la page sombre
  et 3,89:1 sur une carte.
- **L'écran d'échec de la coque** (`desktop/static/splash.html`, « could not start », « could not sign out ») :
  l'action principale, qui prend le focus, est décrite par l'étape et la ligne sous elle (`aria-describedby`) ;
  Chromium lit « Try again », puis « TaskForce could not sign out » et ce qu'il faut faire.
- **Accepté** : `scrollable-region-focusable` sur la liste du compositeur (§5). Hors de cette PR : le mot
  « operation » pour un projet dans son menu.
- **Plus tard**, ce que ses relectures ont laissé, dans l'ordre de la
  [feuille de route](../13-roadmap/Roadmap_Backlog.md) : d'abord l'ancien anneau pâle des champs, des listes, des
  interrupteurs et des onglets (3 px à 50 %, 2,03:1 en clair, 2,19:1 en sombre, 1,31:1 pour les champs de
  Settings), à passer à l'anneau plein ; puis l'anneau coupé au bord d'une zone qui défile, l'écran sans action de la
  coque qui ne s'annonce pas, les boutons de ligne trop serrés pour l'anneau, les deux anneaux du compositeur, le focus
  et les libellés d'Edit operation, la liste vide du compositeur, le contour des liens coupé par les cartes, et le
  focus quand l'action d'un dialogue change de page.
