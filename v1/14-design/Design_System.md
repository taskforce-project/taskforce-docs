---
id: design-system
title: Design system et charte graphique de TaskForce
doc_type: design
statut: valide
version: 2.1
date: "30/12/2026"
auteur: Pierre MICHEL
tags: [design, ui, ux, tokens, couleurs, typographie, shadcn, radix, tailwind]
related:
  - "./Direction_Artistique_2026.md"
  - "./Accessibilite.md"
---

# Design system et charte graphique de TaskForce

> Documentation du système de design de l'application : jetons CSS, palette, typographie, formes, composants.
>
> **Source de vérité** : `frontend/app/globals.css` (jetons et correspondance Tailwind), `frontend/components/ui/`
> (composants shadcn sur Radix), `frontend/lib/palette.ts` (couleurs d'accent partagées).
>
> **Historique** : la version 1 (Inter, gris froids, primaire noir, rayon 6 px) a été remplacée le 18/10/2026 par la
> [[Direction_Artistique_2026]], celle du portfolio du CEO. En décembre 2026, un nouveau visage la remplace
> ([[Direction_Artistique_2026]] §8) : **le site au §10, l'application au §11**. Les §1 à §9 décrivent l'application
> d'avant ce changement.

---

## 1. Identité visuelle

Un outil pro, sobre : Geist, gris chauds, un seul bleu d'action (`#2f6bf6`), angles droits, ombres douces et chaudes.
Le thème sombre est bleu nuit, avec les mêmes rôles de couleur.

**Logo** : le monogramme « F » monochrome (`frontend/public/assets/logo/logo_taskforce_tp.png`), noir sur fond clair,
inversé (`dark:invert`) en thème sombre. Pas de logo multicolore (raison : [[Direction_Artistique_2026]] §5).

---

## 2. Couleurs

Les couleurs sont des **variables CSS** dans `globals.css` (`:root` pour le clair, `.dark` pour le sombre), exposées à
Tailwind par `@theme inline` (`bg-background`, `text-ink-green`, `bg-shape-blue`…).

### 2.1 Jetons de base

| Jeton | Clair | Sombre | Rôle |
| ----- | ----- | ------ | ---- |
| `--background` | `#ffffff` | `#0b0e19` | fond de page |
| `--card`, `--popover` | `#ffffff` | `#121627` | surfaces |
| `--sidebar`, `--paper-soft` | `#fbfaf9` | `#0e1221` | barre latérale, papier doux |
| `--foreground` | `#191715` | `#f3f2f0` | texte principal (noir chaud) |
| `--muted-foreground` | `#57534d` | `#a3a8b8` | texte secondaire |
| `--subtle` | `#736e67` | `#8a8fa0` | texte tertiaire |
| `--primary` | `#2f6bf6` | `#2f6bf6` | action principale, focus, case cochée |
| `--primary-hover` | `#1f57e0` | `#1f57e0` | survol du bouton principal : il fonce, dans les deux thèmes |
| `--muted`, `--secondary` | `#f4f3f1` | `#171b2d`, `#1a1f33` | fonds discrets |
| `--accent` / `--accent-foreground` | `#eef3ff` / `#1e4fc4` | `#121d3d` / `#a9c1ff` | survol, sélection |
| `--destructive` / `--destructive-foreground` | `#b8321a` / `#ffffff` | `#ff7a5c` / `#0b0e19` | danger |
| `--border` / `--input` / `--rule` | `#e6e4e0` / `#dcdad5` / `#d9d6d0` | `#242a40` / `#2c3350` / `#2a3149` | traits |
| `--ring` | `#2f6bf6` | `#4a80ff` | anneau de focus |
| `--night` | `#070a16` | `#04060e` | bandeaux et voiles sombres |

### 2.2 Palette d'accent

- **Formes pleines** `--shape-*`, identiques dans les deux thèmes : bleu `#2f6bf6`, rouge `#e14322`, vert `#418b5c`,
  citron `#e2f78c`, jaune `#ffaa0d`, rose `#f99bc3`, ciel `#a9c6ff`.
- **Paires fond teinté et encre lisible** `--tint-*` / `--ink-*`, redéfinies en sombre :

| Famille | Teinte (clair) | Encre (clair) | Teinte (sombre) | Encre (sombre) |
| ------- | -------------- | ------------- | --------------- | -------------- |
| bleu | `#eef3ff` | `#1e4fc4` | `#111d3d` | `#9db8ff` |
| rouge | `#fff0ec` | `#b8321a` | `#33170f` | `#ff9479` |
| vert | `#eef7f1` | `#2d6b45` | `#0f2a1c` | `#7fd39e` |
| citron | `#f7fce3` | `#4b6412` | `#1d2610` | `#cfe985` |
| jaune | `#fff6de` | `#8a5300` | `#2e220a` | `#ffc25a` |
| rose | `#fff1f6` | `#a3336c` | `#321527` | `#ff9ccb` |
| ciel | `#f0f5ff` | `#2a55b0` | `#0d2536` | `#b3c9ff` |

- **Graphiques** `--chart-1` à `--chart-5` : bleu, rouge, vert, jaune, rose (plus clairs en sombre).

### 2.3 Règles d'usage

| Besoin | Règle |
| ------ | ----- |
| Texte ou icône d'état | encre de la famille (`text-ink-green`, `text-ink-yellow`…) ; rouge = `text-destructive` |
| Lien, titre cité, étiquette dans un texte | encre bleue `text-ink-blue`, pas `text-primary` (le bleu des boutons, de 3,7 à 4,2:1 en sombre) ; le survol ne fait pas pâlir le texte. Encore en `text-primary` : la variante `link` de `Button` et quelques liens écrits à la main (à reprendre) |
| Fond teinté, bordure d'état | `bg-tint-*`, ou la forme avec opacité (`bg-shape-green/10`, `border-shape-yellow/30`) ; bleu = `primary`, rouge = `destructive` |
| Pastille, barre, point | forme pleine (`bg-shape-*`) ; jauge = aplat `bg-primary`, sans dégradé |
| Priorité d'une issue | `PRIORITY_DOT` (`lib/palette.ts`) : urgente rouge, haute jaune, moyenne bleu, basse gris |
| Série (projet sur la feuille de route, membre) | `seriesColor(id)` : `bg-chart-1` à `bg-chart-5` |
| Encre posée sur une forme pleine | `inkOnShape` / `shapeFill` : blanc sur le bleu, bleu nuit sur les autres formes (contraste AA) |
| Couleur d'accent d'un projet ou d'une équipe (stockée) | une classe : `bg-primary` (sans teinte) ou `bg-shape-*` ; l'ancienne palette a été convertie par V93 |
| Couleur d'un statut, type ou libellé (stockée) | un hex libre ; préréglages de la palette (`COLOR_PRESETS`, `components/ui/color-picker.tsx`) |

Aucune classe de la palette Tailwind par défaut (`bg-blue-500`…) ni couleur hexadécimale dans `app/` et
`components/`. Exceptions : logos de marque tiers (connexion Google et GitHub), couleurs stockées en hex et leurs
préréglages, écran d'erreur global (rendu sans la feuille de style de l'app).

---

## 3. Typographie

**Geist** (texte et titres) et **Geist Mono** (code), chargées par `next/font/google` dans `app/layout.tsx`. Leurs
variables (`--font-geist`, `--font-geist-mono`) sont posées sur `<html>` : posées sur `<body>`, `--font-sans` (défini
sur `:root`) ne les voyait pas et retombait sur la police de repli.

| Réglage | Valeur |
| ------- | ------ |
| `font-medium` | 450 (boutons, libellés) |
| `font-semibold` | 550 (titres) |
| `h1`, `h2`, titres des pages du volet et de leurs sections (`h3`, `h4`, `tracking-tight`) | interlettrage -0,025 em |

Échelle Tailwind :

| Classe | Taille | Usage |
| ------ | ------ | ----- |
| `text-xs` | 12 px | libellés, badges, métadonnées |
| `text-sm` | 14 px | corps de texte, barre latérale |
| `text-base` | 16 px | paragraphes, descriptions |
| `text-lg` | 18 px | titres de section |
| `text-xl` | 20 px | titres de page |
| `text-2xl` | 24 px | titres principaux |

---

## 4. Formes, ombres, densité

- **Angles droits** : `--radius: 0` ; toute l'échelle `rounded-xs` à `rounded-4xl` vaut 0. `rounded-full` reste rond
  (avatars, pastilles, interrupteurs, barres de progression).
- **Ombres chaudes** (teinte `#191715`) de `shadow-2xs` à `shadow-2xl`, plus `shadow-window` (panneaux flottants,
  capture du panneau de connexion) et `shadow-key` (liseré bas du bouton principal, effet de touche).
- **Voiles des modales** : `bg-night/50` (`bg-night/60` pour `Dialog`), sans flou.
- **Densité** (passe du 20/09/2026) : hauteurs de contrôle 28 / 32 / 36 px (`--control-height-sm`, `--control-height`,
  `--control-height-lg`), consommées par `h-control`, `size-control` et `h-row`.

---

## 5. Composants (shadcn sur Radix)

Tous dans `frontend/components/ui/`, générés par shadcn/ui et réglés sur les jetons.

| Composant | Réglage de la direction artistique |
| --------- | ---------------------------------- |
| `Button` | `default` : bleu plein, `shadow-key`, survol `primary-hover` ; `outline` : papier doux et bordure ; `destructive` : encre `destructive-foreground` ; `dangerGhost` : texte rouge |
| `Badge` | angles droits, paire teinte et encre (`default` bleu, `destructive` rouge) |
| `Progress` | aplat bleu |
| `WorkspaceAvatar` | tuile pleine de la palette (graine stable), initiales à l'encre lisible, ou logo |
| `ProjectIcon` | tuile teintée par la couleur du projet, glyphe à l'encre lisible ; neutre si `bg-primary` |
| `ColorPalettePicker` | les 8 couleurs d'accent de projet ; la pastille « sans teinte » s'affiche en gris |

Primitives de base : `Button`, `Input`, `Label`, `Badge`, `Avatar`, `Separator`, `Skeleton`. Navigation et mise en
page : `Sidebar`, `Breadcrumb`, `Tabs`, `Sheet`, `Dialog`, `DropdownMenu`, `Tooltip`. Saisie : `Select`, `Textarea`,
`Checkbox`, `Switch`, `Calendar`, `Command` (Ctrl+K), `Popover`. Données : `Table`, `Card`, `Progress`, graphiques
recharts. Retour : `Toast` (Sonner), `Alert`, `AlertDialog`.

---

## 6. Icônes

`lucide-react` : icônes SVG monochromes, trait fin, cohérentes avec Radix.

---

## 7. Grille et espacement

Tailwind CSS 4, espacement par multiples de 4 px (`gap-1` 4 px, `gap-2` 8 px, `gap-4` 16 px, `gap-6` 24 px ; `p-4`
pour les cartes, `p-6` pour les pages). Barre latérale fixe à gauche, contenu sur le reste.

---

## 8. Thème sombre et préférences d'affichage

- **Thème sombre** : classe `.dark` sur `<html>` (next-themes). Chaque jeton a sa valeur sombre.
- **Contraste élevé** (`html.high-contrast`) : surcharge les jetons pour un contraste maximal et force les valeurs
  claires, y compris en thème sombre (libellés, remplissages et paires teinte / encre compris, encres assombries).
- **Mode daltonien** : filtre SVG de correction posé sur `#app-root` (les portails Radix restent hors filtre).

---

## 9. Accessibilité

Contrastes calculés le 18/10/2026 (WCAG 2.1, seuil AA : 4,5:1 pour le texte, 3:1 pour les icônes et le grand texte).

| Paire | Clair | Sombre |
| ----- | ----- | ------ |
| texte principal sur fond | 17,9 | 17,2 |
| texte secondaire (`muted-foreground`) sur fond | 7,6 | 8,1 |
| texte tertiaire (`subtle`) sur fond | 5,1 | 6,0 |
| blanc sur `primary` | 4,6 | 4,6 |
| blanc sur `primary-hover` (bouton principal survolé) | 6,0 | 6,0 |
| `destructive` sur fond | 6,0 | 7,5 |
| `ink-blue` (liens d'un texte) sur fond, carte, `muted` et popover | 6,4 à 7,1 | 8,7 à 9,8 |
| encres sur leurs teintes | 5,4 à 6,4 | 7,7 à 9,7 |
| bleu nuit sur formes jaune et rose | 10,4 et 9,9 | idem |
| blanc sur formes verte et rouge | 4,1 et 4,2 | idem |

Le blanc sur les formes verte et rouge ne passe que pour les icônes : les initiales des avatars de workspace y sont
donc écrites en bleu nuit. Le survol du bouton principal fonce aussi en sombre (23/12/2026, #594) : plus clair
(`#4a80ff`), il laissait au texte blanc 3,6:1 ; un essai (`components/ui/button.test.tsx`) mesure les deux états dans
les deux thèmes. Radix fournit les rôles ARIA, la navigation clavier et la gestion du focus ; l'audit axe-core
tourne dans les tests Playwright (`a11y.spec.ts`).

---

## 10. Le site : nouveau visage (30/12/2026)

> **Source de vérité** : `landing-page/src/styles/global.css` (jetons et classes communes), `landing-page/src/components/`.
> Branche `feat/site-soft-look`, pas encore en ligne. Le site n'a qu'un thème, le clair.

### 10.1 Couleurs

| Jeton | Valeur | Rôle |
| ----- | ------ | ---- |
| `--canvas` | `#f7f8fc` | la page |
| `--background` | `#ffffff` | panneaux, cartes, boutons posés sur une peinture |
| `--card` | `#eceef4` | panneau d'illustration, pied de page |
| `--block` / `--block-hover` | `#e9ebf3` / `#dde0eb` | bouton secondaire, touche, étiquette neutre |
| `--muted`, `--paper` | `#f4f5f9` | bloc discret |
| `--app` | `#f1f3f8` | cadre de l'app dessinée |
| `--foreground` | `#14161c` | texte principal |
| `--muted-foreground` | `#4b5060` | texte secondaire |
| `--subtle` | `#646a7a` | texte tertiaire, seconde moitié d'un titre |
| `--solid` / `--solid-foreground` | `#14161c` / `#ffffff` | **l'action principale, l'endroit où l'on est** |
| `--primary` | `#2f6bf6` | la marque : repère du clavier, sélection, trait d'un lien survolé |
| `--accent` / `--accent-foreground` | `#e9f0ff` / `#1e4fc4` | fond teinté bleu, encre d'un lien survolé |
| `--on-paint` / `--on-paint-soft` | `#1e2028` / `#3a3e4b` | texte sur une peinture, seconde moitié d'un grand titre |
| `--border` / `--rule` / `--input` | `#e2e4ed` / `#dfe2ec` / `#cfd3e0` | les rares traits |

États, par paires fond teinté et encre : bleu `#e9f0ff` / `#1e4fc4`, rouge `#ffece6` / `#a52d17`, vert `#e8f5ee` /
`#23623d`, citron `#f1f7d9` / `#4b6412`, jaune `#fff4dc` / `#7d4b00`, rose `#fdeef5` / `#96305f`, ciel `#e9f0ff` /
`#2450ae`. Les formes pleines `--shape-*` du §2.2 ne changent pas.

Le bleu `#2f6bf6` ne porte pas de petit texte : 4,3:1 sur la page. Un lien survolé prend l'encre bleue `#1e4fc4`.

### 10.2 Rayons et ombres

| Rayon | Valeur | Pour |
| ----- | ------ | ---- |
| `--radius-md` | 6 px | petites pièces (touche, case) |
| `--radius-lg` | 10 px | contrôles |
| `--radius-xl` | 14 px | cartes et panneaux |
| `--radius-2xl` | 20 px | fenêtres et très grands panneaux |
| pilule | 999 px | boutons et étiquettes |

Un coin intérieur est plus petit que celui qui l'entoure. Un logo de marque n'a ni pastille ni coin arrondi.

Les ombres sont larges et pâles, teintées `#1a1f33`, et portent leur propre filet presque invisible : une carte blanche
n'a pas de bordure. `--shadow-window` est pour la fenêtre de l'app, `--shadow-float` pour une petite carte posée sur un
panneau.

### 10.3 Boutons et halo

| Classe | Ce qu'on voit | Quand |
| ------ | ------------- | ----- |
| `.btn-primary` | pilule noire ; halo sous le pointeur ou au clavier | l'action de la zone, une seule |
| `.btn-secondary` | pilule gris lavande | l'autre choix |
| `.btn-outline` | pilule blanche, ombre légère | sur une peinture ou un panneau gris |
| `.btn-ghost`, `.link-arrow` | texte seul, flèche qui avance | aller lire la suite |

Hauteurs : 36, 42 et 50 px.

**Le halo** (`--halo`) est un dégradé conique orange `#ff9a3d`, jaune `#ffc65a`, ciel `#4cc3ff` et bleu `#2f6bf6`, flouté
de 7 px, qui dépasse du bouton de 3 px et s'allume en 220 ms. Il a deux usages : le bouton principal qu'on touche, et
l'étape en cours de la roue. Dans l'app animée de l'accueil, la roue éteint le sien pendant que le curseur va vers un
bouton : il n'y en a jamais deux allumés dans un même dessin.

### 10.4 La roue des cinq étapes

`components/visuals/Dial.tsx` : cinq secteurs arrondis (Understand, Plan, Do, Check, Hand over) dans un cercle de
graduations, un moyeu blanc avec un nombre et deux mots. L'étape en cours est plus large, noire, et porte le halo ; les
autres restent gris lavande, avec leur icône. Le serveur dessine la roue finie et le navigateur n'anime que la largeur
des secteurs : sans script, elle est juste. Animations réduites : elle passe d'une étape à l'autre sans glisser.

### 10.5 Les peintures

Huit peintures de musées du domaine public (`src/lib/backgrounds.ts`), choisies pour leur grand ciel calme, servies par
le site en WebP de 1280, 1920 et 2880 px ; les crédits sont dans les mentions légales. Une peinture ouvre chaque page de
présentation, et une autre en ferme la plupart ; les pages légales n'en ont pas.

- **Le bas de l'image se fond dans la page** (`.backdrop-fade`).
- **Un voile blanc très doux** passe derrière le texte (`.backdrop-veil-top`, `.backdrop-veil-center`), plus large quand
  le texte prend presque toute la largeur : sur téléphone, et jusqu'à 1023 px au milieu d'une bande.
- **Le texte y prend sa propre encre** (`--on-paint`), y compris l'intitulé, l'accroche et le premier titre placé sous
  une peinture.
- **Le nom peint du pied de page** charge des bandes à sa taille (640, 1280 et 1920 px, de 16 à 91 Ko), pas la peinture
  entière.

### 10.6 Mouvement

De 160 à 220 ms pour ce qui répond à un geste. Les apparitions au défilement sont plus lentes (650 à 900 ms) et ne
servent qu'une fois. Avec `prefers-reduced-motion`, tout est posé et rien ne bouge. Un dessin React lit ce réglage par
`src/lib/use-reduced.ts`, jamais par `useReducedMotion` seul : il répond avant la fin du premier rendu, et React trouve
alors une autre page que celle qui a été servie.

### 10.7 Contrastes

Seuils : 4,5:1 pour le texte, 3:1 pour le grand texte et les icônes. Calculés le 30/12/2026 sur les jetons :

| Encre | Page | Blanc | `--card` | `--block` |
| ----- | ---- | ----- | -------- | --------- |
| `--foreground` | 17,0 | 18,1 | 15,6 | 15,2 |
| `--muted-foreground` | 7,6 | 8,0 | 6,9 | 6,8 |
| `--subtle` | 5,1 | 5,4 | 4,7 | 4,5 |
| `--accent-foreground` | 6,7 | 7,1 | 6,1 | 5,9 |

Blanc sur `--solid` : 18,1. Encres d'état sur leur teinte : de 6,1 à 6,7. `--subtle` ne va pas sur `--block-hover`
(4,1).

**Sur une peinture, calculer sur les jetons ne suffit pas, et axe ne voit pas les pixels d'une image.** Le contraste se
mesure sur la page rendue, à l'endroit exact de chaque texte, à 390, 768, 960 et 1440 px. Avant cette mesure, des textes
tombaient à 1,9:1 sur les traits sombres d'un paysage.

---

## 11. L'application : nouveau visage

> **À compléter** avec la branche qui refait l'application : jetons clairs et sombres, rayons, boutons, halo, roue,
> contrastes des deux thèmes. Cette section remplacera alors les §1 à §9.

---

> Voir aussi : [[Accessibilite]], [[Direction_Artistique_2026]], `frontend/app/globals.css`, `frontend/lib/palette.ts`,
> `landing-page/src/styles/global.css`.
