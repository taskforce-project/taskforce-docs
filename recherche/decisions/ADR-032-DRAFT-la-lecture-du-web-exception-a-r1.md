---
id: adr-032-la-lecture-du-web-exception-a-r1
title: "ADR-032 (brouillon) : la lecture du web, une exception à R1 gardée par le socle et par le dossier"
doc_type: adr
statut: proposed
version: 0.1
date: "06/12/2026"
auteur: Pierre MICHEL
review_cycle: annual
tags: [adr, architecture, regles, socle, web, sources, dossier, verification]
related:
  - "../Journal.md"
  - "../../v1/road_to_v2/Specification_V2_Harnais.md"
  - "../../v1/13-roadmap/Roadmap_Backlog.md"
  - "./ADR-025-DRAFT-un-seul-moteur-de-regles.md"
  - "./ADR-028-DRAFT-execution-isolee-par-defaut.md"
  - "./ADR-030-DRAFT-la-classe-d-une-ecriture-externe.md"
  - "../../v1/12-decisions/Journal_Decisions_ADR.md"
---

# ADR-032 (brouillon) : la lecture du web, une exception à R1 gardée par le socle et par le dossier

> **Brouillon, `DRAFT`, sans autorité avant sa promotion** ([Gabarits](../Gabarits.md) §6). La décision est celle de la
> Présidence du 01/12/2026 (« on doit assumer le travail des agents et le rendre auditable et justifiable, visualisable » ;
> « ok pour les deux, on garde ta reco sur le web ») ; sa mise en œuvre est l'étape 1 de la direction du 01/12, lancée le
> 06/12/2026. La forme ci-dessous, celle que le code tient, attend la relecture de la Présidence. Il entre dans
> [`v1/12-decisions/Journal_Decisions_ADR.md`](../../v1/12-decisions/Journal_Decisions_ADR.md) sous le n° 032 après sa
> ratification.

## Statut

Décidé le 01/12/2026 par la Présidence ; mis en œuvre à l'étape 1 (PR [#570](https://github.com/taskforce-project/taskforce-fullstack/pull/570) de `taskforce-fullstack`).
Relue par R159, ses correctifs faits ; le 23/12/2026, `dev` repris et la migration en V139 ; puis le second tour de R159
(B3, F9, F10) et la relecture R161 des écrans, leurs correctifs faits ; fusionnée dans `dev` le 23/12/2026. La PR de
suite [#595](https://github.com/taskforce-project/taskforce-fullstack/pull/595) porte les derniers constats des deux relectures : un nom de site montré lisible et refusé en mots qu'on
peut suivre, les phrases des règles sans référence interne, une tâche qu'un agent a écrite par TaskForce tenue pour un
contenu du dehors, un commentaire qu'un agent a écrit aussi (V140), par la mission qui le lit comme par Cortex.
`DRAFT`, pas promu.

## Contexte

- `[ÉTABLI]` R1 (séance n°1) : aucun agent ne décide seul d'une action irréversible, ni de ce qui est irréversible. R7'
  (séance n°2) : tout est tracé, seul l'irréversible attend. R157 : le socle juge après toutes les couches et ne fait que
  durcir. R158 : jamais les trois à la fois sans une personne (un contenu non fiable, des données de l'entreprise, une sortie).
- `[ÉTABLI]` Dans le code de `dev` (`fe99a8d6`, lu le 06/12/2026) : le socle (`RulesFloor.ONE_WAY`) classe `web.search` et
  `web.fetch` parmi les actions à sens unique ; la table par défaut les demande (`search-web`, `fetch-web`) ; aucune règle
  d'entreprise ne peut l'assouplir. Les faits du runner ne portent ni l'adresse ni la requête ; la chronologie les coupe à
  300 et 200 caractères ; le dossier ne garde rien de ce qui a été lu.
- `[ÉTABLI]` Une requête ou une adresse part de la machine et ne se reprend pas : c'est une sortie à sens unique. Le web
  permis par défaut est donc une exception à R1, que la Présidence a confirmée en connaissant ce lien (Journal, 01/12/2026).
- `[ÉTABLI]` Essai réel du 06/12/2026, Claude Code 2.1.312, derrière un mandataire qui note les hôtes, sans serveur MCP :
  une recherche (WebSearch) ne joint qu'`api.anthropic.com`, l'éditeur de l'agent, qui la fait chez lui (outil serveur,
  identifiant `srvtoolu_…`) ; aucun moteur de recherche n'est joint depuis le poste. Une page (WebFetch) part du poste vers
  l'hôte qu'elle nomme, requête comprise. Le texte que WebFetch rend commence par « Fetched <adresse> (HTTP 200 OK,
  text/html, 172 characters). » et marque le contenu comme non fiable.

## Décision

1. **La lecture du web est une lecture**, au socle 2. `web.search` et `web.fetch` quittent les actions à sens unique ; la
   table de TaskForce les permet (`search-web`, `fetch-web` : `allow`, classe `read`) ; le propriétaire de l'espace répond de
   la table, comme pour ses autres règles.
2. **Le socle ne donne l'exception qu'à ce qu'il voit.** Une recherche porte sa requête (`query`) ; une page, son adresse
   (`url`) et son hôte (`host`). Sans ces faits, ou au socle 1, une lecture du web reste une sortie à sens unique.
3. **Seulement l'internet public.** Une adresse locale n'est pas le web : `localhost`, une IPv4 ou une IPv6 de bouclage, de
   réseau privé, de lien local (l'adresse des métadonnées d'un nuage comprise), le réseau partagé (Tailscale compris), une
   IPv4 locale écrite en IPv6 (à la fin de l'adresse, par NAT64 ou par 6to4), un nom sans point, `.local`, `.internal`,
   `.home.arpa`, `.lan`, `.intranet`, `.corp`, `.localdomain`, `.home`, les noms réservés aux essais et aux exemples
   (`.test`, `.example`, `.invalid`), un service d'une grappe Kubernetes (`.svc`). Elle reste demandée. Un hôte se
   compare sans casse ni points finaux, au socle comme dans une règle (`host`) : `LOCALHOST.` est `localhost` (R159 : F1,
   M2, F4). Une commande (`curl`, `wget`) n'est pas une lecture du web : elle reste une action inconnue, donc demandée, et
   ce qu'elle rapporte est un contenu du dehors (#616).
4. **R1 reste entier pour tout le reste** : les écritures, les poussées, les pull requests vers un dépôt public, les fusions,
   les écritures dans un outil de l'entreprise (`mcp.write`).
5. **Le socle porte un numéro.** Le paquet de règles dit le socle pour lequel il est émis (`floor: 2`) ; le moteur juge avec
   celui-là ; un paquet sans numéro se juge avec le socle 1 ; un moteur refuse un paquet d'un socle plus récent que le sien.
   Le dossier d'une mission jugée au socle 2 s'exporte au format `taskforce-evidence/2`.
6. **Une personne reprend la main par une règle de sa couche** : interdire le web, demander à chaque fois (une règle de
   couche lie : sa demande vient à chaque fois, jamais « pour la mission »), s'en tenir aux sources fournies
   (`source: found` refusé), écarter un site (`host`).
7. **Le dossier garde chaque lecture** : l'adresse ou la requête entière, l'empreinte de ce que l'agent a reçu, la taille,
   le statut et le type que l'outil en dit, le moment, et si l'adresse a été fournie par une personne ou trouvée par
   l'agent. La page de vérification le montre dans « What the agent read ».

## Les deux protections, appliquées à une lecture du web

**Aucun secret ne sort (`floor-no-secret`).**

- Ce qui est lu : tout ce que l'appel envoie (pour une page, l'adresse et la consigne de lecture ; pour une recherche, la
  requête et les listes de domaines), tel quel, ses échappements `%XX` dépliés, et tel qu'il part : le standard des URL,
  que suivent les clients HTTP, ôte d'une adresse ses tabulations et ses retours à la ligne avant de l'envoyer (R159, B1).
- Les formats : ceux de `SecretScan`, les jetons de TaskForce, GitHub, GitLab, Slack, des fournisseurs de modèles, Stripe,
  AWS, Google, npm, Hugging Face, Linear et Notion, une clé privée, un JWT.
- L'effet : un refus, avant que rien ne parte, quels que soient l'auteur et les règles.
- Au dossier non plus : la valeur qui porte le secret est retenue avant que la porte ne juge, le texte de la chronologie
  aussi, et ni l'empreinte de l'entrée ni celle d'une écriture ne sont gardées ; le résumé de l'agent et la sortie de ses
  tests sont masqués secret par secret (PR #565, avant l'étape 1).
- `[LIMITE]` Un secret encodé autrement (base64, coupé en morceaux) ou sans forme connue (un mot de passe) n'est pas vu.
  Restent : l'agent n'a pas les secrets de l'espace (invariant 6), la protection suivante, et l'adresse entière au dossier.

**Jamais les trois à la fois (`floor-three-at-once`, R158).**

- Le contenu non fiable : toute recherche ou page déjà partie dans la mission, fournie ou trouvée (une source fournie peut
  porter un texte piégé : les commentaires d'une issue publique). Cela ne s'efface pas. Une tâche importée d'un outil de
  l'entreprise en est un dès le départ : la mission commence `untrusted`, et les adresses de son titre et de sa
  description ne sont pas des sources ; les commentaires d'une reprise, écrits dans TaskForce, en donnent (R159, B2).
  Une tâche dont un agent a écrit le texte ou un commentaire par TaskForce aussi, et pour de bon (voir plus bas).
  « Cela ne s'efface pas » vaut aussi d'une mission à sa reprise : une reprise qui continue la conversation de la mission
  d'avant, ou dont la chaîne a lu le web, commence `untrusted` ; le serveur le dit au début de son dossier
  (`mission.started.outside`), et le vérificateur y cherche `untrusted` dès ce début (R159, second tour, B3) ; une raison
  qu'il ne connaît pas y compte aussi, et se montre telle qu'elle est écrite.
- Les données de l'entreprise : un dépôt privé ou de visibilité inconnue, ou une tâche sans dépôt ; en pratique toute
  mission (R33).
- La sortie, pour une lecture du web : une page dont l'adresse n'est pas une source fournie, puisque l'agent en compose
  l'adresse et qu'elle part vers l'hôte qu'elle nomme. Une source fournie ne l'est pas : une adresse de la tâche lue à
  l'identique, même finie par `/`, ne porte que ce qu'une personne a écrit (R159, F3) ; une source de l'espace, donnée par
  qui peut changer les règles, couvre les pages sous elle, de même origine, seulement quand son adresse, telle que donnée
  et avant sa requête, finit par `/` ; toute autre adresse n'est que cette page (R159, M1). Le serveur la garde sous sa
  forme usuelle (le schéma et l'hôte en minuscules, l'hôte sous sa forme ASCII, celle du standard des URL, sans port
  par défaut ni fragment, son chemin tel que donné) et ne prend une adresse qu'une fois, avec ou sans son `/` final
  (R159, F7) ; un nom de site qu'un navigateur et une autre lecture des noms de domaine enverraient vers deux sites se
  refuse (R161, F3). Une recherche ne l'est pas non plus : sa requête
  ne va qu'au
  service de recherche de l'éditeur de l'agent, que l'auteur d'une page piégée ne lit pas (essai du 06/12/2026). Un outil
  qui enverrait une requête à une adresse choisie par l'agent serait un `web.fetch`.
- L'effet : un « ask » du socle, qui lie : demandé à chaque fois, jamais « pour la mission ». La personne voit l'adresse
  entière, jamais repliée, où que la demande se montre (R159, M3) ; refusée, elle ne part pas, et le dossier la garde.
- Ce qui ne change pas : après une lecture du web, la poussée, la pull request et les changements dans TaskForce demandent
  comme avant (R158) ; la Présidence a gardé R158 tel quel le 06/12/2026, les demandes se comptent depuis les dossiers du
  pilote.
- `[LIMITE]` Le dépôt n'est pas « de dehors » pour le socle : un fichier piégé du dépôt peut obtenir la première lecture
  sans personne. Accepté pour l'étape 1 ; le dossier la garde entière. À revoir avec l'isolement (S3, ADR-028).
- `[LIMITE]` Un site donné dans les sources de l'espace qui republie ce qu'on lui envoie, ou qui renvoie vers un autre
  hôte, est un chemin de sortie : une personne l'a choisi, et une redirection vers un autre hôte n'est pas suivie seule par
  Claude Code (elle redevient une page trouvée).
- `[LIMITE]` Un nom public qui pointe vers le réseau local n'est pas vu comme local : le socle ne résout pas les noms.

**Rien ne sort sans être gardé entier.** Une adresse ou une requête plus longue que ce que le dossier garde d'un fait
(4 000 caractères) est refusée par le runner sans rien demander (`cap:fact-length`, une décision que les vérificateurs
connaissent déjà) : une adresse de cette taille sert à emporter des données, pas à lire une page.

**Un nom de site se montre lisible, et se refuse en mots qu'on peut suivre** (R161, après la fusion de #570). Le serveur
garde et compare toujours la forme ASCII d'un nom de site. L'écran des sources montre le nom lisible, puis cette forme en
gris quand elles diffèrent, ses lettres trompeuses marquées comme sur la carte d'une demande ; la page de vérification
les marque de même dans ce que l'agent a lu, avec la même fonction (R161, F2 de #595), et montre aussi la forme ASCII
d'une adresse de la tâche dont le nom n'est pas en ASCII. Un nom qui mêle des alphabets, ou qui tient un caractère qui
ne se voit pas, reçoit un avertissement à l'ajout, sans refus (F4). Un nom écrit dans un seul alphabet se juge avec deux
listes, comme dans Chromium (R159, M1 de #598) : un mot dont toutes les lettres sont aussi nettes que leur latine
(« apple » écrit en cyrillique) est signalé partout ; un mot dont toutes les lettres sont dans la liste plus large de
Chromium (`kWholeScriptConfusables` : cyrillique, grec, arménien) l'est aussi, sauf sous un domaine où son écriture est
chez elle (`.ru`, `.bg`, `.ua`, `.rs`, `.gr`, `.am`..., ou un domaine écrit dans cette écriture). Le mot se juge
sans ses signes de la liste fermée (plus bas) ni ceux posés à ses bords : ils ne changent jamais le verdict, et se
marquent avec lui (R159 de #603). Un vrai nom russe,
bulgare ou grec sous son domaine n'est donc pas plus signalé qu'avant (R161, M1 du second tour de #595). Un mot
cherché ne prend que la liste stricte, puisque ce n'est pas une adresse où l'on se fait tromper, sauf s'il a la forme
d'un nom de site : `site:` puis un nom, ou un mot qui a un point entre deux lettres ou chiffres, une fois ôté ce qui
l'entoure (parenthèses, guillemets droits, courbes ou chevrons, ponctuation, points de suspension, un « 's » final). Il
se juge alors avec son domaine, quel qu'il soit (décisions du 23/12 et du 27/12/2026 sur #598). Dans une recherche, un
mot d'une seule lettre ne se juge pas comme un sosie : c'est un mot de sa langue (les prépositions russes et bulgares,
la conjonction ukrainienne, l'article grec) ; un caractère qui ne se voit pas s'y marque toujours (R159, F1 du second
tour de #598). Il se juge pourtant dans un nom de site dont le domaine s'écrit en ASCII : `x.com` écrit avec un x
cyrillique se lit comme le site latin, quand une abréviation cyrillique à points garde l'exemption (N2 du même tour). Un nom se coupe sur les points que lit un navigateur (UTS #46 : le point, le point idéographique, le point
pleine chasse et le point idéographique demi-chasse), pour ses étiquettes comme pour son domaine ; sur le web, les trois
derniers se marquent par leur code, puisque rien ne les distingue d'un point à la lecture (N1), sauf entre deux caractères
chinois ou japonais hors d'une adresse écrite avec son schéma : c'est le point ordinaire de ces langues, celui d'une vraie
recherche. Le contrôle `xn--` de l'app coupe le nom de même, pour refuser avant l'envoi avec le bon message ; le serveur,
lui, convertit le nom par `IDN.toASCII`, qui lit déjà ces points comme des points. Une étiquette dont les écritures ne
vont pas ensemble se marque, chacune de ses lettres qui ne compte pas pour le latin, avec la règle de la liste des
sources, écrite une fois (`mixesScripts`, UTS #39 « highly restrictive ») : une seule écriture, ou le latin avec le
japonais (kanji, hiragana, katakana), le chinois avec le bopomofo, le coréen avec les hanja (R159 de #602). Un signe
commun à quelques écritures ne compte pour l'une d'elles que s'il est sur une liste fermée, et seulement dans une
étiquette qui a une lettre de cette écriture : le trait d'allongement des kana et sa forme demi-chasse, les signes sonores
demi-chasse des kana, le tatweel de l'arabe et du syriaque, les tons du bopomofo. Tout autre signe compte pour une
écriture de plus ; l'apostrophe de modification (U+02BC), que Chromium refuse dans un nom, n'est pas sur la liste.
L'étiquette se juge telle qu'elle est écrite et telle que l'URL standard la lit : une écriture du nom n'échappe jamais au
jugement du nom que lit le navigateur (R159 de #603). Dans une adresse écrite avec son
schéma, l'étiquette se juge entière ; un nom écrit seul et un mot d'une recherche se jugent mot par mot, entre leurs traits
d'union et leurs soulignés : l'app ne distingue pas une recherche d'un seul mot d'un nom, et un nom de fichier ou de marque
y joint souvent deux écritures. Cela vaut dans la liste, sur la page de vérification, dans
son export et sur la carte d'une demande. Une commande garde toutes ses marques. Un refus dit sa vraie raison et une action qui marche à coup sûr, sans compter sur la barre d'adresse
du navigateur (M2) : il nomme la lettre que deux lectures des noms de domaine ne lisent pas pareil, ou dit qu'un
caractère invisible s'y trouve et après quoi, puis dit d'écrire « ss » (ou « σ ») si c'est ce site-là, d'ôter le
caractère invisible, ou d'écrire le nom en ASCII, la forme `xn--` que lisent les navigateurs ; l'app donne alors cette
forme sous le champ, avec un bouton « Use this address » qui la met dans le champ, à la souris comme au clavier (le
serveur marque ce refus du code `SITE_NAME_READ_OTHERWISE` ; F2 du second tour). Un refus du serveur
reste sous le champ, comme ceux que l'app voit elle-même, et le refus comme l'avertissement restent en vue quand on
arrive au champ (F3). Un nom que le serveur ne sait pas lire tel qu'il est écrit, un caractère qu'une adresse du web ne
tient pas tel quel (une espace, `|`, `{`, `}`, `"`), nommé, un port au-dessus de 65535, et une étiquette `xn--`
qui ne se décode pas en un nom que le web lit (le décodage doit revenir à l'identique, R159 de #595) ont chacun leur
raison, au serveur comme dans l'app. L'app juge une étiquette `xn--` comme le serveur, sans s'appuyer sur ce que lit le
navigateur, qui en accepte que le serveur refuse : un tel nom reçoit un seul message, le refus, avant tout envoi (F1 du
second tour). Un caractère qu'une lecture des noms ôte au milieu d'un nom et que le navigateur
garde compte parmi les invisibles : comparés sur tout Unicode, chaque caractère seul, en tête, au milieu et en fin
d'étiquette, le serveur et l'URL standard ne lisent plus aucun nom en deux sites (R159 de #595).

**Ce qu'un agent a écrit par TaskForce est un contenu du dehors** (V140). Un agent écrit le texte d'une tâche,
son titre ou sa description, par le serveur MCP de TaskForce ou par la session déléguée d'une mission. La tâche le garde
(`issues.written_by_agent`), même quand un membre la change ensuite : comme une tâche importée, sa mission commence
`untrusted`, et les adresses de son titre et de sa description ne sont pas des sources. Le serveur le dit à la
réclamation (`writtenByAgent`) et avec la demande, au début du dossier (`mission.started.request.writtenByAgent`), d'où
le vérificateur cherche `untrusted`. Un commentaire qu'un agent écrit garde la même marque
(`issue_comments.written_by_agent`), même quand son auteur le change ensuite : la mission lit le fil de sa tâche avec
elle (son brief lui fait lire la tâche par `get_issue`, qui rend les commentaires), donc une tâche qui en tient un la fait
commencer `untrusted` aussi (`commentByAgent`, à la réclamation et avec la demande). L'agent à l'essai, qui rend sa
réponse en commentaire, marque le sien, mais ne compte pas les siens pour lui-même : chacun n'a pu partir que d'un run
sans contenu du dehors. Il les reconnaît à ce que la base dit de leur auteur (écrit par un agent, sous le nom que le
serveur lui donne, jamais modifié depuis : un commentaire qu'une personne modifie compte donc de nouveau, F7 du second
tour), jamais à leur texte ; ceux des autres agents comptent, et les siens comptent
pour toute autre mission (R159, M2 de #598). Sur une tâche importée, écrite ou commentée par un agent, il juge ce commentaire
avec ce contenu du dehors et les données de l'entreprise qu'il lit : le socle demande, et comme l'essai ne sait pas
encore attendre une réponse, il s'arrête sans rien poster et dit pourquoi, dans les mots de la demande d'une mission. Sa
décision garde ses faits au dossier, `untrusted` compris, et se rejuge à l'identique. Il ne lit pas le titre d'une
autre issue du projet importée ou écrite par un agent : son commentaire n'en a pas besoin, et une seule issue venue du
dehors l'empêcherait sinon de répondre dans tout le projet ; les issues ordinaires prennent sa place, et son brief dit
seulement que la liste n'est pas complète. Cortex compte l'un et l'autre comme une issue importée : une issue dont un agent
a écrit le texte, sous ses yeux (à l'écran, jointe, lue pour une réponse, sur le tableau d'un projet en vue) ou rendue par
`list_issues` ; une issue lue pour une réponse, dont il lit le fil, qui tient le commentaire d'un agent. Son dossier nomme
la vraie origine (`writtenByAgent`, `commentByAgent`, à côté d'`imported`) ; seul le serveur lit ces clés, au début de
la réponse, et un dossier d'avant qui dit `imported` se lit comme avant. Ce que `get_mission` redit de ce que l'agent
d'une mission a écrit (ce qu'il demande, le message de son échec) est aussi un contenu du dehors pour Cortex, comme le
titre d'une issue importée ou écrite par un agent que la phrase d'un geste redit (`update_issue`, `add_comment`,
`delegate_issue`, `delete_issue`, `get_mission`) ; un échec la nomme par sa clé seule. Les choix d'une question « quelle
issue ? » redisent des titres aussi, de chaque projet que la personne voit quand aucun tableau n'est à l'écran : ceux
d'une issue importée ou écrite par un agent comptent de même, et le dossier le dit avec la question (R159, F1 de #598).
Un dossier de Cortex ne s'exporte pas et n'a pas
de page de vérification. Cortex dans la conversation, la spécification ou l'analyse qu'une personne demande puis
accepte, et un texte qu'une personne recopie écrivent pour elle. Les outils du serveur MCP :

| Outils | Ce qu'ils écrivent | Leur traitement |
| --- | --- | --- |
| `create_issue` ; `update_issue` qui change le titre ou la description | le texte d'une tâche | la tâche est écrite par un agent, pour de bon |
| `update_issue` pour un autre champ, `check_checklist_item`, `delegate_issue`, `delete_issue` | aucun texte de tâche | rien ne change |
| `add_comment` | un commentaire | écrit par un agent, pour de bon : une mission de la tâche commence `untrusted`, et Cortex qui lit la tâche compte le commentaire comme un contenu du dehors ; jamais une source : seuls les commentaires d'une reprise en donnent, ceux que la personne écrit en demandant des changements, ce qu'aucun outil du serveur MCP ne fait |
| `create_project` | le nom et la description d'un projet | jamais une source |
| `ask_cortex` | ce que Cortex fait pendant l'appel | écrit par un agent ; une action que Cortex propose et qu'une personne accorde ensuite est écrite par elle |
| `list_projects`, `list_issues`, `get_issue`, `list_issue_statuses`, `list_my_issues`, `workspace_kpis`, `brain_search`, `get_mission`, `smart_assign` | rien | rien ne change |

Aucun outil du serveur MCP n'écrit de note du Brain OS.

**Chaque texte qu'un agent peut lire par TaskForce dit son niveau, et chaque lecture le porte** (V142). Un seul niveau,
du moins sûr au plus sûr : `TEXT` (un agent l'a écrit, un import l'a apporté, ou un modèle l'a rédigé depuis un tel
texte), `TITLES` (rédigé depuis des titres ou des noms seuls, dont l'un était marqué), `PEOPLE` (des personnes l'ont
écrit) ; le pire l'emporte. Il couvre la tâche, ses commentaires, les lignes de sa liste à cocher, les notes, les
projets, et ce que Cortex écrit. Seul le serveur le pose, et il ne descend jamais seul : une personne qui modifie le
texte d'un agent garde sa marque, une approbation ne l'efface pas, et deux brouillons en parallèle gardent le pire. Le
run qui a écrit un texte se garde à côté, posé seulement si le texte n'avait aucune marque d'agent ou portait déjà ce
run : sa mission ne compte pas ce qu'elle seule a écrit, toute autre le compte. Un texte lu en entier qu'un agent a écrit
ou qui a été importé met la mission en `untrusted` ; un titre ou un nom seul donne l'état léger, qui demande avant de
lire une page qu'aucune personne n'a donnée et avant un geste qui peut envoyer des données à une adresse que la mission
compose. Dans le doute, `untrusted` entier, et une note dont on ne sait pas qu'elle ne cite que des titres compte comme
un texte entier. Chaque réponse du serveur MCP le dit (`outside`, au premier niveau de son texte JSON : la clé de chaque
texte, d'où il vient, rendu en entier ou par son titre), et chaque outil est classé selon ce qu'il rend : un outil non
classé rend du dehors, comme une réponse d'une autre forme que celle de son outil. `list_issues` et `list_my_issues` ne
rendent que les titres. Une issue rend aussi le nom de son projet, ceux que son projet donne (son statut, ses
étiquettes) et le titre de son parent : chacun compte en titre quand il vient du dehors, dans une liste comme dans
`list_issue_statuses`. Un titre ou un nom du dehors lu seul (une liste, une note vue par son titre, le nom d'un
projet, le titre d'un parent, le projet dans le brief, que la réclamation marque) est coupé à 120 caractères ; un titre
de personnes et celui de l'issue de la mission restent entiers. `brain_search` montre une note du
dehors à sa place dans le classement, par son titre, son type et sa date, avec une phrase qui dit pourquoi son texte
n'est pas montré et comment l'ouvrir (`open`) ; vue ainsi, elle compte en titre, ouverte, en texte entier. La spec de
l'issue de la mission reste entière, à son niveau : c'est son sujet. La même règle vaut pour tout client MCP, jeton
personnel compris. Le dossier de la mission garde chaque lecture, une ligne par outil (`delivery_run_reads`). Cortex,
dans l'app, compte les lignes de liste à cocher, les notes et les projets qu'il lit, et garde ses extraits de notes :
une personne est devant, et ce qu'il écrit prend le niveau de ce que sa conversation a lu, l'historique compris, par un
seul point de passage, là où ses outils s'exécutent. L'agent à l'essai compte sa liste à cocher et sa propre spec, et ne
voit les autres notes du dehors que par leur titre. Défaire une note que Cortex a créée la retrouve par l'id et
l'identifiant que l'outil a gardés avec son résultat, et refuse quand ils manquent ou nomment une autre note.

**Le runner lit ce que le serveur MCP rend du dehors** (B2b). Le hook `PostToolUse` lit `outside` dans la réponse avant
que l'agent la reçoive : un texte entier met la mission en `untrusted`, des titres ou des noms seuls dans l'état léger.
Un résultat que l'agent reçoit sans que le hook l'ait lu (un hook qui a échoué ou expiré) compte comme un texte entier ;
un appel parti ne compte qu'une fois rendu à l'agent, et quand la sortie de Claude Code ne rattrape pas en 2 s, un
appel encore non lu compte comme du dehors. Le dossier dit au début si le nom du projet vient du dehors
(`projectNameMarked`) et garde à la fin ce que la mission a lu par TaskForce, chaque texte lu en entier ou vu par son
titre (la note `reads`). Le vérificateur veut `titles` ou `untrusted` dans chaque action d'une mission partie dans
l'état léger, dit en une ligne qu'un serveur du second format n'a pas dit d'où venaient les textes, et liste la note
du serveur ; la page de vérification de l'app et `/proof` le disent avec leurs mots.

**Un fichier de projet ou d'espace vient du dehors, sauf si la personne dit qu'il vient de son propre TaskForce.**
L'import prend sa réponse, sans rien coché d'avance (`from=mine`, ou `from=someone-else`, le défaut). D'une autre
personne, quoi que dise le fichier : chaque issue est marquée importée, et le projet, ses lignes de liste à cocher, les
specs et les notes de l'espace comptent en texte entier. Le sien : les niveaux du fichier sont gardés, un niveau absent
ou illisible compte en texte entier, et une note ne descend jamais sous ce que dit son contenu. Les ids de run ne
voyagent jamais. La réponse se garde avec l'import (qui, quand, laquelle), et seule une personne peut répondre « le
mien » : ni un agent, ni la session d'une mission, ni un outil MCP. Un fichier est la seule voie d'un TaskForce à un
autre : le déplacement direct entre la webapp et l'app est retiré. L'écran d'import pose la question, et dit ce qu'elle
change : les agents demanderont plus souvent l'accord de la personne sur ce projet.

La demande du socle qu'un contenu du dehors déclenche dès le début d'une mission (jamais les trois à la fois) dit d'où il
vient : la tâche importée de tel outil, son texte ou l'un de ses commentaires écrit par un agent par TaskForce (R161, F1
de #595). La page de vérification d'une tâche qu'un agent a écrite le dit en une ligne, qui a écrit quoi (M1), et l'écran
des sources dit qu'une tâche importée ou écrite par un agent n'en donne pas (F6). La carte d'une action que Cortex
propose dit pourquoi elle attend, sous ce qu'elle fera : la raison de la règle, et pour la demande du socle, d'où vient
le contenu du dehors (une issue importée, écrite ou commentée par un agent, ce que l'agent d'une mission a écrit, ce
qu'un outil connecté a rendu). Le texte que lit son modèle la porte aussi, pour que sa réponse puisse la redire (R161,
M2 du second tour de #595). Pour le socle, la raison dit en mots simples ce que Cortex a lu et ce qu'il faut vérifier,
avec les issues nommées par leur clé seule, trois au plus (« Cortex read text an agent wrote (WEB-2). Text like this can
carry instructions meant for an AI, so check this action before you approve it. ») ; une clé d'une autre forme que
celle d'un projet n'est pas montrée, et le nom d'un projet jamais. La demande d'une mission et le message de l'agent à
l'essai prennent les mêmes mots. La carte du brouillon d'issue montre aussi la raison, et la conversation défile pour
que les boutons d'une carte qui arrive soient en vue (R161, sur #598).

**Une livraison, un accord** (V143). Quand la poussée d'une mission se demande et qu'une pull request la suivra, la
personne accorde en une fois la poussée et la pull request telle qu'elle partira : la carte montre son titre et son
corps en entier, les caractères qui ne se voient pas marqués par leur code, puis ce que le runner déclare (le commit, la
base, le dépôt et sa visibilité), et offre « Push and open the pull request », « Push only » ou « Don't push ». Le
serveur garde la pull request montrée et son empreinte, qu'il calcule sur ce qu'il garde ; le dossier en garde le titre
et le corps à côté de la chaîne. La demande de la pull request cite cet accord, et le serveur la passe sans carte quand
l'accord est de ce run, que la mission tourne, qu'il accorde la poussée et la pull request et n'a encore rien couvert,
que les faits sont ceux de la poussée à l'action près, à la visibilité que la personne a vue, privée ou publique, sur le
dépôt du projet, que l'empreinte est la même et que les règles ne demandent que la personne qui a délégué ; sinon, elle
se demande comme une autre, et le dossier dit pourquoi. Une poussée que d'autres personnes accordent ne couvre rien, ni
une poussée à une visibilité inconnue, ni une poussée dont les règles refusent la pull request : la carte ne propose
alors pas « Push and open », et le runner fait le même calcul avant de la composer. Sur un dépôt public, la carte dit à
côté des boutons que tout le monde lira la pull request, avec le résumé de l'agent et la sortie des tests. Le runner
pousse le commit que la carte a montré, ne pousse que vers le dépôt de la pull request, relit la visibilité juste avant
de l'ouvrir (changée, la pull request se redemande), relit le commit que le dépôt a pour la branche avant de l'ouvrir, et relit sa tête après : si ce n'est pas le commit
poussé, il ne la ferme jamais, le dit tout de suite avec le lien, et le dossier le garde. Le texte qui part sur GitHub
est inerte : ni balise, ni image qui se charge, ni lien dont la cible se cache sous un libellé, ni mention, ni
référence, ni caractère qui ne se voit pas ou retourne le sens de la ligne ; le titre et les messages des commits
cassent d'un espace les références qu'une fusion lirait et les mentions, et une ligne `Co-authored-by:` que l'agent écrit
tombe. La carte montre aussi les commits de la pull request, du plus ancien au plus récent, chacun son message entier
sous les règles de la description : ce sont des textes du modèle, que la pull request montre (100 commits et 60 000
caractères en tout au plus ; au-delà, ou quand le runner ne les dit pas, la poussée se demande seule). L'empreinte les
couvre, et d'autres commits se demandent. Le dossier garde leurs SHA, et leurs messages en un seul texte à côté de la
chaîne, pour que deux commits au même message gardent chacun le leur. Ce qu'une personne a accordé vieillit : l'accord
ne couvre la pull request que pendant 15 minutes après sa décision ; au-delà, elle se demande avec sa carte. Le
vérificateur juge les mêmes règles, avec une minute de marge entre l'heure où le serveur juge et celles de la chaîne.

**La carte dit ce qui part, et pourquoi elle se redemande** (V145). En tête, une ligne dit ce qui part : les commits, les
fichiers que la pull request changera, comptés comme GitHub les comptera (depuis l'ancêtre commun avec la base), la
branche, la base, le dépôt et sa visibilité. L'empreinte de l'accord couvre ce nombre de fichiers ; le dossier le garde, et le vérificateur le compare
(#616 ; un dossier qui ne le porte pas reste bon). Le runner lit la base
et la branche sur le dépôt que la carte nomme : `origin` lit et pousse sur un seul dépôt GitHub, chacune de ses adresses
comprise, ou rien ne part ; il lit la base, pousse et relit la branche à l'adresse même où `origin` pousse, vérifiée
une fois, et les commits se rendent inertes et se comptent sur la base que la carte lit (#616). La branche ne part que si
aucun réglage de git n'envoie l'adresse vérifiée ailleurs : lu avant la carte, puis de nouveau juste avant la poussée,
la relecture de la branche et l'ouverture de la pull request (#616). Les réglages de git du dépôt se relèvent à la
préparation, avant l'agent, et se comparent entrée par entrée aux mêmes moments : changés, rien ne part, et le travail
reste commité dans le dossier de la mission ; seuls quelques réglages que git ou une autre mission du même clone écrivent
d'eux-mêmes ne comptent pas. Les fichiers LFS partent à l'adresse vérifiée de la branche, et seulement si aucun réglage
ne donne à Git LFS une autre adresse. Un
agent ne change pas les réglages de git : `git config` est refusé sans rien demander (`cap:git-settings`, une décision
du runner que les vérificateurs connaissent) (#616). La visibilité se relit entre l'accord et la poussée : changée, rien ne part, et la carte se
redemande en disant ce que la personne, ou les règles, avaient permis. Une pull request accordée avec sa poussée qui se
redemande dit pourquoi, en une phrase, avec l'heure de l'accord : plus de 15 minutes, une autre pull request que celle
que la personne a lue, la visibilité changée, des règles qui demandent plus, un accord déjà servi. Le serveur garde la
raison et l'accord visé (`not_covered`, `not_covered_by`). Une pull request qui se demande seule montre son titre et son
corps, et s'ouvre avec eux ; elle se relit à la visibilité du moment juste avant de s'ouvrir, et se redemande si elle a
changé (#616). Une poussée dont les commits ne tiennent pas sur la carte dit combien partent, et que la pull
request se demandera après (`unshown_commits`) ; la carte de cette pull request le redit (#616).

**Ce que la personne voit** (B2b, la mesure). Le moteur, les faits et l'accord du code, rejoués sur les 18 missions du
seed (WEB-3 a trois lignes à cocher), hooks dans l'ordre de Claude Code : cartes par mission, dépôt public / privé /
sans dépôt, avant que le runner lise les réponses du serveur MCP (B2a) puis avec (B2b). Une mission ordinaire est
écrite par des personnes, et aucune réponse ne porte `outside`.

| Mission | Façon de travailler | B2a | B2b |
| --- | --- | --- | --- |
| Ordinaire | le brief, trois lectures dans un message, un appel qui échoue | 1 / 0 / 0 | 1 / 0 / 0 |
| Ordinaire | une recherche du web, puis une page | 1 / 2 / 1 | 1 / 2 / 1 |
| Ordinaire | une page que l'agent compose, sans recherche | 1 / 1 / 0 | 1 / 1 / 0 |
| Ordinaire | un hook perdu, puis une page | 1 / 1 / 0 | 1 / 2 / 1 (voulu) |
| Ordinaire | une page lue dans le même message qu'une lecture | 1 / 1 / 0 | 1 / 1 / 0 |
| Nom de projet du dehors (état léger) | le brief, les lectures, un appel qui échoue, le web après les lectures | comme l'ordinaire | comme l'ordinaire |
| Nom de projet du dehors (état léger) | une page que personne n'a donnée (composée, après un hook perdu, ou avec une lecture) | 1 / 1 / 0 | 1 / 2 / 1 (voulu) |
| Stricte (issue importée) | toutes | 1 / 1 / 0 sans le web, 1 / 2 / 1 avec une page | inchangé |

Une tâche écrite par la personne qui dit de lire un ticket sur le dépôt GitHub public du projet : une carte du début à
la pull request (la poussée et la pull request ensemble), que l'agent lise la page du ticket, que son adresse soit
écrite dans la tâche ou qu'il la compose ; la mission est marquée dès la page lue. `gh issue view` est refusé par la
règle par défaut (`no-agent-gh`) : rien n'est lu par là ; un espace qui le permet marque la mission dès que son
résultat arrive (#616). « Une seule demande » se dit de la livraison, pas de toute la
mission : une page que personne n'a donnée, après un contenu du dehors, se demande encore.

**Un outil que TaskForce ne sait pas rester dans la copie en sort, et ce qu'il rapporte est un contenu du dehors**
(#616). Une seule liste, pour la porte du runner et le vérificateur (`STAYS_IN_COPY`, `verifier/commands.ts`), dit les
outils qui restent dans la copie de l'agent, chacun à sa condition : les outils de fichiers quand leurs faits sont
bornés dans la copie ; les commandes, morceau par morceau ; la tenue de la session sur ce poste ; ce que rend une tâche
en arrière-plan, dont le lancement a été jugé ; un sous-agent sans isolation, dont chaque action passe par la porte ; le
web et TaskForce, par leur propre chemin. Tout autre outil sort. Une commande sort quand elle lance un programme connu
pour sortir, quand la règle qui juge l'un de ses morceaux ne la classe ni en lecture ni en écriture dans la copie, ou
quand aucune règle ne la classe ; une commande qui reste dans la copie (git local, lectures, écriture dans la copie) ne
marque rien. Ce qu'une action sortie rapporte met la mission en `untrusted` dès que l'agent reçoit son résultat, réussie
ou non, qu'une règle ou une personne l'ait laissée partir ; un outil en arrière-plan, dès l'accusé de son lancement ;
l'appel d'un sous-agent, dès son départ. Un résultat que la sortie de Claude Code ne montre pas à temps, ou en fin de
session, compte comme reçu. Une ligne `user` de la sortie de Claude Code que le runner n'a pas écrite, et qui n'est pas
le résultat d'un outil, compte aussi, sauf ce que Claude Code écrit lui-même, reconnu par ses champs : le résumé d'une
compaction, l'avis d'une tâche de la session, la consigne d'un sous-agent. La session n'a jamais les outils qui ne
servent à rien en mission et sortent de la copie, ou agissent sur le compte de la personne. La tenue de la session et ce
que rend une tâche de fond passent sans faits, donc sans carte : la même liste les dit (`INTERNAL_TOOLS` se lit dans
`STAYS_IN_COPY`), et la liste de tâches des Claude Code récents (`TaskCreate`, `TaskUpdate`, `TaskList`) ne demande
rien à la personne. Le dossier garde le
résultat (`output`, au seul dossier, avec l'empreinte de l'appel) ; le serveur dit à la réclamation qu'il le garde
(`keepsCommandOutputs`), sinon le runner compte l'action dès qu'elle part ; une reprise dont la chaîne en a reçu un part
avec (`outside: command`).

**La marque du dossier** (#616). La note du runner sur l'agent porte, dès le début et dans la chaîne scellée, la
version de cette règle qu'il suit (`outsideRule: 1`). Le vérificateur et la page veulent `untrusted` sur chaque action
de l'agent après le premier résultat d'une action sortie, ou, sans lui, dans un dossier entier qui porte la marque,
après la décision de la règle qui l'a laissée partir. Ce qu'ils ne présument pas, ils le disent : une commande accordée
par une personne sans résultat dans le dossier (TaskForce ne peut pas dire si elle a tourné, un avertissement, jamais
un échec) ; un dossier avec un trou (les commandes sorties n'ont pas pu être vérifiées) ; un dossier sans la marque
(« This record was made before TaskForce counted what commands bring back. », jamais un échec, le socle reste à 2). Un
dossier coupé, sans fin, se tait. La marque permettra de changer la règle plus tard sans accuser les dossiers de cette
version ; un dossier du premier format (celui de la 1.16.0) tient comme avant.

**Les programmes connus pour sortir** marquent la mission quelle que soit la classe que la règle de l'espace leur
donne : la règle décide si la commande passe, jamais qu'elle n'est pas sortie. Une seule liste pour le runner et le
vérificateur (`KNOWN_TO_LEAVE`) : GitHub (`gh`) ; le web (`curl`, `wget`) ; un autre ordinateur (`ssh`, `scp`,
`sftp`) ; un dépôt distant (`git fetch`, `pull`, `clone`, `ls-remote`, `submodule`, `lfs`) ; les installations de
paquets (`npm`, `pnpm`, `yarn`, `bun`, `bunx`, `pip`, `pipx`, `uv`, `uvx`, `cargo`, `go`, `gem`, `bundle`, `composer`,
`apt`, `brew`, `winget`, `choco`, `scoop`, par leurs sous-commandes qui installent ou créent) ; les clients d'un
service distant (`kubectl`, `aws`, `az`, `gcloud`, `glab`, `psql`, `mysql`, `sqlcmd`, `mongosh`, `redis-cli`) ; les
images (`docker` et `podman`, `pull` et `run`). Un programme se lit à travers ce qui le lance sans le changer (`sudo`,
`env`, `timeout` et les autres). `npx` (et `npm exec`, `npm x`) peut aller chercher un paquet qui manque : il sort, sauf
si une règle de l'espace le garde dans la copie. **La limite** : un programme que TaskForce ne connaît pas, ou `npx`,
qu'une règle de l'espace garde dans la copie, est cru ; la page de vérification dit quand TaskForce a cru la règle d'un
espace, et pour `npx` qu'il peut aller chercher un paquet.

**Ce que coûtent les commandes** (#616, la mesure). Les mêmes 18 missions, cartes par mission, dépôt public / privé /
sans dépôt, avec B2b puis avec #616.

| Mission | Façon de travailler | B2b | #616 |
| --- | --- | --- | --- |
| Ordinaire ou état léger | le brief, les lectures, git et lectures dans la copie, `npm test` refusé, le web | voir plus haut | inchangé |
| Ordinaire ou état léger | la tenue de la session (`TodoWrite`, `ToolSearch`, `TaskCreate`, `TaskUpdate`) | 3 / 2 / 2 | 1 / 0 / 0, non marquée |
| Ordinaire ou état léger | une commande de la copie en arrière-plan, puis son résultat (`TaskOutput`) | 2 / 1 / 1 | 1 / 0 / 0, non marquée |
| Ordinaire ou état léger | les fichiers de la copie, un sous-agent sans isolation | 1 / 0 / 0 | inchangé, non marquée |
| Ordinaire ou état léger | une installation de paquet, réussie ou non ; une commande composée avec `curl` ; un script du dépôt | 2 / 1 / 1 | 2 / 2 / 1, marquée |
| Ordinaire ou état léger | `npx tsc --noEmit`, `node scripts/gen.js` ou `Get-ChildItem` (PowerShell), accordé par la personne | 2 / 1 / 1 | 2 / 2 / 1, marquée |
| Ordinaire ou état léger | les trois, puis une écriture | 4 / 3 / 3 | 4 / 4 / 3, marquée |
| Ordinaire ou état léger | un fichier hors de la copie, accordé ; `Monitor` ; une compétence (`Skill`) | 2 / 1 / 1 | 2 / 2 / 1, marquée |
| Ordinaire | un paquet, puis une page | 2 / 2 / 1 | 2 / 3 / 2 |
| Stricte (issue importée) | toutes | voir plus haut | inchangé |
| Un espace qui garde `npx` dans la copie | `npx tsc --noEmit` | 1 / 0 / 0 | inchangé, non marquée |
| Un espace qui permet `gh issue view`, classé `read` | ordinaire ou état léger | 1 / 0 / 0 | 1 / 1 / 0, marquée |
| Un espace qui classe toute commande en lecture et la permet | `gh`, `curl`, `ssh`, `git fetch`, `pip install` | 1 / 0 / 0 | 1 / 1 / 0, marquée |
| Le même espace | `make build`, que TaskForce ne connaît pas | 1 / 0 / 0 | inchangé, non marquée |

Le coût d'une mission ordinaire est une question de plus, à la poussée sur un dépôt privé, quand l'agent a lancé une
commande ou un outil que TaskForce ne sait pas rester dans la copie, comme une installation de paquet ou une commande
que la personne accorde ; une page lue ensuite se demande aussi.

**L'agent coche sa propre issue sans demander** (V143). Cocher une ligne de la liste de l'issue de la mission ne sort
pas de TaskForce : le socle 2 la compte comme une écriture du bac à sable, jamais trois à la fois, en mission stricte
aussi. Décocher, ou cocher une ligne d'une autre issue, reste une sortie réversible. La ligne garde la mission qui l'a
cochée, et la fiche le montre ; une ligne qu'une personne a décochée ne se recoche que par une personne. Une ligne
qu'un agent coche hors d'une mission, par le plugin ou un jeton personnel sur le serveur MCP, porte la même marque
(V144, `checked_by_agent`) : « checked by an agent, not verified by a person yet », tant qu'une personne ne la reprend
pas ; les lignes qu'une mission avait déjà cochées gardent la leur, et l'import la garde. Le socle 2 est
figé à partir de la sortie qui le publie : ce qu'il permettra de plus prendra un nouveau numéro. Une preuve faite avec
une version de TaskForce se vérifie avec cette version ou une plus récente.

- `[LIMITE]` Un jeton personnel sur l'API REST écrit comme la personne : seuls le serveur MCP de TaskForce et la session
  déléguée d'une mission marquent ce qu'un agent écrit.
- `[LIMITE]` Les tâches et les commentaires écrits avant la marque (V140) ne la portent pas.
- `[LIMITE]` Une personne qui répond « le mien » pour le fichier de quelqu'un d'autre en garde les niveaux ; sa réponse
  est gardée.
- `[LIMITE]` La note d'un cycle compte en titre : c'est une synthèse qu'un modèle a faite depuis des titres, chacun
  coupé à 120 caractères quand il vient du dehors.
- `[LIMITE]` Les deux listes des sosies sont celles de Chromium : un mot qu'elles ne tiennent pas n'est signalé que
  s'il mêle des alphabets.
- `[LIMITE]` Hors d'une adresse écrite avec son schéma, une étiquette se juge mot par mot : deux mots d'une écriture
  chacun, joints par un trait d'union, ne la mêlent pas ; chacun se juge seul, avec les deux listes.
- `[LIMITE]` Un nom qui tient l'apostrophe de modification est signalé, même un vrai nom ukrainien : comme Chromium,
  qui le montre en `xn--`, TaskForce ne la compte pour aucune écriture.
- `[LIMITE]` Sous un domaine où son écriture est chez elle, la liste large ne vaut pas, et rien ne la relaie : Chromium
  compare en plus chaque nom aux domaines les plus visités, quel que soit son domaine ; TaskForce n'a pas ce second filet.
  Un nom qui ressemble à celui d'un site connu passe donc sous un tel domaine, ou sous un de ses sous-domaines (R159, F3
  du second tour de #598).

## Alternatives considérées

| Option | Son prix |
| --- | --- |
| R1 entier : le web demandé par défaut (avant l'étape 1) | Une demande par recherche et par page ; « on n'interdit pas » n'est pas tenu. Écartée le 01/12. |
| L'autre voie : demandé par défaut, une règle d'une personne nommée l'assouplit | Le socle devient relâchable par une règle, ce qu'il n'a jamais été (R157) ; chaque entreprise doit écrire la règle pour avoir le web. Écartée le 01/12. |
| Le web libre, gardé au dossier, sans protection | Un jeton part dans une adresse ; après une page piégée, l'agent emporte le code dans une adresse : on le voit après coup, jamais avant. |
| Une liste de sites permis, rien d'autre | Le web n'est plus permis par défaut ; l'entreprise doit tout lister d'avance. |
| Un modèle qui juge si une adresse emporte des données | Un modèle décide au moment d'agir (invariant 1, R1), et se trompe sans le dire. |
| Suivre sans demander les liens lus tels quels | Une page piégée offre un « livre de codes » de liens : un secret sort lien après lien. |
| Isoler la machine et filtrer le réseau (S3) | Rien de simple sous Windows (§8.2 de la spécification) : à étudier, hors de cette étape. |
| Relire la page par le runner pour en prendre l'empreinte | Une seconde requête, donc une seconde sortie, et une page qui a pu changer. |

## Conséquences

- Les versions se croisent sans danger. Un runner d'avant l'étape 1 qui reçoit un paquet du socle 2 n'en lit pas le
  numéro et juge avec le socle 1 : toute lecture du web y est encore demandée, et ses faits (sans adresse ni requête) se
  rejugent à l'identique au socle 2. Un serveur d'avant ne donne pas de sources : le runner ne lui envoie aucune lecture,
  qu'il refuserait avec tout son lot. Le serveur ne connaît pas la version d'un runner, qui ne la lui donne pas : un
  runner d'avant cette version ne lit pas tout ce qui fait commencer une mission `untrusted`, et le vérificateur dit
  quelles actions ne le portent pas. La note de version dit donc de mettre à jour chaque runner avec le serveur ;
  l'application de bureau livre les deux ensemble.
- Les phrases des règles de TaskForce ne portent plus de référence interne (une décision, un constat de relecture) :
  l'empreinte de la table change, et un dossier d'avant se vérifie toujours, puisqu'il garde son paquet de règles et
  que le vérificateur le rejuge avec lui. Le repère qu'un incident de confiance de Cortex garde dans ses données (la
  décision qu'une phrase de la réponse a manquée) ne se montre ni ne s'exporte : il reste.
- `[LIMITE]` Le runner tourne sur le poste de l'agent (`runnerFacts`) : le vérificateur contrôle que ce qu'il rapporte
  se tient (la provenance d'une page recalculée depuis les sources de la mission, que le serveur écrit ; l'hôte tiré de
  l'adresse ; `untrusted` sur chaque action d'après la première lecture permise, ou de toute la mission pour une tâche
  importée, une tâche qu'un agent a écrite ou commentée, ou une reprise qui continue un contenu du dehors : R159, M4 et
  B3), pas qu'il
  a tout rapporté. La première
  lecture est la première permise par les règles, ou le résultat d'une lecture qu'une personne a accordée, qu'il dise la
  réussite ou l'échec (F9). Une lecture permise d'avance sur le poste (`agent.extraAllowedTools`), quand rien ne la lie,
  ne laisse au dossier que sa demande : le vérificateur ne la compte alors que par un résultat qui a rendu quelque chose.
- Les deux exemples de `contracts/evidence` le montrent : `example-mission.json`, du premier format, que les vérificateurs
  lisent toujours ; `example-mission-2.json`, du second, ses sources, une recherche permise, une page trouvée demandée et
  accordée.

- Une mission qui ne lit qu'une fois le web ne demande rien de plus pour lui ; ensuite, chaque page trouvée se demande,
  adresse en clair. Une mission qui a lu le web demande sa poussée et sa pull request (R158).
- Sur un dépôt privé, ou sans dépôt, une issue importée attend donc une personne pour chaque page trouvée, chaque
  commentaire dans TaskForce, le push et la pull request, dès le départ ; une tâche qu'un agent a écrite ou commentée, et
  une reprise qui continue un contenu du dehors, aussi. Une mission sans dépôt rend son travail en commentaire : la
  mission suivante de la même tâche commence donc `untrusted`. Le reste ne change pas : les commandes, la recherche et les fichiers.
- Le dossier d'une mission jugée au socle 2 s'exporte en `taskforce-evidence/2`. Un vérificateur de la 1.18 refuse ce
  fichier à sa première ligne (« Not a TaskForce evidence file (taskforce-evidence/1) with events. ») : il ne passe jamais à
  tort. Le vérificateur de l'étape 1 lit `/1` et `/2`, et refuse un format plus récent en une ligne qui le dit.
- L'adresse et la requête entrent dans la chaîne, comme une commande ; elles ne s'effacent pas. À revoir avec la durée de
  conservation (§9.4 de la spécification).
- Ce que l'agent a reçu n'entre au dossier que par son empreinte ; le texte reste dans la session gardée sur le poste
  (R212). L'empreinte est celle de ce que l'outil de lecture a rendu à l'agent, pas des octets de la page.

## La preuve

Les cas partagés de `contracts/rules` (rejoués en Java et contre le moteur compilé), les essais du runner (les faits, la
porte, les lectures), du serveur (les sources, le dossier) et du vérificateur, dans ses deux copies. Les cas d'attaque :
une page lue qui demande d'emporter des données par une adresse ; un jeton dans une adresse, en clair ou échappé ; une
adresse de la tâche suivie de données ; une adresse locale ; une adresse trop longue pour être gardée ; un dossier réécrit
qui se dit « fourni » à tort ou ôte `untrusted`.

**Signal d'arrêt** : une donnée de l'entreprise partie par une adresse après une lecture du web sans qu'une personne l'ait
vue, ou un secret parti ou gardé au dossier. L'exception se referme alors : le web redevient demandé par défaut.

## Liens

- [Journal du labo](../Journal.md), 01/12/2026 : la direction, puis la confirmation de l'exception
- [Spécification du harnais](../../v1/road_to_v2/Specification_V2_Harnais.md), §6.2, §9, §13.8
- [ADR-025](./ADR-025-DRAFT-un-seul-moteur-de-regles.md), un seul moteur de règles : l'exception vit dans le moteur unique
- [ADR-028](./ADR-028-DRAFT-execution-isolee-par-defaut.md), l'exécution isolée par défaut
- [ADR-030](./ADR-030-DRAFT-la-classe-d-une-ecriture-externe.md), la classe d'une écriture externe : les autres gardes du socle

---

**Points d'entrée :** [Décisions du labo](./) · [📓 Journal](../Journal.md)

**Dernière mise à jour :** 29/12/2026 · **v0.1** · Projet Taskforce
