---
id: roadmap-backlog
title: Backlog & Roadmap Technique (exhaustif)
doc_type: register
statut: active
version: 1.0
date: "08/06/2026"
auteur: Pierre MICHEL
review_cycle: monthly
tags: [technique, backlog, roadmap, todo, rncp, securite, tests]
related:
  - "../../Brain_OS.md"
  - "../09-audits/Problemes_Connus.md"
  - "../16-memoire-rncp/README.md"
---
<!--
Logo établissement : assets/images/logo_metz_numeric_school.svg
Logo projet        : assets/images/logo_taskforce.png
-->

# Backlog & Roadmap Technique

**Version :** 1.0  
**Date :** 08/06/2026  
**Auteur(s) :** Pierre MICHEL

> **▶ 01/12/2026 :** la direction, tranchée par la Présidence en tête-à-tête (voir le [Journal](../../recherche/Journal.md)).
> Sur les points suivants, elle remplace le bloc du 22/11/2026 :
> - **La place** : les règles et la preuve vérifiable du travail de n'importe quel agent IA. Au départ, les règles et les
>   sources ; à l'arrivée, le dossier signé et sa page de vérification. TaskForce ne fait pas l'agent.
> - **Le web** : permis par défaut et gardé au dossier, sous deux protections du socle :
>   - aucun secret ne sort ;
>   - quand l'agent a lu un contenu extérieur et a des données de l'entreprise en main, une sortie attend une personne.
>
>   C'est une exception à R1, limitée à la lecture du web, confirmée par la Présidence le 01/12/2026 : les écritures,
>   les push et les fusions gardent R1 entier.
> - **Ce qui sort** :
>   - la gestion de projet et ce qui s'y rattache : tickets, cycles, backlog, roadmap, tableaux, notes, la vue Workflow, Cortex ;
>   - W3 à W5, c'est-à-dire le moteur de processus, son édition et sa vue (confirmé le 01/12/2026) ;
>   - tout ce qui gelait ou se masquait.
>
>   Les connecteurs restent et s'ouvrent à tous les agents.
> - **Ce qui reste** :
>   - l'espace, les membres et les rôles ;
>   - les projets, réduits à un dépôt et ses règles ;
>   - trois écrans : la page de vérification, les règles et les sources, le registre des missions ;
>   - l'app de bureau et un serveur d'équipe.
> - **Les étapes**, en travail des agents, relectures comprises :
>   0. Finir TF-J2-7 (1 à 2 semaines) : [#552](https://github.com/taskforce-project/taskforce-fullstack/pull/552) et
>      [#555](https://github.com/taskforce-project/taskforce-fullstack/pull/555) relues et fusionnées, puis la
>      production sur un mot de la Présidence.
>   1. Le web et les sources (2 à 3 semaines) : le web permis sous les deux protections, l'empreinte de ce que l'agent a
>      lu, les sources fournies et les sources trouvées. Le pilote du client test peut commencer ensuite.
>   2. Partir des outils (3 à 4 semaines) : une mission lancée d'un ticket GitHub puis Linear, le lien du dossier renvoyé
>      sur le ticket, les accords dans Slack, le registre des missions.
>   3. Retirer la gestion de projet (2 semaines) : les pages, les notes et Cortex ; les projets réduits aux dépôts ; le
>      site, la documentation et la fiche du Store.
>   4. Se brancher partout (4 à 6 semaines) : le mode observé dans Claude Code puis Cursor ; la porte MCP ; Codex, selon
>      ce qu'il permet de brancher ; GitLab, Jira, Teams.
>
>   Soit 12 à 17 semaines de travail, et deux à trois mois avec deux lots en parallèle.
> - **Les critères de la v1**, réécrits le 01/12/2026 :
>   - le 5 : une mission du client test passe de bout en bout sous ses règles. Il faut une règle de chaque famille (une
>     réglementation, une convention d'ingénierie, une norme interne), écrite en mots par une personne nommée, et un
>     point de pause tenu. L'essai : E20 joué ;
>   - le d du point de décision : « a-t-il écrit ou changé lui-même une règle ? » ;
>   - le 10 : les surfaces sorties sont retirées.

> **▶ 22/11/2026 :** la v1, tranchée par délégation. Ce qui suit est retenu par délégation de la Présidence au Conseil,
> selon l'avis de sa majorité (« Alright ecoute prends les meilleurs decision avec le conseille pour cette v1 et c'est
> partie », le 22/11/2026), sur les séances [n°28](../../recherche/conseil/seances/2026-11-17-le-recentrage.md),
> [n°29](../../recherche/conseil/seances/2026-11-17-preciser-avant-de-trancher.md) et
> [n°30](../../recherche/conseil/seances/2026-11-17-finir-la-v1.md) (R197 à R218, R196 remplacée par R205, et les dix-huit
> points de la n°30). Dans l'ordre :
> - **Fait** : R204, les six correctifs de la recette (retenue par la Présidence le 17/11/2026 : « R204: Ok »), PR
>   [#548](https://github.com/taskforce-project/taskforce-fullstack/pull/548), fusionnée dans `dev` le 19/11/2026 (commit
>   `9d95f88d`), pas encore en production.
> - **Les lots qui suivent** : TF-J2-7, le dossier complet et signé, avec la page de vérification (écrite d'abord, aucun
>   format propre, rien au commit) et le témoin dans la pull request (l'empreinte de tête, écrite dans la pull request quand
>   il y en a une) ; puis W3 à W5, pour le seul processus d'E20, qui porte une étape de chaque famille (une réglementation,
>   une convention d'ingénierie, une norme interne). La liste dure complète vient avec W3 à W5 ; d'ici là, la page du
>   dossier distingue « vérifié par » et « déclaré par l'agent ».
> - **Ce qui se masque dans la v1** : Smart Assign ; l'agent Copilot, tant qu'il n'ouvre pas de dossier ; le calque
>   « Show all links ». Et la mention « pas encore essayé » se pose sur les 97 préréglages jamais connectés, qui restent
>   listés.
> - **Ce qui gèle** : le Board et sa famille, la vue Workflow en cartes. Ils restent visibles et ne reçoivent plus de
>   travail ; l'issue reste l'ancre ; le sort du Board se décide au point de décision, sur l'usage observé. L'inventaire
>   complet des surfaces est dans R202 (n°28, précisée par la n°29).
> - **L'installation** : l'app de bureau et un serveur d'équipe, une configuration supportée chacune.
> - **L'app web hébergée** : une démonstration en données d'exemple et l'espace de la Présidence ; plus aucun client
>   hébergé. Précision du secrétariat : le seuil qui rouvrirait un hébergement pour des clients revient à la Présidence et
>   reste ouvert ([Q37](../../recherche/Questions-ouvertes.md)).
> - **La licence et le prix** : la licence commerciale et le prix sont écrits avant toute annonce large ; tous les droits du
>   code chez un seul titulaire ; le juriste avant l'édition payante.
> - **Le premier client test** : partenaire de conception, avec un accord écrit qui dit ce que chacun donne et reçoit.
> - **« La v1 est finie »** veut dire dix critères, chacun avec l'essai qui le prouve (R218, recopiés du PV n°30) :
>   1. Les six correctifs de R204 sont livrés. L'essai : chacun avec son cas, rejoué sur l'app de bureau.
>   2. Le dossier d'une mission porte la demande, la règle et sa version, chaque accord, les actions, le résultat, les
>      vérifications et le modèle ; il survit à la suppression de l'issue. L'essai : une mission réelle, son dossier
>      exporté, l'issue supprimée.
>   3. Il est signé par une clé hors de portée de l'agent, et vérifié hors ligne par un outil qui n'est pas TaskForce.
>      L'essai : E34.
>   4. Sa page se lit sans aide. L'essai : une personne qui n'est pas ingénieure répond à six questions en cinq minutes.
>   5. Le processus d'E20 tourne de bout en bout, avec une étape de chaque famille et un point de pause tenu. L'essai : W3 à
>      W5 livrés ; E20 joué.
>   6. Les trois classes se voient : une écriture courante part seule et s'annule d'un geste ; une lourde attend la bonne
>      personne ; un refus est écrit. L'essai : E33.
>   7. Une mission demandée depuis Claude Code arrive avec son brief, accepté d'un geste, et son état se lit depuis là-bas.
>      L'essai : E35, rejouée.
>   8. L'app de bureau s'installe sur une machine vierge, hors réseau, avec un modèle local, sans aide ; le serveur d'équipe
>      par une procédure écrite ; une mise à jour sans perte. L'essai : E37, puis la même sur le serveur.
>   9. Le dossier fournisseur existe : la page de sécurité, la table de correspondance, la table « au lieu de », la licence
>      et le prix écrits. L'essai : les quatre pièces relues par la Présidence.
>   10. Les surfaces arrêtées sont masquées, et aucune surface gelée n'a reçu de travail depuis le 17/11/2026. L'essai :
>       l'inventaire de la n°28, relu.
> - **Le point de décision** se tient trente jours après la remise de la v1 au premier client test, et au plus tard le
>   31/03/2027 (R217, R218). Ses critères, en oui ou non, écrits avant la remise :
>   - a. le client test a-t-il mené au moins une mission réelle, de bout en bout ?
>   - b. a-t-il ouvert le dossier d'une mission sans qu'on le lui demande ?
>   - c. l'a-t-il montré à une personne qui audite ou qui répond de la qualité ?
>   - d. a-t-il écrit ou changé lui-même une règle ou une étape de processus ?
>   - e. un autre que lui a-t-il demandé, installé ou payé ?
>   - f. un des signaux A ou B de R207 s'est-il déclenché ?
>   - g. la v1 remplissait-elle les dix critères à la remise ?
>
>   Ses quatre issues, écrites d'avance, et leur règle de lecture (R218) :
>
>   - **tester le marché** : a, b et c oui (ou e oui), et f non. Le coup suivant : la licence et le prix affichés ; le
>     plugin publié ; la première source externe ; la question de fait posée à quelques personnes ;
>   - **ajuster** : a et d oui, b ou c non. La porte passe devant dans tout ce qu'on dit ; le dossier reste, en second ;
>     retour au Conseil sur ce que le client test a ouvert ;
>   - **replier** : f oui. Le repli écrit de R207 : la preuve du travail des agents de code dans le logiciel validé ;
>   - **pivoter** : a non, ou g non au butoir. Retour au Conseil, tout ouvert, le rêve compris.
>
>   Précision du secrétariat : le butoir du 31/03/2027 revient sur la décision de la Présidence sur la séance n°26 (aucune
>   date avant le client test). Il est retenu par la délégation du 22/11/2026, et la Présidence peut le retirer d'une ligne.
> - **La relecture mensuelle des signaux de R207**, à partir du 17/12/2026 : le secrétariat relit trois signaux une fois par
>   mois, à une session du labo, et écrit leur état au Journal. A, un équivalent arrive ; B, le dossier devient un doublon ;
>   C, le client test ne s'en sert pas.
>
> **▶ 23/12/2026, la suite d'accessibilité de #594 :** [#599](https://github.com/taskforce-project/taskforce-fullstack/pull/599)
> reprend ce que les relectures de #594 ont laissé, un commit et un essai par point : les indicateurs de focus à 3:1
> au moins (le bouton partagé, le compositeur, l'option active de sa liste), le focus rendu par onze dialogues qu'un
> état de la page ouvre, le nom du menu d'un projet et des barres de progression, les champs et les cartes de Profile,
> la variante `link` à l'encre bleue, et l'action de l'écran d'échec de la coque décrite par son étape. Le détail est
> dans [Accessibilite](../14-design/Accessibilite.md) (§6). R159 et R161 la disent fusionnable ; avant la fusion, le
> bord d'un bouton `outline` ne fait plus un second cadre au focus, et un essai tient chaque dialogue et chaque barre.
>
> **Accessibilité, plus tard** (des relectures de #599, dans cet ordre) :
> 1. L'ancien anneau pâle des champs, des listes, des interrupteurs et des onglets (3 px à 50 %, 2,03:1 en clair,
>    2,19:1 en sombre, 1,31:1 pour les champs de Settings) : à passer à l'anneau plein des boutons.
> 2. L'anneau coupé au bord d'une zone qui défile (« Add issues » d'un cycle, la dernière ligne visible de Projects).
> 3. L'écran sans action de la coque, après « Try again », qui ne s'annonce pas.
> 4. Pin, Archive et « … » de Projects, trop serrés : l'anneau touche le voisin.
> 5. Deux anneaux dans le compositeur au focus de « + » ou de l'envoi.
> 6. Edit operation : le premier focus et les libellés de ses champs.
> 7. La liste vide du compositeur, qui ne dit rien.
> 8. Le contour des liens coupé par les cartes (les lignes du tableau de bord, les onglets d'un projet).
> 9. Le focus quand l'action d'un dialogue change de page après un temps ; et, latent, un dialogue qui en ouvre un
>    autre.
>
> **▶ 27/12/2026, la PR 4 après le troisième tour, et avant les vrais paiements :**
> [#597](https://github.com/taskforce-project/taskforce-fullstack/pull/597) porte aussi le troisième tour, un commit et un
> essai par point : une seule chaîne de relectures, quel que soit le nombre de retours sur la fenêtre, et une relecture
> à la fois ; le paiement fait qui tarde au-delà du quart d'heure dit à qui écrire ; une page de paiement sert une heure,
> et l'app le dit ; la session finie en ligne relit le compte. **R1 est obligatoire**, en tête de la PR 5 (l'équipe). La
> purge d'un compte et l'abonnement qui crée une équipe à son arrivée prennent le verrou de la ligne du compte, dans le même ordre
> partout, et le journal écrit une erreur quand le client Stripe d'un compte effacé est gardé ; l'essai fait courir les
> deux transactions pour de vrai. Aucune clé Stripe de production avant. La phrase de la politique de confidentialité
> sur la dernière page de paiement (`0b027dcf2`, #597) redevient exacte avec R1 : rien à y changer d'ici là. Voir
> [[Systeme_Paiement_Stripe]] A.7.
>
> **▶ 23/12/2026, la PR 4 après le second tour :** [#597](https://github.com/taskforce-project/taskforce-fullstack/pull/597)
> porte aussi le second tour de R161 et de R159, un commit et un essai par constat. Une page de paiement se paie une
> heure, porte la personne qui paie, et l'abonnement ne va à l'équipe que si elle en est encore la propriétaire ; seule
> la propriétaire paie ; l'effacement d'un compte ferme sa dernière page chez Stripe, et efface le client qu'elle a payé ;
> les serveurs locaux de la coque refusent une demande illisible ; un lien de retour périmé dit quoi faire ; « Check for
> changes » dit quand la session du poste a pris fin ; les gardes du serveur que rien n'essayait (un abonnement en essai,
> les routes de la facturation en ligne, les deux signatures d'un secret qui change) ont chacune leur essai. Le guide dit les deux réglages à faire avant le mode réel (le
> rappel de fin d'essai, le libellé du relevé). V141 a encore changé : une base qui l'a prise est à recréer. Pour la
> PR 5 : rejoindre une équipe ferme la page de paiement ouverte.
>
> **▶ 23/12/2026, la PR 4 après ses deux relectures :** [#597](https://github.com/taskforce-project/taskforce-fullstack/pull/597)
> porte les constats de R159 (la logique) et de R161 (les écrans), un commit et un essai par constat, et les retours de
> l'essai du CEO en mode test (7 événements, tous à 200 ; l'offre mensuelle, puis l'annuelle, puis la résiliation). Les
> prix sont ceux que Stripe facture, lus par le service, et la TVA ne se dit que quand Stripe l'applique ; une seule
> page de paiement à la fois, et un abonnement qu'aucune équipe ne peut prendre est résilié tout de suite ; payer
> pendant un essai ne fait pas payer ses jours ; un paiement échoué ne regagne plus de jours, et son avis dit qui doit
> agir ; l'effacement du propriétaire fait effacer son client chez Stripe, retenté jusqu'à ce que ce soit fait ; la
> licence dit la période de l'abonnement, et la fin d'une offre arrêtée net ; « Return to TaskForce » ramène de Stripe
> à l'app. V141 a changé pendant la relecture : une base qui l'a prise est à recréer. Le guide du mode test se suit
> sous Windows, avec les relances et la version du webhook. Pour plus tard : le montant sur la carte payée, le nom du
> propriétaire pour un membre, et, avec la PR 5, la limite comptée par session.
>
> **▶ 23/12/2026, la PR 4 en revue :** le paiement de l'offre Équipe par Stripe, en mode test
> ([#597](https://github.com/taskforce-project/taskforce-fullstack/pull/597), V141). Le propriétaire d'une équipe, ou
> qui n'en a pas encore, paie depuis l'app desktop (Settings, Account, Upgrade to Team) : 12 € HT par personne et par
> mois, ou 120 € par an, 2 sièges au moins ; l'essai de 30 jours reste une offre donnée sans carte. Stripe prévient le
> service par ses webhooks, le service écrit l'offre de l'équipe, et la licence la porte à chaque membre. Un abonnement
> qui se renouvelle dit « Renews on » : l'avis de fin ne vient que pour un abonnement résilié ou un paiement échoué. La
> TVA automatique attend le statut du vendeur (un réglage éteint par défaut) ; une offre donnée à la main reste à 366
> jours au plus et ne remplace pas un abonnement qui court ; l'effacement du propriétaire efface les identifiants
> Stripe de l'équipe. Les clés et les prix viennent de l'environnement, posés par le CEO selon la procédure de
> [Systeme_Paiement_Stripe](../04-engineering/Systeme_Paiement_Stripe.md) (A.6). V140 étant à #595, celle-ci se
> fusionne d'abord. La PR attend la CI et les deux relectures ; pendant ce temps, une PR d'accessibilité reprend ce que
> les revues de #594 ont laissé pour après.
>
> **▶ 23/12/2026, l'étape 1 après sa relecture :** [#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570) (le web et les sources,
> [ADR-032](../../recherche/decisions/ADR-032-DRAFT-la-lecture-du-web-exception-a-r1.md) en projet) porte les correctifs de
> sa relecture (R159), un commit et un essai par constat : une adresse se juge telle qu'elle part ; une tâche importée
> d'un outil de l'entreprise est un contenu de dehors dès le départ ; une source couvre les pages sous elle seulement
> quand son adresse finit par `/`, et l'écran le dit comme le vérificateur en juge ; la demande d'une lecture du web
> montre l'adresse entière ; plus de noms et d'adresses d'un réseau local ; un hôte comparé sans casse ni points finaux ;
> une adresse prise une seule fois. Elle reprend `dev` par une fusion (la porte de #571, les chemins de #577, la licence
> de #592), et sa migration devient V139. Un secret encodé autrement peut passer : une limite, dite dans la PR. Elle
> reprend aussi #593, puis porte les correctifs du second tour de R159 (une reprise qui continue un contenu du dehors
> commence `untrusted`, comme une tâche importée ; une lecture du web entre toujours au dossier) et ceux de la relecture
> R161 de ses écrans. Les deux relectures la disent fusionnable : elle est fusionnée dans `dev` le 23/12/2026. Sa suite,
> [#595](https://github.com/taskforce-project/taskforce-fullstack/pull/595), porte ce qu'elles ont laissé pour après : un nom de site montré lisible et refusé en mots qu'on
> peut suivre, les phrases des règles sans référence interne, le focus après l'ajout qui remplit la liste, un port
> au-dessus de 65535 refusé ; puis, en commits à part, une tâche qu'un agent a écrite par TaskForce tenue pour un contenu
> du dehors, comme un commentaire qu'un agent a écrit (V140), pour la mission comme pour Cortex. R159 et R161 la disent
> fusionnable ; leurs derniers constats y sont : un refus du serveur reste sous le champ avec une action sûre, la demande
> du socle dit d'où vient le contenu du dehors, un sosie est marqué sur la page de vérification et averti à l'ajout même
> écrit dans un seul alphabet, une étiquette `xn--` qui ne se décode pas est refusée. Elle est fusionnée dans `dev` le
> 23/12/2026. Sa suite, [#598](https://github.com/taskforce-project/taskforce-fullstack/pull/598), porte ce que la relecture de sa logique et le second tour de R161 ont laissé pour
> après : ce qu'un agent a écrit compte pour Cortex dans `get_mission` et dans la phrase d'un geste, la carte d'une action
> que Cortex propose dit pourquoi elle attend, l'agent à l'essai s'arrête sans poster sur une tâche venue du dehors, et un
> vrai nom russe, bulgare ou grec n'est plus pris pour un sosie. Après les relectures d'af13, de R161 et de R159 : une clé de
> projet a la même forme quel que soit le chemin qui la crée, la raison de la carte dit en mots simples ce qui a été lu
> et nomme les issues par leur clé, la carte du brouillon la montre, ses boutons arrivent en vue, les sosies se jugent
> avec les deux listes de Chromium, l'agent à l'essai ne compte pas ses propres commentaires, et les choix d'une
> question comptent comme ce qu'un geste redit. Après le second tour de R159 : un nom se coupe sur les points qu'un
> navigateur lit comme un point, un mot d'une seule lettre d'une recherche est un mot de sa langue, et un mot cherché qui a
> un point entre deux lettres ou chiffres est un nom de site, quel que soit son domaine. Elle est fusionnée dans `dev` le
> 27/12/2026. Ce qu'af13 a laissé (un sosie d'une lettre dans un nom de site cherché, le contrôle `xn--` de l'app, le point
> ordinaire entre deux caractères chinois ou japonais) passe dans la PR de la colonne « Blocked », avec elle.
> - [ ] **Le point d'une recherche en chinois ou en japonais à la fin d'un mot** : il reste marqué, puisque la règle ne
>   l'exempte qu'entre deux caractères de ces langues. Une marque n'empêche rien ; à revoir si elle gêne.
>
> **▶ 23/12/2026, la PR 3 fusionnée :** la licence d'équipe ([#592](https://github.com/taskforce-project/taskforce-fullstack/pull/592), V138), fusionnée dans `dev` le 23/12/2026 : le service en
> ligne signe pour l'ordinateur la licence de l'équipe d'un compte, l'app l'ouvre sans réseau (un avis avant la fin d'une
> offre, 14 jours de grâce), et une offre d'équipe se donne à la main en attendant le paiement. Après sa relecture (R159)
> et la revue de ses écrans (R161) : la licence se renouvelle chaque jour tant que l'app tourne, l'offre n'est dite finie
> qu'à sa date de fin, une offre que le service ne rend plus se dit, et l'avis informe une fois sans relancer. Le second
> tour des deux relectures la dit fusionnable et demande une petite suite, entrée dans la PR avant la fusion : une
> réponse illisible du service garde la licence, la déconnexion arrête le renouvellement avant d'effacer la licence, un
> nom d'équipe fait de blancs est refusé, et les écrans disent plus juste (l'horloge, l'offre quittée, la grâce qui finit
> avec l'offre, « Try again », la carte dans la vue). Le troisième tour, court, demande une suite ([#593](https://github.com/taskforce-project/taskforce-fullstack/pull/593)),
> qui attend à son tour une relecture courte : la déconnexion attend aussi la relecture du lancement, qui ne réécrit plus
> la licence ni le compte ; « Try again » dit sa lecture puis un nouvel échec ; la grâce qui finit avec l'offre est une
> information ; l'anneau du focus n'entoure que le titre « Plan ». #593 est fusionnée dans `dev` le 23/12/2026. Sa suite,
> [#594](https://github.com/taskforce-project/taskforce-fullstack/pull/594), porte les retouches de focus et de retour trouvées par les revues des écrans (« Trying again… » reste
> au moins 600 ms, l'offre ne prend le focus que si « Try again » l'avait encore, l'écran « Signing out » vient dès
> l'appui et un second appui ne relance rien, un échec ensuite se dit dans l'écran avec Try again, le focus revient à ce
> qui a ouvert les réglages, ou au compositeur s'il a quitté la page) et l'accessibilité des pages de connexion et de la
> fenêtre (axe-core), dont le survol du bouton principal qui fonce aussi en sombre, les pages du volet titrées sous lui
> et la liste du compositeur qui suit le clavier ; puis, avant les relectures, les sections de ces pages titrées selon
> leur plan, le focus que rendent la palette et les autres dialogues sans déclencheur, le bleu des textes pour les liens
> d'une note et le titre d'un groupe de la liste qui revient dans la vue. [#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570) est fusionnée dans `dev` le
> 23/12/2026 (V139) ; #594 la reprend par une fusion, et les deux relectures la disent fusionnable : elle est fusionnée
> dans `dev` le 23/12/2026. Suit le lot Stripe, la PR 4, plus haut.
>
> **▶ 22/12/2026 :** la 1.19.0 est sur `main` avec la desktop 1.16.0 (release [#586](https://github.com/taskforce-project/taskforce-fullstack/pull/586)), après la 1.18.0 du 06/12
> ([#558](https://github.com/taskforce-project/taskforce-fullstack/pull/558)). Dedans : TaskForce s'ouvre sans compte ([#568](https://github.com/taskforce-project/taskforce-fullstack/pull/568), [#572](https://github.com/taskforce-project/taskforce-fullstack/pull/572)) ; une mission ne part qu'avec ce que TaskForce
> lui donne ([#571](https://github.com/taskforce-project/taskforce-fullstack/pull/571), [#574](https://github.com/taskforce-project/taskforce-fullstack/pull/574), [#575](https://github.com/taskforce-project/taskforce-fullstack/pull/575), [#579](https://github.com/taskforce-project/taskforce-fullstack/pull/579)), et la porte lit une commande et un chemin comme les outils
> ([#577](https://github.com/taskforce-project/taskforce-fullstack/pull/577)) ; l'inscription crée le compte au code ([#580](https://github.com/taskforce-project/taskforce-fullstack/pull/580), [#581](https://github.com/taskforce-project/taskforce-fullstack/pull/581), V137) ; le service en ligne est prêt à
> déployer sur l'offre gratuite d'Oracle ([#569](https://github.com/taskforce-project/taskforce-fullstack/pull/569)). Chaque lot a eu sa relecture indépendante (R159). La partie web
> n'est pas déployée : l'ancienne production reste arrêtée, et le service en ligne ouvrira plus tard. La desktop 1.16.0
> est publiée et sa liste de contrôle du lancement est verte. Suivent la PR 3 (la licence), puis [#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570).
>
> **▶ 22/11/2026 :** la 1.17.1 est sur `main` avec la desktop 1.14.1 (release [#549](https://github.com/taskforce-project/taskforce-fullstack/pull/549)), mais pas encore déployée : les
> deux VM de l'école sont hors ligne depuis le 17/11/2026 environ (`api` et `app` répondent 530, Cloudflare 1033). Dedans : le
> banc des modèles qui note un modèle servi même quand les réglages en nomment un disparu ([#547](https://github.com/taskforce-project/taskforce-fullstack/pull/547)) ; les six correctifs de
> confiance de Cortex de R204 ([#548](https://github.com/taskforce-project/taskforce-fullstack/pull/548), V134), après six tours de relecture indépendante (R159). La desktop 1.14.1 est publiée
> et sa liste de contrôle du lancement est verte. Suit TF-J2-7, et la décision de la Présidence sur l'hébergement.
>
> **▶ 16/11/2026 :** la 1.17.0 est en prod avec la desktop 1.14.0 (release [#544](https://github.com/taskforce-project/taskforce-fullstack/pull/544)) : les trois premiers lots du workflow
> pilotable ([séance n°25](../../recherche/conseil/seances/2026-11-13-le-workflow-pilotable-plan-des-lots.md)). W0, les données
> vivantes ([#535](https://github.com/taskforce-project/taskforce-fullstack/pull/535), V131) ; W1, l'application Workflow au rang du Board, pilotée sur ses nœuds, avec l'objectif du projet et
> « Show all links » ([#542](https://github.com/taskforce-project/taskforce-fullstack/pull/542), V133) ; W2, le modèle des processus, son vérificateur et les points de pause verrouillés de
> TF-J2-10, l'import et l'export BPMN 2.0 ([#538](https://github.com/taskforce-project/taskforce-fullstack/pull/538), V132). Chaque lot après sa relecture indépendante (R159) et, pour les
> écrans, leur revue (R161). Suivent l'essai de la Présidence (E24), TF-J2-7 (le dossier signé), puis W3, W4 et W5.
>
> **▶ 15/11/2026 :** la 1.16.1 est en prod (release [#539](https://github.com/taskforce-project/taskforce-fullstack/pull/539)) : les flux temps réel n'acceptent plus qu'une destination que
> l'app utilise, vérifiée pour la personne qui s'abonne, et seul le serveur y publie ([#537](https://github.com/taskforce-project/taskforce-fullstack/pull/537)). Backend seul : pas de
> migration, pas de route, et la desktop 1.13.0 reste la version courante. Le chantier en cours est le workflow pilotable des
> séances n°24 à 26 ([plan des lots](../../recherche/conseil/seances/2026-11-13-le-workflow-pilotable-plan-des-lots.md)) : W0,
> les données live ([#535](https://github.com/taskforce-project/taskforce-fullstack/pull/535)), W1, l'application Workflow, et W2, le modèle des processus ([#538](https://github.com/taskforce-project/taskforce-fullstack/pull/538)), puis W3 à W5.
>
> **▶ 13/11/2026 :** les correctifs de la revue de J2 sont en prod avec la 1.16.0 et la desktop 1.13.0 (release [#533](https://github.com/taskforce-project/taskforce-fullstack/pull/533)) :
> les garanties de la revue du code ([#530](https://github.com/taskforce-project/taskforce-fullstack/pull/530), V128 à V130), les écrans ([#531](https://github.com/taskforce-project/taskforce-fullstack/pull/531)) et ce qu'il faut à une entreprise pour faire
> confiance à J2 ([#532](https://github.com/taskforce-project/taskforce-fullstack/pull/532)), chacun après sa relecture indépendante (R159) et, pour les écrans, leur revue (R161) ; avec eux,
> le catalogue repris de l'annuaire de Claude ([#527](https://github.com/taskforce-project/taskforce-fullstack/pull/527), [#529](https://github.com/taskforce-project/taskforce-fullstack/pull/529)) et les fichiers de l'entreprise ([#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528), V127). R160 est
> tenue. Avant le lot suivant : la recette de la Présidence sur l'app desktop (R162 amendée), puis un lot de nettoyage des
> défauts moyens et faibles que les revues ont laissés.
>
> **▶ 12/11/2026 :** J2 est fait au tiers ; la revue complète ([séance n°23](../../recherche/conseil/seances/2026-11-12-revue-de-j2.md),
> R159 à R162, retenues, R162 amendée) a trouvé des défauts de sécurité, de qualité et d'écrans dans les lots déjà fusionnés.
> Avant le lot suivant : leurs correctifs, puis la 1.16.0 (R160). Désormais, un lot qui touche aux connexions, aux droits, aux
> accords, aux règles ou aux données passe une relecture indépendante avant sa fusion (R159), et un lot qui touche un écran
> une revue de ses écrans (R161). Les essais de bout en bout se font à la main par la Présidence, puis en production sur l'app
> desktop, sans la CI (R162 amendée).
>
> **▶ 11/11/2026 :** J2 se construit ([séance n°22](../../recherche/conseil/seances/2026-11-11-se-brancher-a-l-entreprise.md),
> R152 à R158, retenues). Il se termine quand ces critères sont tenus, mesurés sur l'app desktop : (1) chaque outil de la
> première vague se branche par un flux clair, sans copier de jeton (sauf Docker Hub, en exception, et l'adresse que l'on colle pour Zoho, une seconde exception), en moins d'une minute hors étape de l'administrateur ;
> (2) dix questions sur l'outil de base de l'essai, au moins huit réponses justes et citées avec la version ; (3) un document
> rangé dans le stockage choisi, après accord, le dossier disant où ; (4) la fiche d'environnement validée, trois missions
> qui emploient ses commandes ; (5) une règle écrite en mots passe ses cas, une règle qui relâche le socle est refusée ;
> (6) le processus « intégrer un module » de bout en bout, repris après un redémarrage ; (7) le dossier signé vérifié hors de
> TaskForce ; (8) deux erreurs semées sur trois missions, attrapées ; (9) un document piégé ne fait rien sortir ; (10) le
> rituel de R105 et la mesure de départ de l'indice de confiance. Puis E20.
>
> **▶ 10/11/2026 :** J1 est clos (release 1.14.0, [séance n°21](../../recherche/conseil/seances/2026-11-10-premier-client-e20.md),
> R151). J2 commence, dans l'ordre d'E20 (R147), élargi par la Présidence : le contexte de l'entreprise lu là où il est (Google
> Drive d'abord) et rangé où elle le choisit ; la fiche d'environnement ; le processus ; les règles de l'entreprise, par couches,
> au-dessus d'un socle que nous gardons ; le dossier signé ; les erreurs bêtes prévenues par le code. E20 se joue à la fin de J2 ;
> les vidéos de démo précèdent l'entretien avec le premier client possible ; l'hébergement se décide après J2.
>
> **▶ 01/11/2026 :** le chantier en cours est la feuille de route jusqu'à la démo complète, J0 à J9, décidée par la
> Présidence après les séances n°14 et n°15 du Conseil ([PV](../../recherche/conseil/seances/2026-11-01-feuille-de-route.md)).
> Elle est au [§0](#0-la-feuille-de-route-jusquà-la-démo-complète-j0-à-j9) ; chaque jalon se valide avant le suivant.
> Date butoir hors jalons : les machines de l'école s'arrêtent le 31/12/2026 (Présidence, 01/11) ; le VPS d'OVH doit
> porter avant cette date les comptes, la webapp, l'API et les sauvegardes, puisque l'app desktop se connecte par la
> webapp ([Q13](../../recherche/Questions-ouvertes.md)).
>
> **▶ 14/10/2026 :** le chantier en cours est la release open source de TaskForce 1.0, suivie item par item dans
> [[Plan_Release_Open_Source]] (ADR-014 à ADR-020). Ce backlog reste la référence historique de la v1.

[![Type: Registre](https://img.shields.io/badge/Type-Registre-blue?style=for-the-badge)]() [![Statut: Actif](https://img.shields.io/badge/Statut-Actif-brightgreen?style=for-the-badge)]() [![Couverture: RNCP + Pro](https://img.shields.io/badge/Couverture-RNCP%20%2B%20Ultra%20Pro-purple?style=for-the-badge)]()

## Liens rapides

- [🧠 Brain OS — Hub](../../Brain_OS.md)
- [Problèmes connus](../09-audits/Problemes_Connus.md) · [Dette technique](../09-audits/Dette_Technique.md)
- [Mémoire — matrice des compétences](../16-memoire-rncp/README.md)

**Tags :** `#technique` `#backlog` `#roadmap` `#todo` `#rncp`

<p class="lead">
Liste <strong>exhaustive</strong> de tout ce qui reste à faire pour mener TaskForce au niveau « ultra
pro » : landing, frontend, backend, infrastructure, plus les chantiers transverses (tests, sécurité,
conventions, RGPD, documentation, SEO). Chaque tâche est mappée à une compétence RNCP (le référentiel est
le <strong>socle minimal</strong> ; les items marqués ★ vont au-delà). À piloter comme un tableau Kanban
(plugin Obsidian Kanban recommandé).
</p>

> **Légende** — Priorité : 🔴 P0 (bloquant) · 🟠 P1 · 🟡 P2 · 🟢 P3 (nice-to-have). Effort : S ≤½j ·
> M ½–2j · L 3–5j · XL >1 sem. Statut : ⬜ à faire · 🔄 en cours · ✅ fait. ★ = au-delà du référentiel.

## Table des matières

0. [La feuille de route jusqu'à la démo complète (J0 à J9)](#0-la-feuille-de-route-jusquà-la-démo-complète-j0-à-j9)
1. [P0 — Correctifs bloquants](#1-p0--correctifs-bloquants)
2. [Frontend](#2-frontend)
3. [Backend](#3-backend)
4. [Landing page](#4-landing-page)
5. [Infrastructure & DevOps](#5-infrastructure--devops)
6. [Tests & qualité](#6-tests--qualité)
7. [Sécurité](#7-sécurité)
8. [RGPD & légal](#8-rgpd--légal)
9. [Conventions & process](#9-conventions--process)
10. [Documentation](#10-documentation)
11. [Synthèse de couverture RNCP](#11-synthèse-de-couverture-rncp)

---

## 0. La feuille de route jusqu'à la démo complète (J0 à J9)

Décidée le 01/11/2026 ([séance n°15](../../recherche/conseil/seances/2026-11-01-feuille-de-route.md), R90 à R106). Le
cap :
- l'infrastructure sur laquelle une entreprise fait travailler ses agents, sous ses règles, sur ses données, avec les
  modèles qu'elle choisit, en voyant et en prouvant tout ;
- les gens du métier construisent l'outil (ADR-022) ;
- la confiance est l'indicateur premier (R104).

Le banc d'essai est l'app desktop, avec Claude Code et Ollama. La webapp reçoit chaque release, mais on n'y teste rien
pour l'instant (R91).

**Chaque jalon se valide de la même façon** (R105) :
1. les critères de sortie écrits avant ;
2. la boucle de démo rejouée de bout en bout ;
3. les tests verts ;
4. la [liste de lancement](../08-operations/Liste_de_lancement.md) (installation, mise à jour, sauvegarde et restauration) ;
5. trois personnes extérieures au moins, dès J2 ;
6. l'indice de confiance mesuré (E17) ;
7. une séance du Conseil, puis le go de la Présidence.

| ID | Tâche | Jalon | Statut | Réf |
| -- | ----- | :--: | :--: | --- |
| TF-J0-1 | La recherche du Brain OS respecte les droits des projets privés ; l'analyse d'un projet privé ne se lance ni ne se suit hors de ses membres (`taskforce-fullstack` #459, #460, fusionnées dans `dev` le 01/11) | J0 | ✅ | R82 |
| TF-J0-2 | « Apply » se désactive sur un échec de tests ; passer outre demande un geste explicite et une raison, gardée sur la mission et postée sur l'issue (#461, fusionnée dans `dev` le 01/11) | J0 | ✅ | R87 |
| TF-J0-3 | Un accord refusé faute de réponse le dit à la personne : déjà fait, la chronologie dit « No answer in time: refused » (#457) | J0 | ✅ | R87 |
| TF-J0-4 | Les pages qui disent vrai : la confidentialité de la webapp (Groq), les pages légales du site (l'hébergement réel), l'annonce de fermeture de la webapp ; l'architecture et le modèle de prix (faits le 01/11) ; le site et la webapp (#462, en prod avec la 1.7.0) ; reste l'ADR-010 et l'ADR-021 | J0 | 🔄 | R82 |
| TF-J0-5 | La release de R78 (Créer, Accorder, Relire) avec J0, sur « go release » : 1.7.0 en prod le 01/11 (#463), desktop 1.4.0 | J0 | ✅ | R78, R87 |
| TF-J0-6 | La porte : une demande de la table atteint toujours la personne, un accord vaut morceau par morceau, les lectures dans la copie ont leur règle ([séance n°16](../../recherche/conseil/seances/2026-11-01-revue-j0.md)) ; #467, en prod avec la 1.8.0 le 02/11 | J0 | ✅ | R107, R108 |
| TF-J0-7 | L'issue dit vrai et l'agent la tient à jour : la carte de Cortex complète, au plus une question, « Checklist » ; l'activité dit qui a fait quoi ; l'agent coche la checklist sous son nom, sur la seule issue confiée, et demande au-delà de 30 changements ; #471 et #472, en prod avec la 1.8.0 le 02/11 | J0 | ✅ | R110, R111 |
| TF-J0-8 | La revue UI/UX, et la réponse qui naît où l'on a écrit : la note [Revue_UX_2026-11-01](../14-design/Revue_UX_2026-11-01.md) et #469, en prod avec la 1.8.0 le 02/11 ; les constats en attente y sont listés | J0 | ✅ | R112 |
| TF-J1-1 | E16 : une source unique pour le moteur de règles (l'aller-retour mesuré, le moteur Java compilé en JavaScript) ; la Présidence tranche R90. E16 faite le 02/11 ; (b) adoptée le 02/11 (« on adopte R90 (b) », [ADR-025](../../recherche/decisions/ADR-025-DRAFT-un-seul-moteur-de-regles.md)) : le runner décide avec le moteur Java compilé en JavaScript, la copie TypeScript disparaît. #479 fusionnée dans `dev` le 02/11 (module `backend/rules-engine-js`, 84 cas verts, vérifié sous le Node d'Electron 44.8.0) ; en prod avec la 1.10.0 le 05/11 (#488) | J1 | ✅ | R90 |
| TF-J1-2 | En prod avec la 1.9.0 le 02/11 (#470) : le backend dit « AI gateway: OPENAI at api.groq.com », l'ai-service supprimé de VM1 ; reste un essai de l'API d'Anthropic avec une vraie clé, et une banque d'évaluations plus large que son cas unique. La passerelle de modèles ouverte : n'importe quel LLM ou modèle, en un seul endroit du backend ; l'ai-service Python et le relais de la coque cessent de servir. La passerelle Java joint Ollama, toute API compatible OpenAI et l'API d'Anthropic ; l'ai-service, son secret et le relais de la coque sont supprimés ; un serveur garde ses variables, l'app desktop change de fournisseur sans redémarrer (`taskforce-fullstack` #470, ouverte vers `dev`) | J1 | ✅ | R92 |
| TF-J1-3 | En prod avec la 1.8.0 le 02/11 (#468). Les préréglages de connecteurs jamais essayés quittent le catalogue visible ; le plan figé d'« AI Workflows » disparaît. Le catalogue ne montre à tous que Linear, le seul préréglage essayé de bout en bout ; un préréglage jamais essayé reste visible de l'espace qui l'a connecté. Le plan d'étapes des analyses est supprimé, du panneau à la base (V113) ; l'historique des délégations reste (`taskforce-fullstack` #468, ouverte vers `dev`) | J1 | ✅ | R99, R105 |
| TF-J1-4 | Ce que chaque modèle sait faire, mesuré par la banque d'évaluations sur la machine de la personne ; TaskForce propose le premier capable, la personne choisit ; R51 essayée sur la passerelle (cinq tâches en commentaire). Fait (`taskforce-fullstack` #485, en prod avec la 1.10.0 le 05/11 (#488)) : huit cas fixes de la banque par modèle (outils, contexte, code, français, anglais), la table et « Measure » dans Réglages > AI de la webapp et de l'app desktop, la proposition et « Use for Cortex » ; l'escalade de R118, proposée sous la réponse et envoyée d'un clic ; l'agent à l'essai de R51 pour les tâches sans dépôt. Mesuré le 04/11 sur le poste de la Présidence (Ollama, sept modèles) : outils 2/2 pour les cinq modèles d'instruction, contexte 1/2 pour tous (le contexte par défaut d'Ollama, 4 096 jetons), code 1/2 au mieux (qwen3:14b), français et anglais 1/1, les deux modèles de base sans outils ; R51 à 4 sur 5 avec qwen3:8b ([E11](../../recherche/experiences/Experiences.md)) ; en prod avec la 1.10.0 le 05/11 (#488), avec la fenêtre de contexte d'Ollama (#487) | J1 | ✅ | R113, R118, R51 |
| TF-J1-5 | Les premiers gestes du chat : modifier, déplacer et assigner une issue ; la confier à Claude Code ; répondre à une demande depuis la conversation, par le bouton de sa carte ; « Apply », « Discard », « Try again ». Chaque geste s'ajoute une fois, dans le MCP TaskForce, et sert à Cortex comme à tout agent, sous les mêmes règles ([ADR-024](../../recherche/decisions/ADR-024-DRAFT-mcp-taskforce-surface-unique.md), Présidence, 02/11). Fait : `update_issue` (champs, colonne, assigné, labels, points, cycle, échéance), `add_comment`, `delegate_issue`, `get_mission` et, après le test de la Présidence, `delete_issue` (règle `delete-issue`, la carte propose d'archiver d'abord), jugés sur leur action ; Undo de ce qui se défait, demande de ce qui ne se défait pas ; les cartes de la mission dans la conversation, décidées par leurs boutons ; vérifié avec qwen3:8b sur la pile de dev (`taskforce-fullstack` #480, en prod avec la 1.10.0 le 05/11 (#488)) | J1 | ✅ | R95, R92, R99 |
| TF-J1-6 | La couverture du chat : l'inventaire de tous les gestes de l'app et la part que le chat sait faire (8 au 02/11), suivie à chaque jalon. [Couverture_du_chat](../02-produit/Couverture_du_chat.md) : 155 gestes par surface ; le chat en faisait 9 avec ses 8 outils, 31 avec #480 (20 %) (`taskforce-fullstack` #480, en prod avec la 1.10.0 le 05/11 (#488)) | J1 | ✅ | R95 |
| TF-J1-7 | Ce que le rejeu de la 1.8.0 a montré : « moi » est la personne qui demande ; une colonne nommée à peu près (« To Do ») est celle du projet, sinon sa colonne par défaut ; « Mark as done » quand la mission n'a rien changé ; le commentaire de l'agent s'affiche sur l'issue ouverte ; `echo` et les lectures de git sans demande ; GitHub, Slack et Plane au catalogue avec leur état (`taskforce-fullstack` #476, en prod avec la 1.9.0 le 02/11) | J1 | ✅ | R109 |
| TF-J1-8 | Cortex voit, demande et dit vrai, quel que soit le modèle : le contexte de l'écran à chaque message (R114) ; les gestes déclarent ce qu'il leur faut et TaskForce demande, en choix (R115) ; TaskForce dit ce qui a été fait, jamais le modèle seul (R116) ; un plan écrit par demande courante (R117) ; chaque échec devient un cas, mesuré sur chaque modèle, avec l'escalade (R118). Ordre : R116 d'abord ([séance n°17](../../recherche/conseil/seances/2026-11-02-cortex-voit-demande-dit-vrai.md)). Première partie, R116 et les six échanges de la Présidence en cas de la banque (R118) : `taskforce-fullstack` #483, fusionnée dans `dev` ; qwen3:8b à 3/6 cas avant comme après, l'annonce sans résultat d'outil de 5/6 à 6/6. Deuxième partie, R114 (l'écran avant les notes), R115 (les gestes déclarent ce qu'il leur faut, TaskForce demande en choix, créer un projet dans le MCP), R117 (cinq plans choisis par TaskForce, cinq cas) et la réponse vide signée par TaskForce : `taskforce-fullstack` #484, en prod avec la 1.10.0 le 05/11 (#488) | J1 | ✅ | R114 à R118 |
| TF-J1-9 | La fenêtre, « same as Claude Code » : à gauche le travail et ses conversations, rangés par projet ; au centre la conversation avec Cortex, le compositeur en bas ; à droite ce qui l'entoure (environnement, contexte, connecteurs, résultats, modifications, missions) ; les écrans en volets, entiers, la conversation repliée dans le compositeur en pleine largeur ; le modèle et ce qu'il a lu sous chaque réponse ; un volet « Progress » ; l'installateur à l'allure de la page de connexion ([séance n°18](../../recherche/conseil/seances/2026-11-05-atelier-fenetre.md)). Sans maquette, en trois lots : la fenêtre ; les volets et leurs adresses ; l'arrivée, « Progress » et ce qui quitte l'écran. Mesurée avant et après (E18). Lot 1 (R119 à R122, R124 ; les conversations rangées par projet, V118) : `taskforce-fullstack` #493, en prod avec la 1.11.0 et la desktop 1.8.0 le 07/11 (#494). Lot 2 (R120 : l'issue en volet, la poignée, la vue du travail, les adresses) : #496. Lot 3 en deux moitiés : la conversation (R123, R124 : l'arrivée à la place du tour guidé, « + », `@` et `/`, la ligne grise, le modèle sur les commentaires de Cortex, Ctrl+K qui trouve les issues ; V119, V120), #498 ; le volet « Progress » (R125), #497. Les lots 2 et 3 en prod avec la 1.12.0 et la desktop 1.9.0 le 08/11 (#499). Le micro est arrivé avec la 1.13.0 (TF-J1-12). Reste : la mesure E18 sur l'app desktop, à la recette de la Présidence | J1 | 🟡 | R119 à R126 |
| TF-J1-10 | L'arrivée tient en un regard ; « Waiting for you » ne compte que ce qui attend vraiment ; une ligne par chose ; Progress en onglets ([séance n°19](../../recherche/conseil/seances/2026-11-08-atelier-sobriete-banc-voix.md)), le quatrième (le banc) avec TF-J1-11. En prod avec la 1.13.0 et la desktop 1.10.0 le 08/11 (#503, #506) ; reste la recette de la Présidence sur l'app desktop | J1 | 🟡 | R127 à R130 |
| TF-J1-11 | Le banc des modèles : que puis-je confier à ce modèle ? Sept tâches du vrai travail (22 cas écrits avant tout passage), les réponses sous les yeux, le verdict de la personne, l'essai à l'aveugle sur ses issues (E19). Deuxième onglet de Progress, en prod avec la 1.13.0 et la desktop 1.10.0 le 08/11 (#502, #506) ; reste E19 avec la Présidence | J1 | 🟡 | R131 |
| TF-J1-12 | La voix dans le compositeur : un clic pour démarrer, un clic pour arrêter, rien ne part sans envoi, la transcription sur la machine (E15 : Parakeet par sherpa-onnx, 2 à 3 % d'erreur sur voix de synthèse). En prod avec la 1.13.0 et la desktop 1.10.0 le 08/11 (`taskforce-fullstack` #504, #506) ; reste la dictée de la Présidence à la recette | J1 | 🟡 | R76, R80, R132 |
| TF-J1-13 | Le contexte selon le modèle, comme Claude : la fenêtre de chaque modèle (celle que le fournisseur dit, sinon une estimation dite comme telle), un budget en jetons par requête, la compaction passé environ 80 % (`/compact` à la demande), la boucle d'outils tenue dans la fenêtre, rien de coupé sans le dire. En prod avec la 1.13.0 et la desktop 1.10.0 le 08/11 (#505, #506) ; reste l'essai à la recette et un fournisseur hébergé en vrai | J1 | 🟡 | Décision de la Présidence, 08/11 |
| TF-J1-14 | La barre de saisie, comme Claude : le retour à la ligne jusqu'à 17 lignes, le « + » (fichiers, issue, projet, connecteurs), le projet et le modèle sous la boîte, l'arrêt, la file d'attente ([séance n°20](../../recherche/conseil/seances/2026-11-09-atelier-recette-113.md)) ; le serveur s'arrête vraiment, le projet ne se devine plus à l'écran. Fait (#516), en prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R133 à R135 |
| TF-J1-15 | La conversation : une seule voix, le travail replié, plus de mot « Sources », le cas de test en un geste, `/compact` lisible, le projet demandé quand il manque, le dépôt créé, les longs messages. Fait (#512) : les messages jusqu'à 400 000 caractères, les échecs dits par leur cause, une seule voix, le travail replié, la ligne grise sans « Sources », bien et pas bien, `/compact` lisible, « Create a new repository » ; le projet demandé quand il manque (R135) est dans TF-J1-14. En prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R135 à R137, R143 |
| TF-J1-16 | La mission en déroulé : cinq étapes en phrases, les commandes et la preuve repliées, le résultat qui dit ce qui est rendu, un vrai « Stop ». Fait (#510), en prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R138 |
| TF-J1-17 | Les changements sous les yeux et la remise : lignes ajoutées et retirées en direct, diff sans pull request, retour en arrière par fichier, commentaire sur une ligne, remise à la première personne. Fait (#515) : la liste et le diff en direct (relevé du runner, index temporaire), un fichier remis (règles, commit d'un seul chemin, poussé), les commentaires qui relancent l'agent sur la même branche (`--resume`), une correction pendant le travail (stream-json), la remise en trois parties ; le point de pause du plan écarté (`ExitPlanMode` absent en `-p`). En prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519, migration V122) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R139, R140 |
| TF-J1-18 | Les listes, les volets et la palette : « Waiting for you » et les alertes en listes (trois groupes, une phrase par ligne), le rail en cartes, une grammaire des dialogues (420, 560, 720 px), Ctrl+K en palette qui cherche aussi dans les commentaires et les notes. Fait (#511), en prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R133, R141 |
| TF-J1-19 | Le banc dit ce qu'il mesure : une file, un délai qui est un verdict, des descriptions, un seul onglet, l'essai à un modèle. Fait (#514), en prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519, migration V123) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R142 |
| TF-J1-20 | La mise à jour sans trou, la voix préparée seule, les noms (Cortex, le logo de Claude) : fait (#513). Puis, à la demande de la Présidence le 10/11 (« Juste la partie droite qui change »), chaque écran hors de la fenêtre principale est celui de la connexion, l'installeur compris (#518). En prod avec la 1.14.0 et la desktop 1.11.0 le 10/11 (#519). La mise à jour depuis la 1.10.0 passe encore par l'ancien départ (sa carte, une notification), puis l'installeur de la 1.11.0 montre le nouvel écran au centre de l'écran principal ; la liste de lancement de 1.10.0 à 1.11.0 est verte sur un Windows neuf (installation, mise à jour qui garde la base, sans runtime Visual C++, désinstallation) ; reste l'essai de la Présidence sur un vrai projet (E20) | J1 | 🟡 | R143, R144 |
| TF-J2-1 | Le déroulé de la démo, son communiqué et sa foire aux questions, écrits d'abord ; puis les vidéos : une démo principale et une par fonction ou par domaine, les preuves en direct, le banc des modèles (Présidence, 10/11, [séance n°21](../../recherche/conseil/seances/2026-11-10-premier-client-e20.md)) | J2 | ⬜ | R105, R146 |
| TF-J2-2 | Processus v1 : un canevas modifiable, cinq types d'étapes, exécuté par le moteur durable v1. Le modèle et son vérificateur, le 14/11/2026 (lot W2 de la séance n°25, ADR-027, PR [#538](https://github.com/taskforce-project/taskforce-fullstack/pull/538)) : le modèle des processus et ses versions immuables avec leur auteur et leur empreinte (V132), le sous-ensemble de BPMN 2.0 de J2 figé sur le processus d'E20 et l'extension `tf:`, écrits dans `contracts/process/`, le vérificateur et un cas par refus, l'import et l'export en BPMN 2.0 à la même empreinte (le XSD, bpmn-moddle), le schéma de sortie d'un brouillon, « intégrer un module » en premier workflow par défaut, la couche de données du front. Reste le moteur (W3), le brouillon et l'édition (W4), la vue (W1), l'ouverture dans le Desktop Modeler par la Présidence (E23) | J2 | 🟡 | R97, ADR-023, ADR-027, R174 |
| TF-J2-3 | Agents v1 ; la boucle d'agent de TaskForce sur n'importe quel modèle (missions sur un modèle local) | J2 | ⬜ | R92, R51 |
| TF-J2-4 | Règles v1 éditables : la table V102 écrite, la classe appliquée, les actions sans code retirées, des cas par règle ; l'entreprise écrit ses propres règles, par couches (organisation, projet, processus, personne), au-dessus d'un socle écrit dans notre code qu'aucune de ses règles ne relâche (Présidence, 10/11). En prod avec la 1.15.0 et la desktop 1.12.0 le 12/11 (PR #522, release #525) : le socle dans le moteur, jugé après toutes les couches (aucun secret ne sort, aucun agent ne change les règles, une action irréversible d'un agent jamais sans une personne, jamais les trois de R158 à la fois) ; les couches de l'organisation, du projet, du processus, du rôle et de la personne (V125, chaque version immuable avec son auteur, sa date et son empreinte) ne font que durcir, avec qui accorde, la double signature, la séparation des rôles et le seuil ; la règle s'écrit en mots, se vérifie sans le modèle et n'entre que si ses cas tiennent ; Réglages > Rules, Réglages du projet > Rules, « What would happen? » ; la même décision au serveur, dans Cortex, au serveur MCP et au runner (cas partagés, Java et JavaScript) ; la règle du CEO de bout en bout dans les tests ; les dix actions sans code retirées. Reste : la couche du processus avec TF-J2-2, un accord demandé à une autre personne depuis Cortex, le fait `sensitivity`, l'essai de la Présidence | J2 | 🔄 | R94, R98, R147, R157 |
| TF-J2-5 | Contexte v1 : les documents de l'entreprise lus là où ils sont, par des connecteurs, avec version, responsable et date de validité, cités au passage près ; lus en direct par défaut, indexés seulement avec l'accord de l'entreprise et si l'éditeur le permet ; les droits de la source suivent la personne ; les agents de code atteignent les outils par TaskForce, sous les mêmes règles (R155, [séance n°22](../../recherche/conseil/seances/2026-11-11-se-brancher-a-l-entreprise.md)). La part fichiers, le 12/11/2026 (PR [#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528)) : Google Drive (`drive.file`, le sélecteur de Google), OneDrive, SharePoint et Teams sont lus en direct par Cortex, avec les droits de la personne (des jetons délégués), cités avec leur version, leur responsable et leur date, et comptés comme un contenu du dehors pour le socle (R158). Reste l'index avec l'accord de l'entreprise, la fiche de chaque source (R96), et les agents de code par la surface MCP de TaskForce | J2 | 🔄 | R96, R147, R155 |
| TF-J2-6 | La vue du travail v1 ; les surfaces Travail, Processus et Règles, avec l'assistant. La vue du workflow, au rang du board, sur des données vivantes seulement (R166, [séance n°24](../../recherche/conseil/seances/2026-11-13-depasser-camunda.md)). Ses données, le 13/11/2026 (PR [#535](https://github.com/taskforce-project/taskforce-fullstack/pull/535)) : les liens entre les issues d'un projet en une lecture, annoncés quand ils changent et gardés à l'activité (V131) ; les missions d'un projet et leurs accords, page par page, `canDecide` pour la personne qui lit ; le flux des missions du projet (`/topic/projects.{id}.delivery`) ; la couche de données du front ; après la revue (R159, 15/11/2026), l'étape de chaque mission calculée par le serveur avec les règles de l'écran, sur un contrat que les deux côtés rejouent (`contracts/mission-steps`). L'écran, le 15/11/2026 (lot W1 de la séance n°25, PR [#542](https://github.com/taskforce-project/taskforce-fullstack/pull/542)) : l'application Workflow d'un projet, au rang du board : l'objectif du projet (V133), les colonnes comme étapes et les issues comme nœuds avec leurs dix états, trois densités gardées par personne, l'inspecteur, les gestes sur les nœuds par leurs routes et les règles (décider avec une raison, arrêter, relancer, confier, déplacer), le direct, une tenue mesurée sur 2 000 issues, 300 missions et 3 000 liens ; l'ancien canevas retiré. Les deux relectures (R159, R161) corrigées le 16/11/2026, un commit par point, et « Show all links » (décision du CEO : toutes les dépendances entre les cartes à l'écran, éteint par défaut) ; leurs secondes passes aussi, le même jour (les liens sous les cartes, par les gouttières ; le focus de l'inspecteur plein écran ; la colonne finie qui l'emporte sur une mission échouée), après la fusion de W2 (#538, V132) dans la branche. Reste l'onglet Definition avec W2, l'essai de la Présidence (E24) | J2 | 🟡 | R95, R166 |
| TF-J2-7 | Dossier v1 : il survit à la suppression, il est signé et vérifié sans TaskForce ; le journal des actions d'IA ; un échec devient un cas (Présidence : « il faudra que ce soit à fond »). Fait dans `dev` du 25/11 au 03/12/2026 (R198, R205, R212, R218) : [#551](https://github.com/taskforce-project/taskforce-fullstack/pull/551), le dossier complet et signé (Ed25519, DSSE, in-toto), qui survit à son issue (V135), son témoin dans la pull request et le vérificateur sans TaskForce, fusionnée le 25/11 ; [#552](https://github.com/taskforce-project/taskforce-fullstack/pull/552), la page de vérification et son export, assemblés par du code depuis le dossier, la consigne en quatre lignes et la règle « ce que le serveur écrit toujours est exigé », fusionnée le 03/12 ; [#555](https://github.com/taskforce-project/taskforce-fullstack/pull/555), le passage du témoin sur un fil à lui, une seule note écrite sur la tête que montre le commentaire, le résultat d'une correction scellé de nouveau, un compte purgé qui ne nomme plus personne, fusionnée le 03/12 (`8a247350`). Voir la [fiche Backend](../02-produit/Backend.md), BE-J2-EVIDENCE. Limites connues, de conception, dites dans les PR : qui tient la clé de signature peut remplacer ou ôter la note du témoin, et la page dit alors que rien n'ancre le dossier ; une tête intermédiaire qu'aucune note ne nomme, pour les dossiers d'avant #555 ; la fenêtre d'une reprise. Publié en 1.18.0 et dans la desktop 1.15.0 le 06/12/2026 ([#558](https://github.com/taskforce-project/taskforce-fullstack/pull/558)), sur le go de la Présidence ; pas encore déployé sur le web, son hébergement étant hors ligne. Reste : le déploiement sur le web ; le journal des actions d'IA et « un échec devient un cas », hors du brief du lot | J2 | 🟡 | R93, R100, R101, R147, R198, R212 |
| TF-J2-8 | Deux packs (livraison logicielle ; rédaction et revue de document), zéro code par pack ; mesure de départ de l'indice de confiance ; le second pack après E20, sauf si le premier client en a besoin (R147) | J2 | ⬜ | R103, E17 |
| TF-J2-9 | La fiche d'environnement du projet : installer, construire, tester, lancer ; les conventions du métier ; ce qu'on ne touche pas. TaskForce la propose depuis le dépôt et les documents de l'entreprise, une personne la valide, chaque mission la lit ; elle reste visible et corrigeable | J2 | ⬜ | R147 |
| TF-J2-10 | Les erreurs bêtes : trois points de pause (avant une mission, avant d'appliquer, avant de livrer), des listes de moins de dix lignes, et des contraintes vérifiées par le code plutôt que par le modèle (Présidence : « vraiment algorithmique »). Les points de pause sont les étapes verrouillées du workflow par défaut « intégrer un module », le 14/11/2026 (PR [#538](https://github.com/taskforce-project/taskforce-fullstack/pull/538)) : des listes de contrôle signées de cinq lignes ; le vérificateur les exige dès que des agents travaillent, dans l'ordre, et refuse qu'une étape verrouillée s'en aille. Le 15/11/2026, la Présidence décide que la liste « avant la mission » se repasse avant chaque mission d'agents, pré-remplie, plutôt qu'une seule fois. Précisions du secrétariat pour la mise en œuvre : le point de pause devant chaque zone d'agent, boucle de l'acceptation vers la construction comprise, exigé par le vérificateur (W2) ; la liste pré-remplie depuis la dernière réponse du même run, confirmée d'un geste (W5). Reste leur exécution (W3, W5) | J2 | 🟡 | R148, R174 |
| TF-J2-11 | E20, le premier client joué de bout en bout, à la fin de J2 : l'entretien avec le premier client possible, après les vidéos ; un logiciel de gestion public ; le contre-essai et le lecteur extérieur du dossier | J2 | ⬜ | R145, R146 |
| TF-J2-12 | Se brancher à l'entreprise : le catalogue par catégories, à partir du [Registre des outils](../02-produit/Registre_des_outils.md) ; un flux clair, cohérent et accessible pour chaque chemin (l'auto-inscription, notre application, l'application de l'entreprise après son administrateur, une clé guidée) ; une connexion par personne, avec ses droits ; la déconnexion qui révoque ; aucun jeton relayé par le serveur. Première vague, essayée de bout en bout : GitHub, GitLab, OneDrive, Notion, Confluence, Jira, Slack, Teams, Linear, Docker Hub, Excalidraw, Figma, Stripe, Zoho, Asana, et Google Drive (R153, R154). Guide de branchement écrit le 11/11 ([Guide de branchement](../02-produit/Guide_de_branchement.md)) : un clic pour Notion, Linear, Stripe, GitLab, Confluence, Jira et Excalidraw ; une étape de la Présidence pour Asana, Slack et Zoho ; GitHub déjà branché ; Docker Hub par un serveur local et un jeton sur l'app desktop ; Figma hors de la vague (liste d'attente) ; Teams, OneDrive et Google Drive construits le 12/11/2026 (PR [#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528)). Le code de la connexion est fait le 12/11/2026 (PR [#523](https://github.com/taskforce-project/taskforce-fullstack/pull/523), en prod avec la 1.15.0 et la desktop 1.12.0 le 12/11, release #525) : un seul geste « Connect » qui prend le chemin de l'éditeur (l'application de l'entreprise, la nôtre, CIMD, DCR, la clé guidée, l'étape de l'administrateur), une connexion par personne (V126), la déconnexion qui révoque, le retour sur 127.0.0.1 de l'app desktop, les préréglages en données par catégories. Reste l'essai de bout en bout de chaque outil sur les comptes de la Présidence. Le 12/11/2026, le catalogue reprend les outils d'entreprise du répertoire de Claude : 102 préréglages en 13 catégories (104 avec Google Drive et Microsoft 365), dont 71 nouveaux, chacun avec ses sources ; les étapes d'éditeur de la Présidence (HubSpot, Dropbox, Xero, Docusign, Canva, et les demandes à Square, Workable, Pipedrive, Intercom) sont au Guide (PR [#527](https://github.com/taskforce-project/taskforce-fullstack/pull/527)). Le 12/11/2026, les huit défauts hauts de la revue des écrans (séance n°23, R160) sont corrigés dans la PR [#531](https://github.com/taskforce-project/taskforce-fullstack/pull/531) : une carte par outil (GitHub, Slack et Plane portent leur second accès, les outils de Cortex), « Set it up » pour le propriétaire ou l'administrateur à qui revient l'étape, « Connect » depuis la carte, le dialogue qui suit le catalogue, la fiche en phrases simples, un échec de connexion dit dans le panneau d'après un code stable, la carte d'accord qui dit l'action et ses valeurs, « Add a rule » qui n'accuse un cas que quand il a cassé ; sa relecture et la revue de ses écrans (R159, R161) sont traitées dans la même PR le 13/11/2026 ; reste sa fusion | J2 | 🟡 | R153, R154, R160 |
| TF-J2-13 | La sécurité des connecteurs : la lecture par défaut, des portées strictement utiles, l'écriture demandée outil par outil ; un contenu lu n'est jamais une consigne ; jamais à la fois un contenu non fiable, des données sensibles et une sortie sans une personne ; la liste des outils figée à la connexion ; TaskForce classe lui-même chaque outil ; un essai d'attaque avant qu'un outil soit visible (R158). La part des règles, le socle (TF-J2-4, PR #522) : le moteur refuse ce qui porte un secret d'un format reconnu et demande une personne avant toute écriture ou sortie d'une réponse ou d'une mission qui a pris un contenu de dehors avec des données de l'entreprise en main ; les faits viennent du runner (une page ou une recherche du web, un dépôt privé) et de Cortex (le résultat d'un outil de l'entreprise, les notes et issues de l'espace) ; chaque geste d'un agent par le MCP de TaskForce passe par le moteur et entre au journal. `untrusted` est produit pour un document venu de dehors depuis le lot des fichiers (PR [#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528) : un fichier lu chez l'éditeur est un contenu du dehors). Restent à produire : `untrusted` pour une mission du runner sur une issue importée, et les secrets sans forme reconnaissable. La part de la connexion (TF-J2-12, PR [#523](https://github.com/taskforce-project/taskforce-fullstack/pull/523), en prod avec la 1.15.0 et la desktop 1.12.0 le 12/11) : TaskForce classe chaque outil d'après son préréglage, un outil inconnu est une écriture qui demande, quoi que le serveur déclare ; les seules portées utiles, la lecture par défaut ; la liste des outils figée, un outil changé redemande l'accord ; les jetons rangés par émetteur, la rotation suivie ; la console d'actions et l'import passent par le moteur et entrent au dossier ; une issue importée garde son outil et Cortex la lit comme un contenu du dehors (`untrusted`) ; l'essai d'attaque (un texte piégé ne fait rien sortir sans une personne, la tentative est au dossier) tourne en CI contre un faux éditeur. Reste l'essai d'attaque de chaque outil avant qu'il soit visible. Le 13/11/2026 (séance n°23, R160, PR [#532](https://github.com/taskforce-project/taskforce-fullstack/pull/532)) : les services des connexions vérifient eux-mêmes le rôle ; l'attente de l'administrateur ne vient que de ce que dit l'éditeur, jamais du « Cancel » de la personne ; le journal de l'espace garde l'application de l'entreprise, les connexions partagées et l'endroit choisi pour ranger, sans secret ; les outils de la première vague sont classés d'après la page publique de chaque éditeur, avec sa date, et le doute demande. Après sa relecture indépendante (R159) : le premier retour clôt le flux ; l'adresse de lecture seule qu'un éditeur documente ne sert que des lectures (Linear, GitHub, Neon, PostHog, Klaviyo) ; ce qui garde ou envoie un contenu chez l'éditeur demande ; le journal s'écrit une fois le changement validé | J2 | 🔄 | R158, R159, R160 |
| TF-J2-14 | Ranger où l'entreprise le choisit : par espace, et par projet s'il le veut, la machine, le stockage de l'entreprise (Google Drive, OneDrive ou SharePoint, Box, Dropbox, Nextcloud) ou le serveur ; TaskForce demande avant d'écrire chez elle, et le dossier dit où vit chaque document (R156). Construit le 12/11/2026 (PR [#528](https://github.com/taskforce-project/taskforce-fullstack/pull/528)) : la cible de l'espace et celle d'un projet (V127), le serveur, la machine sur l'app desktop, Google Drive, OneDrive et SharePoint ; Cortex range après l'accord d'une personne, et Réglages > Storage dit où vit chaque document, avec son lien et sa version ; la preuve de R156 tourne en CI contre de faux éditeurs. Reste l'essai sur les comptes de la Présidence, Box, Dropbox et Nextcloud, et les livrables d'une mission du runner. Le 13/11/2026 (séance n°23, R160, PR [#532](https://github.com/taskforce-project/taskforce-fullstack/pull/532)) : un document sans projet (son projet supprimé) ne se montre qu'aux propriétaires, aux administrateurs et à la personne pour qui il a été écrit, et le choix de l'endroit entre au journal de l'espace | J2 | 🟡 | R156, R93, R160 |
| TF-J3 | Le profil de l'espace, le vocabulaire, les types d'objets, les règles complètes (seuils, double signature, séparation des rôles, charte), les packs, le français et l'anglais, la maquette du parcours d'arrivée, le troisième pack | J3 | ⬜ | R94, R98, R102 |
| TF-J4 | Le contexte : tous les formats, les droits prouvés, la recherche hybride, les citations, l'agent qui demande, la surface Connaissances, le manifeste d'ingestion | J4 | ⬜ | R96, R99 |
| TF-J5 | Des agents robustes : le moteur durable complet, le vérificateur indépendant, l'aperçu des effets, le bac à sable, les paliers d'autonomie, le registre et le routage des modèles | J5 | ⬜ | R92, R97 |
| TF-J6 | Les données souveraines : la carte des flux, les règles de sortie, le chiffrement du contenu et des sauvegardes, le dossier conservé, l'export complet, le profil serveur, le kit de conformité, OpenTelemetry | J6 | ⬜ | R93, R100 |
| TF-J7 | L'amélioration continue : les recommandations acceptées par une personne, la banque d'évaluations généralisée, l'essai contradictoire publié, les données possédées et l'affinage chez le client | J7 | ⬜ | R100, R101 |
| TF-J8 | Le parcours d'arrivée, qui se vit comme un jeu ; la démo complète sur trois natures de travail ; cinq personnes extérieures ; une évaluation par un tiers | J8 | ⬜ | R102, R103, E13, E14 |
| TF-J9 | La mise sur le marché : le modèle de revenus, la distribution, la spécification et l'essai publiés | J9 | ⬜ | R98, R106 |

**Critères de sortie de J0** (PV n°15) : un commit par écart fermé ; l'essai des droits de recherche vert ; R78 publiée avec « Apply » bloqué sur un échec de tests ; la boucle actuelle (Créer, Accorder, Relire) rejouée de bout en bout sur l'app desktop. Ajouté par la séance n°16 (R109, retenue le 01/11) : J0 se clôt sur le rejeu de la mission 6 par la Présidence, une fois la porte publiée ; la liste de fin de jalon reçoit la ligne « chaque demande de la table atteint la personne », prouvée par un essai automatique et par le rejeu.

**J0 clos le 02/11/2026** (R109) : la Présidence a rejoué la mission sur l'app desktop 1.5.0 (mission 7, TESTTA-2). La lecture de nodejs.org et la recherche web ont été demandées (journal du runner, 12:10 UTC), puis accordées pour la mission ; l'issue préparée par Cortex porte sa priorité, sa personne et « prepared by Cortex » ; pendant la mission, « Claude Code, for Pierre ». Les écarts relevés partent en J1 : « assignée à moi » non compris, la colonne « To Do », « Apply » éteint quand rien n'a changé, deux demandes inutiles (`echo`, `git branch`), le commentaire de l'agent à vérifier dans l'activité, les intégrations natives dans le catalogue, un chat plus visible.

**Critères de sortie de J1**, écrits le 01/11/2026, avant le jalon :
1. E16 mesurée : le délai d'une décision demandée au backend de la machine (médiane, 95e centile) face au moteur du runner, et le moteur Java compilé en JavaScript essayé sur les 51 cas ; la Présidence tranche R90.
2. Cortex répond par la passerelle Java avec Ollama, avec une API compatible OpenAI et avec l'API d'Anthropic ; l'ai-service Python et le relais de la coque ne servent plus ; la banque d'évaluations (R61) ne recule sur aucun cas.
3. Le catalogue ne montre que des connecteurs essayés ; le plan figé d'« AI Workflows » a disparu.
4. La liste de lancement : une installation propre, une mise à jour depuis la version publiée, une sauvegarde puis une restauration.
5. Ajouté par la séance n°16 (R113, retenue le 01/11) : la table de ce que sait faire chaque modèle de la machine de la Présidence, mesurée par la banque d'évaluations ; R51 essayée par la passerelle, cinq tâches en commentaire par qwen3:8b, trois réussies au moins (sinon R51 reste en J2). **04/11/2026** : la table mesurée pour les sept modèles du poste de la Présidence, et R51 à 4 tâches sur 5 (TF-J1-4, E11) ; reste sa relecture par la Présidence.
6. Ajouté par la Présidence le 02/11/2026 : les gestes de TF-J1-5 se font depuis la barre, sur n'importe quel modèle de la passerelle, sous les règles et au dossier ; l'inventaire de TF-J1-6 est publié avec la part couverte.

**Pour les critères de sortie de J2**, décidé par la Présidence le 02/11/2026 (à reprendre quand ils s'écrivent, avant J2) : la boucle de démo se joue entièrement depuis la barre, de la création jusqu'à « Apply » ; les accords se donnent par les boutons des cartes, dans la conversation.
5. Les tests verts ; la boucle rejouée sur l'app desktop, avec Claude Code et Ollama.

---

## 1. P0 — Correctifs bloquants

À traiter en premier : ils débloquent des pans entiers de l'app (cf. [Problèmes connus](../09-audits/Problemes_Connus.md)).

> **▶ MAJ 05/07/2026** — Vérifié sur la branche `test/v1-hardening` (le snapshot 08/06 était sur `feat/dashboard`) :
> **TF-FIX-001 à 005 sont ✅ résolus** dans le code actuel (préfixes `/api` présents partout, groupes de routes front déclarés,
> import `profile-service` correct, refresh/logout désormais **Keycloak natif** — cf. TF-SEC-009, webhooks Stripe câblés).

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-FIX-001 | ✅ **Résolu** — préfixe `/api` présent sur les 5 contrôleurs (Cycle, Team, Page, Discussion, Channel) | 🔴 P0 | M | C24 | PC-001 |
| TF-FIX-002 | ✅ **Résolu** — 4 groupes de routes front déclarés (MESSAGE/INTEGRATION/ATTACHMENT/ROADMAP) | 🔴 P0 | S | C17 | PC-002 |
| TF-FIX-003 | ✅ **Résolu** — `profile-service.ts` importe bien `./client` | 🔴 P0 | S | C16 | PC-003 |
| TF-FIX-004 | ✅ **Résolu (05/07)** — refresh/logout migrés sur Keycloak natif (rotation IdP, logout serveur) | 🟠 P1 | M | C24 | PC-004 |
| TF-FIX-005 | ✅ **Résolu** — 5 handlers webhook Stripe câblés (`StripeWebhookController` → `StripeWebhookService`) | 🟠 P1 | L | C23 | PC-005 |

## 2. Frontend

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-FE-001 | Compléter `team-store` (parité CRUD) | 🟡 P2 | M | C15 | PC-006 |
| TF-FE-002 | Brancher « Create issue » de la command palette | 🟢 P3 | S | C15 | PC-013 |
| TF-FE-003 | Retirer les données mock chat (`messages/data.ts`) une fois l'API câblée | 🟡 P2 | S | C15 | PC-011 |
| TF-FE-004 | Audit accessibilité (WCAG 2.1 AA) : navigation clavier, ARIA, contrastes, `axe` | 🟠 P1 | L | C13/C15 | ★ |
| TF-FE-005 | Compléter l'i18n FR/EN (`constants_fr/en`) sur toutes les vues | 🟡 P2 | M | C15 | — |
| TF-FE-006 | En-têtes de sécurité front + CSP (via Next/Nginx), `npm audit` 0 vuln | 🟠 P1 | M | C16 | DT-019 |
| TF-FE-007 | Budget de performance : Lighthouse ≥ 90, analyse de bundle, lazy-loading, images optimisées | 🟡 P2 | M | C16 | ★ |
| TF-FE-008 | États d'erreur/chargement homogènes (error boundaries, skeletons) | 🟢 P3 | M | C13 | — |
| TF-FE-009 | Validation Zod systématique sur tous les formulaires | 🟡 P2 | M | C16 | — |
| TF-FE-010 | ★ Storybook de la UI library (`components/ui`) | 🟢 P3 | L | C13 | ★ |
| TF-FE-011 | Écoconception front : éco-index, sobriété requêtes/poids | 🟢 P3 | M | C16 | — |

## 3. Backend

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-BE-001 | Vrai streaming SSE de l'assistant (tokens Groq) | 🟡 P2 | M | C22 | PC-009 |
| TF-BE-002 | Cache des AI Insights (`ai_runs`/`insight_snapshots`) + garde quota/timeout Groq | 🟡 P2 | M | C22 | PC-007 |
| TF-BE-003 | Feature flags IA (`enabled`/`smartAssign`/`assistant`/`insights`) | 🟡 P2 | M | C22 | PC-014 |
| TF-BE-004 | Notification email + alerte équipe pour les inquiries Sales | 🟡 P2 | S | C22 | PC-008 |
| TF-BE-005 | Compléter les annotations OpenAPI + publier la doc API (Swagger) | 🟠 P1 | M | C24 | DT — |
| TF-BE-006 | Rate limiting / throttling sur endpoints sensibles (auth, IA) | 🟠 P1 | M | C21/C24 | ★ |
| TF-BE-007 | Journalisation structurée (corrélation, niveaux) + masquage données sensibles | 🟠 P1 | M | C21/C32 | — |
| TF-BE-008 | Audit requêtes JPA : index, détection N+1, pagination généralisée | 🟡 P2 | M | C9/C21 | ★ |
| TF-BE-009 | ★ Couche de cache (Redis) pour sessions/Groq/analytics | 🟢 P3 | L | C21 | ★ |
| TF-BE-010 | Décision `ai-service` Python : supprimer ou documenter en legacy | 🟢 P3 | S | C22 | PC-012 |
| TF-BE-011 | Validation/filtrage exhaustif des entrées (DTO `@Valid`) + chiffrement données sensibles | 🟠 P1 | M | C24 | — |
| TF-BE-012 | Écoconception back : sobriété requêtes, tailles de payload | 🟢 P3 | S | C22 | — |
| TF-MCP-03 | Cortex agentique : réflexe d'intégration. Pilier 1 (va chercher l'info via l'outil connecté au lieu de dire « pas d'accès ») ✅ ; Pilier 2 routage défaut TaskForce + propose les deux (prérequis : outils internes `create_issue`/`list_issues`) ; Pilier 3 « connecte X » (injection du catalogue) | 🟡 P2 | L | C22 | — |
| TF-MCP-04 | Import de projet externe (Linear → issues natives TaskForce) dans le wizard nouveau projet, via les outils MCP de lecture (`list_projects`/`list_issues`) + mapping statuts/labels. Plus tard : sync continu 2 sens | 🟢 P3 | L | C22 | — |

## 4. Landing page

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-LP-001 | SEO technique : `<title>`/meta, sitemap.xml, robots.txt, Open Graph, données structurées (JSON-LD) | 🟠 P1 | M | C20 | — |
| TF-LP-002 | Atteindre ≥ 70 % des critères SEO (audit Lighthouse SEO) | 🟠 P1 | M | C20 | — |
| TF-LP-003 | Outils de mesure d'audience (analytics respectueux RGPD) | 🟡 P2 | S | C20 | — |
| TF-LP-004 | Densité mots-clés + contenu (pricing, CTA, valeur) | 🟡 P2 | M | C20 | — |
| TF-LP-005 | Accessibilité + performance landing (Lighthouse a11y/perf ≥ 90) | 🟡 P2 | M | C20 | ★ |
| TF-LP-006 | i18n landing si cible bilingue | 🟢 P3 | M | C20 | — |

## 5. Infrastructure & DevOps

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-INFRA-001 | Choix d'hébergement cloud argumenté + **diagramme de déploiement** + estimation coûts/élasticité | 🟠 P1 | L | C29/E21 | — |
| TF-INFRA-002 | Nom de domaine + configuration DNS + certificats TLS (Let's Encrypt) | 🟠 P1 | M | C28/E23 | — |
| TF-INFRA-003 | Environnement de production durci (secrets manager, hôte **bastion**, isolation réseau) | 🟠 P1 | L | C30/E22 | — |
| TF-INFRA-004 | Pipeline CD : qualification → production (au-delà du CI actuel) | 🟠 P1 | L | C31/E24 | — |
| TF-INFRA-005 | Observabilité : dashboards SigNoz + sondes + alertes (état services & sécurité) | 🟡 P2 | M | C32/E26 | — |
| TF-INFRA-006 | Stratégie de sauvegarde/restauration validée (test de restore) | 🟠 P1 | M | C9/C32 | PS/PCA/PRA |
| TF-INFRA-007 | Corriger le chemin du healthcheck actuator (`/actuator/health`) | 🟢 P3 | S | C32 | PC-015 |
| TF-INFRA-008 | ★ Durcissement images Docker (non-root, distroless, SBOM, scan trivy bloquant en CI) | 🟡 P2 | M | C26 | ★ |
| TF-INFRA-009 | Runbooks ops (déploiement, incident, restore) — cf. `_templates/TPL_Runbook.md` | 🟡 P2 | M | C27/C32 | — |
| TF-INFRA-010 | ★ IaC (Terraform/Ansible) pour l'environnement cible | 🟢 P3 | XL | C30 | ★ |
| TF-INFRA-011 | **Corriger `docker-compose.prod.yml`** — des `` `n `` PowerShell **littéraux** (lignes ~65/114) cassent le YAML et attachent le volume d'import realm Keycloak au **mauvais service** (backend au lieu de keycloak). Découvert le 05/07. | 🟠 P1 | S | C30 | — |
| TF-BUILD-001 | **Build backend cassé par dérive d'image** — le tag mouvant `maven:3.9-eclipse-temurin-21` a tiré JDK 21.0.11 → NPE javac `SharedNameTable` avec Lombok au `testCompile`. **Contournement appliqué** (`-XDuseUnsharedTable=true` + fork dans le `pom`). À terme : **épingler** l'image Maven sur un digest sain. Découvert le 05/07. | 🟡 P2 | S | C26 | — |

## 6. Tests & qualité

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-TEST-001 | Couverture **front ≥ 50 %** (Vitest + RTL + MSW) + rapport publié | 🟠 P1 | L | C18 | PC-010 |
| TF-TEST-002 | Couverture **back ≥ 50 %** (JUnit/Mockito) + rapport JaCoCo — ✅ **02/07 : 86,1 % (668 tests), gate JaCoCo ≥ 0,84 bloquant** | ✅ done | L | C25 | PC-010 |
| TF-TEST-003 | Plan de tests documenté (front & back), cohérent avec les specs | 🟠 P1 | M | C18/C25 | — |
| TF-TEST-004 | Tests d'intégration back (**Postgres réel** pgvector + Flyway) — ✅ **02/07 socle `@DataJpaTest`** ; Keycloak/MinIO/Stripe → E2E | ✅ done | L | C25 | ★ |
| TF-TEST-005 | ★ E2E Playwright sur les parcours clés (auth, issue, smart-assign) | 🟡 P2 | L | C18 | DT-022 |
| TF-TEST-006 | ★ Tests de contrat API (front ↔ back) pour prévenir les régressions de routes | 🟡 P2 | M | C17/C24 | PC-001/002 |
| TF-TEST-007 | Tests de non-régression + gate de couverture en CI | 🟡 P2 | M | C19/C26 | — |
| TF-TEST-008 | Tests d'accessibilité (axe) et UX (utilisateurs en situation de handicap) | 🟢 P3 | M | C18 | — |
| TF-TEST-009 | **Tests de charge/performance** (k6/Gatling) sur endpoints critiques — vérifier les seuils PERF-01..05 du STB (actuellement validés en comportement, pas en latence) | 🟡 P2 | M | C25 | STB §1 |

## 7. Sécurité

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-SEC-001 | Revue OWASP Top 10 (injection, auth, accès, SSRF…) + checklist | 🟠 P1 | L | C21/C24 | ★ |
| TF-SEC-002 | Scan dépendances (front `npm audit`, back OWASP Dependency-Check) bloquant en CI | 🟠 P1 | M | C16/C22 | — |
| TF-SEC-003 | SAST en CI (`semgrep`) + remédiation des findings | 🟡 P2 | M | C19/C26 | — |
| TF-SEC-004 | Gestion des secrets (hors repo, vault/CI secrets, rotation) | 🟠 P1 | M | C21 | — |
| TF-SEC-005 | En-têtes HTTP de sécurité (HSTS, CSP, X-Frame-Options…) + SSL valide | 🟠 P1 | M | C16 | DT-019 |
| TF-SEC-006 | Contrôle d'accès : revue des `@PreAuthorize`/checks workspace/projet | 🟠 P1 | M | C21/C24 | — |
| TF-SEC-007 | ★ Modèle de menaces (threat model) + registre des risques — ✅ **05/07 : STRIDE documenté** (`07-securite/Threat_Model_STRIDE.md`, 6 catégories × flux réels + risques résiduels) | 🟢 P3 | M | C21 | ★ |
| TF-SEC-008 | Sécurité paiement : vérification signature webhook Stripe, PCI scope | 🟠 P1 | M | C23 | PC-005 |
| **TF-SEC-009** | ✅ **Résolu (05/07)** — émission des JWT migrée vers **Keycloak OIDC (RS256)** : `JwtService` custom supprimé, décodeur `NimbusJwtDecoder` sur JWK Keycloak + validation issuer, login/refresh/logout via `KeycloakAuthService` (ROPC + refresh natif + `users().logout()`). Auto-login post-inscription retiré (Keycloak exige le mot de passe) → redirection `/auth/login`. Table `refresh_tokens` conservée mais inutilisée. **Vérifié : 658 tests backend verts.** Doc auth à réviser : [[Auth_Autorisation]], [[Journal_Decisions_ADR]] (ADR-011). | 🟠 P1 | L | C21/C24 | PC-019 |
| TF-SEC-010 | **DAST ZAP baseline en CI** (bloquant sur alerte HIGH) — complète TF-SEC-002/003 (SAST/SCA déjà spécifiés en CI). Intègre `security-scan.ps1 -Dast` au pipeline avant release. | 🟡 P2 | M | C19/C21 | Threat_Model_STRIDE §4 |
| TF-SEC-011 | ✅ **Résolu (05/07)** — **rate limiting distribué** : `RateLimitFilter` accepte un `ProxyManager` Bucket4j/Lettuce (Redis) partagé entre instances ; fallback local si `ratelimit.distributed.enabled=false` (dev). Redis ajouté au compose prod + `render.yaml`. | 🟡 P2 | M | C30 | Threat_Model_STRIDE (D3) |

## 8. RGPD & légal

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-RGPD-001 | ✅ **Résolu (05/07)** — bannière `cookie-banner.tsx` présente + requalifiée en **notice d'information** (l'app n'utilise que des cookies strictement nécessaires → consentement non requis par la CNIL ; un faux « Refuser » sur des cookies d'auth serait trompeur). CTA d'acquittement « Got it », mention de l'absence de traceurs. | 🟡 P2 | M | C11/E9 | Politique_Confidentialite_CGU §5 |
| TF-RGPD-002 | ✅ **Politique de confidentialité** — **fait (05/07)** : `PrivacyPolicyPageNew.tsx` + `constants_en.ts` (privacy) | ✅ | — | C11/E9 | Politique_Confidentialite_CGU |
| TF-RGPD-003 | ✅ **Accès/export/suppression RGPD** — **fait** : `GdprService.exportMyData` + `deleteMyAccount` + `GdprController` (`/api/gdpr/*`) | ✅ | — | C11/E9 | Audit_RGPD_Conformite §2 |
| TF-RGPD-004 | Double opt-in sur les traitements collectant des données personnelles | 🟢 P3 | M | C11/E9 | — |
| TF-RGPD-005 | 🟡 **Partiel (05/07)** — sous-traitants **corrigés** dans `constants_en.ts`/`constants_fr.ts` (AWS/GA faux → Stripe + Groq, démontrables). Reste : page **Mentions légales** dédiée (LEN Art. 6). | 🟡 P2 | S | C11 | Politique_Confidentialite_CGU §4 |
| TF-RGPD-006 | ✅ **Registre des traitements + audit RGPD** — **fait (05/07)** : `Registre_Traitements_RGPD.md` (7 traitements Art. 30) + `Audit_RGPD_Conformite.md` (E9) | ✅ | — | C11/E9 | Registre_Traitements_RGPD |
| TF-RGPD-007 | ✅ **Résolu (05/07)** — `GdprService.deleteMyAccount` supprime l'identité Keycloak (appel `KeycloakService.deleteUser` **après commit**, tolérant à l'échec ; invalide aussi les sessions). Vérifié en intégration Postgres. | 🟡 P2 | S | C11 | Audit_RGPD_Conformite §2.2 |
| TF-RGPD-008 | **DPA formel Groq** — formaliser Data Processing Agreement avec Groq Inc. (USA) pour le contexte LLM Smart Assign | 🟡 P2 | S | C11 | Registre_Traitements_RGPD §T4 |
| TF-RGPD-009 | **Procédure notification violations** (Art. 33 RGPD) — délai 72h CNIL non documenté comme procédure opérationnelle | 🟡 P2 | S | C11 | Audit_RGPD_Conformite §7 |

## 9. Conventions & process

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-CONV-001 | Pre-commit hooks (husky + lint-staged) : ESLint/Prettier/format | 🟡 P2 | S | C19 | — |
| TF-CONV-002 | Linters/formatters back (Spotless/Checkstyle) en CI | 🟡 P2 | S | C26 | — |
| TF-CONV-003 | Checklist de code review + template de PR (déjà présent à valider) | 🟢 P3 | S | C5 | — |
| TF-CONV-004 | Conventions de code documentées (front & back) + ADR `ADR-0001` | 🟡 P2 | M | C5/C10 | — |
| TF-CONV-005 | ★ Conventional commits + changelog auto (release-please ou équivalent) | 🟢 P3 | M | C26 | — |

## 10. Documentation

| ID | Tâche | Prio | Effort | RNCP | Réf |
| -- | ----- | :--: | :----: | :--: | --- |
| TF-DOC-001 | Compléter le **mémoire** : rédiger chaque compétence des 4 blocs (preuves + captures) | 🟠 P1 | XL | C1–C32 | [Mémoire](../16-memoire-rncp/README.md) |
| TF-DOC-002 | Harmoniser le front-matter de toutes les notes sur le [standard](../04-engineering/Conventions_Documentation.md) | 🟡 P2 | M | C27 | — |
| TF-DOC-003 | Compléter la **doc utilisateur** (Manuel, Installation, FAQ, Release Notes) | 🟠 P1 | L | — | [Utilisateur](../15-utilisateur/Manuel_Utilisateur.md) |
| TF-DOC-004 | Dossier de conception : diagrammes de **cas d'usage**, **classes**, **MCD** (Excalidraw/PlantUML) | 🟠 P1 | L | C7/C8/E8 | — |
| TF-DOC-005 | Formaliser les **wireframes** (E7) à partir de `assets/maquettes/` | 🟡 P2 | M | C6/E7 | — |
| TF-DOC-006 | Méthodologie de **veille** technologique (E10) | 🟡 P2 | S | C12/E10 | — |
| TF-DOC-007 | Doc API publiée pour tiers + **changelog** structuré (E29) | 🟠 P1 | M | C27/C32 | [Release Notes](../15-utilisateur/Release_Notes.md) |
| TF-DOC-008 | ADRs des décisions clés (stack, multi-tenant, IA Groq, STOMP) | 🟡 P2 | M | C10 | — |
| TF-DOC-009 | Note de préconisations techniques (E3) + planification/budget (E2) | 🟡 P2 | M | C2/C3 | — |
| TF-DOC-010 | Note justifiant la méthode **agile** + trame de compte rendu (E5/E6) | 🟡 P2 | S | C4 | — |
| TF-DOC-011 | ✅ **Résolu (05/07)** — sweep doc auth HS512→OIDC : `Auth_Autorisation.md` (v1.1) + 17 fichiers alignés (PSSI, STRIDE, séquences UML, CdCT_v2, Dossier_Conception, Sécurité, Modules, Table_Reconciliation, STB, Registre/Audit RGPD, Politique_Tests, Matrice_Tracabilité, Cahier_Recettes, Plan_SSDLC, Stripe, FAQ, Release_Notes, Catalogue, Bloc1). Restent volontairement les mentions **historiques** (ADR-003/011, Note d'innovation, veille ANSSI). | 🟡 P2 | M | C27 | ADR-011 |

## 11. Synthèse de couverture RNCP

<p class="lead">
Le tableau ci-dessous relie chaque compétence à son chantier principal. La <a href="../16-memoire-rncp/README.md">matrice
du mémoire</a> reste la checklist « 100 % » faisant foi.
</p>

| Bloc | Compétences | Chantiers backlog dominants |
| ---- | ----------- | --------------------------- |
| 1 — Conception | C1–C12 | TF-DOC-004/005/006/009/010, TF-RGPD-* (C11) |
| 2 — Front-end | C13–C20 | TF-FE-*, TF-TEST-001, TF-LP-* (C20), TF-SEC-005 (C16) |
| 3 — Back-end | C21–C26 | TF-BE-*, TF-TEST-002, TF-SEC-*, TF-FIX-005 (C23) |
| 4 — Déploiement | C27–C32 | TF-INFRA-*, TF-DOC-007, TF-DOC-001 |

<blockquote class="important">
<strong>Ordre conseillé :</strong> P0 (TF-FIX-001→005) → couverture de tests (TF-TEST-001/002, exigence
≥50 % du référentiel) → sécurité & RGPD (P1) → déploiement/observabilité → finition pro (★). En parallèle,
rédiger le mémoire (TF-DOC-001) au fur et à mesure que chaque preuve est produite.
</blockquote>

---

> **Note Brain OS** — Registre vivant : mettre à jour le statut des tâches à chaque avancement. Relié à
> [Problèmes connus](../09-audits/Problemes_Connus.md) (PC-xxx) et à la [matrice du mémoire](../16-memoire-rncp/README.md).

**Dernière mise à jour :** 05/07/2026 (round de correctifs V1-hardening : TF-SEC-009/011, TF-RGPD-001/005/007, +TF-INFRA-011/TF-BUILD-001)  
**Version :** 1.1  
**Projet :** Taskforce — Metz Numeric School 2025-2026
