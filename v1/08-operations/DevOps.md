# DevOps & Exploitation — TaskForce (prod 2 VM)

> Runbooks d'exploitation de la prod (2 VM école, pilotées en SSH via **Tailscale**). Complète
> [[Plan_Deploiement_2VM]] (déploiement) et [[Pipeline_CICD]] (CI). Tout ce qui suit est **live et
> vérifié**, mais **hors du flux PR** : changements appliqués directement (kcadm / SSH), stockés dans
> l'état des conteneurs (base `keycloak_prod`, disques VM) — à **rejouer via script** si les VM ou le
> realm sont recréés.

- **VM1** (backend) — Tailscale `100.122.50.25` : postgres, keycloak, backend, ai-service, minio, redis, cloudflared.
- **VM2** (frontend) — Tailscale `100.120.222.10` : frontend, cloudflared.
- Public via **Cloudflare Tunnel** : `app.` / `api.` / `auth.` / `www.` `taskforce-project.fr`.

> **▶ MAJ 22/12/2026** : cette production reste arrêtée et n'est plus reconstruite. La 1.19.0 web ne se déploie
> que sur le service en ligne d'Oracle (guide `ops/cloud/README.md` du dépôt de code), dont les réglages Cloudflare
> sont en fin de note.

## 1. Supervision (Prometheus + Grafana) — sur VM2  [statut:: done]

Placée sur la **VM2** (RAM libre) car la **VM1 est saturée** (~175 Mio libres).

- **Grafana** : `http://100.120.222.10:3001` (Tailscale uniquement — rien de public). Menu de dashboards :
  *TaskForce — Overview* (maison : CPU/RAM/disque par VM, top conteneurs, débit HTTP + heap JVM du backend),
  *Node Exporter Full*, *cAdvisor*.
- **Prometheus** (VM2) gratte, via Tailscale, les exporters des DEUX VM : node-exporter (hôte), cAdvisor
  (conteneurs), + le backend `/actuator/prometheus` (Micrometer) relayé par un `socat` sur VM1 (le backend
  ne publie pas 8080 sur l'hôte). **6 cibles UP**.
- **Fichiers** (repo) : `monitoring/vm2/` (compose + prometheus + grafana provisioning) et
  `monitoring/vm1/docker-compose.exporters.yml`. Déployés **hors arbre git** dans `~/monitoring/` sur chaque
  VM (pour ne pas gêner l'auto-deploy). [ref:: monitoring/README.md]

## 2. Sauvegardes Postgres (cluster complet) — sur VM1  [statut:: done]

Filet pour **reseed / expérimenter sur la prod sans risque**.

- **`pg_dumpall`** (cluster COMPLET) : bases `taskforce` (app) + **`keycloak_prod`** (auth : users + IdP +
  secrets + flows) + `umami` + rôles. ⚠️ Keycloak = base **séparée** → un dump mono-base serait un faux filet.
- **Automatique** : systemd `tf-backup.timer` (quotidien 03:00, `Persistent`), rotation `KEEP=14`, sortie
  `~/backups/taskforce-cluster-*.sql.gz` (~90 Kio gz).
- **Manuel** : `~/ops/backup/pg_backup.sh` (avant un reseed). **Restaurer** : `~/ops/backup/pg_restore.sh
  <fichier>` (arrête backend+keycloak+ai-service, importe, redémarre).
- **Fichiers** : `ops/backup/` (repo). [ref:: ops/backup/README.md]

## 3. Connexion sociale Keycloak (GitHub + Google)  [statut:: done]

Backend + front **déjà implémentés** ([[Backend]] `BE-SEC-OAUTH`) ; il ne manquait que la **config Keycloak**,
appliquée live et **rejouable** par **`ops/kc-setup.sh`** (idempotent, secrets par variable d'env).

- **IdPs** `github` (`trustEmail=false`) + `google` (`trustEmail=true` : Google dit lui-même si son adresse est
  confirmée), realm `taskforce-prod`, qui passe lui-même par le flow **`taskforce first broker login`**
  (`firstBrokerLoginFlow`, 27/12/2026) : un fournisseur ajouté plus tard le suit.
- **Le flow** : on NE PEUT PAS éditer le flow **built-in** `first broker login` → on le **copie**. Un fournisseur ne
  crée jamais de compte : *Create User If Unique* éteinte, *Detect existing broker user* exigée avant *Handle
  Existing Account*, qui garde *Confirm link existing account* et *Account verification options*, réduite à *Verify
  Existing Account by Re-authentication* : une identité ne rejoint un compte de même adresse que par le mot de passe
  de ce compte, tapé dans le navigateur qui veut le lien, jamais par un e-mail. *Review Profile* éteinte : pas de
  page de profil. Aucun flow du realm, hors flows intégrés, ne garde une étape qui joint ou crée un compte
  d'elle-même (`idp-auto-link`, `idp-create-user-if-unique`, éteintes partout où elles sont ; rien n'est effacé) ;
  `kc-setup.sh` remet une étape du flow effacée à la main. Pages Keycloak qu'on voit encore : le compte existe déjà,
  la page du mot de passe (son « Forgot password? » mène à celui de TaskForce), et, sans compte, « No TaskForce account uses
  {adresse} yet » avec « Back to TaskForce » vers `/auth/login` (thème, qui échappe l'adresse). Une personne déjà liée
  n'en voit aucune. Ces pages disent « TaskForce », « GitHub » et « Google » : `kc-setup.sh` pose ces
  noms sur un realm installé, sauf un nom qu'un administrateur a choisi. Leur tête dit « TaskForce » en français
  comme en anglais (`loginTitle` et `loginTitleHtml` du thème), et aucune ne montre le nom ni le logo de Keycloak. Les fichiers de
  realm portent le flow ; `kc-setup.sh` l'applique à un realm déjà installé, et ferme la page d'inscription de
  Keycloak (`registrationAllowed=false`) : on s'inscrit par TaskForce. Essayé par `ops/check-first-login.sh`
  (CI : *Keycloak - First sign-in*).
- **Callbacks** (à déclarer chez le fournisseur) :
  `https://auth.taskforce-project.fr/realms/taskforce-prod/broker/{github|google}/endpoint`
- **Front** : boutons actifs via build-arg `NEXT_PUBLIC_AUTH_SOCIAL_READY=github,google` (VM2 `.env` + rebuild).
- ⚠️ **Google** : écran de consentement en mode **Test** → seuls les *test users* déclarés peuvent se connecter
  (sinon `access_denied`), ou publier l'app.
- **Rejeu** : `bash ops/kc-setup.sh` sur le serveur du service en ligne (conteneur `taskforce-keycloak-cloud` par
  défaut, administrateur lu dans le conteneur). Sans secrets, un fournisseur déjà là garde ses identifiants et reçoit
  la règle ; pour en créer un, `GITHUB_IDP_CLIENT_ID/SECRET` ou `GOOGLE_IDP_CLIENT_ID/SECRET` lus par `read -s`
  (le script dit comment). [ref:: ops/kc-setup.sh]

## Pièges connus (kcadm / Keycloak prod)
- Mettre à jour une **exécution de flow** = `-b '{"id":…,"requirement":…,"priority":…}'` (le `-s id=… -s
  requirement=…` échoue : le GET renvoie un array). Sans `priority`, Keycloak 26.5 la remet à 0, et deux étapes de
  même priorité passent dans un ordre quelconque : toujours l'envoyer. Un flow **built-in** n'est pas éditable →
  **copier** d'abord.
- Dans une **copie de flow**, les **sous-flows** sont préfixés par le nom du flow ; pas les feuilles.
- Console admin Keycloak **non routée publiquement** (404 sur `/admin/`) — config via kcadm sur la VM.
- Login ROPC refusé (`resolve_required_actions`) si une action requise (`VERIFY_EMAIL`) traîne malgré
  `emailVerified=true` → `kcadm ... -s 'requiredActions=[]'`.

## Déploiement continu (rappel)
Push sur `main` → `tf-autodeploy.timer` (poll 3 min) sur chaque VM : `git pull --ff-only` + rebuild du service
concerné (frontend / backend). Détail : [[Plan_Deploiement_2VM]]. Cette production reste arrêtée et n'est plus
reconstruite (en tête de note).

## Service en ligne (Oracle) : HTTPS et en-têtes chez Cloudflare

Réglages de la zone pour le service en ligne, pas à pas à l'étape 4 du guide `ops/cloud/README.md` (dépôt de code) :

- **HTTPS seul** (SSL/TLS, Edge Certificates) : Always Use HTTPS, et HSTS à 12 mois, sans sous-domaines ni
  préchargement. Les deux valent pour chaque nom du domaine qui passe par Cloudflare : à allumer quand chacun répond
  en HTTPS.
- **En-têtes transmis** : Keycloak lit l'adresse du visiteur et le nom demandé dans les en-têtes `X-Forwarded-*`
  (`KC_PROXY_HEADERS: xforwarded`). Une Request Header Transform Rule sur les trois noms du service retire
  `X-Forwarded-Host` et `X-Forwarded-For` : Cloudflare remet `X-Forwarded-For` avec la seule adresse du visiteur,
  et Keycloak prend le nom dans la requête. C'est une des 10 règles du plan gratuit.

## Service en ligne : les licences d'équipe (22/12/2026)

Pas à pas à l'étape 10 du guide `ops/cloud/README.md` (dépôt de code) :

- **La clé** : `bash ops/cloud/license-key.sh`, une fois, sur le serveur. Il écrit la clé privée dans `.env.cloud`
  (`TF_LICENSE_SIGNING_KEY`) sans l'afficher ni la passer en argument, refuse d'en remplacer une, et affiche la clé
  publique et son identifiant. La clé privée se copie aussi dans le gestionnaire de mots de passe ; la clé publique va
  dans `PRODUCTION_LICENSE_KEYS` (`desktop/src/license.ts`), puis une version de l'app est publiée. Le backend la lit
  au démarrage (`docker compose ... up -d backend`) ; `docker-compose.cloud.yml` ne passe que cette variable (le
  backend lirait aussi un fichier, `TF_LICENSE_SIGNING_KEY_FILE`, qui n'est ni passé ni monté en ligne). Le guide dit
  aussi comment changer de clé sans casser les postes ; git ignore les fichiers d'un changement de clé, et le script
  efface celui qu'il écrivait s'il est arrêté.
- **Une offre à la main** : `bash ops/cloud/grant-license.sh grant <adresse> <équipe> <TRIAL|GRANTED> <sièges> <jours>`,
  puis `add`, `remove` et `show`. La personne doit avoir un compte ; 2 sièges au moins, essai compris (la règle du
  CEO : une équipe, c'est 2 personnes au moins ; une équipe de 2 places peut n'avoir que son propriétaire un temps), et
  jamais moins de sièges que de membres. L'équipe a un nom, qui ne soit pas fait que de blancs (la base le refuse
  aussi) ; les sièges restent sous 10 000, une offre dure 366 jours au plus (elle se prolonge en relançant `grant`),
  et une personne n'est que dans une équipe : le script refuse un membre d'une autre et la nomme. Les apps reçoivent le
  changement dans la journée : la coque relit la licence chaque jour tant qu'elle tourne. Une équipe dont l'abonnement
  Stripe court (actif, en essai, ou un paiement que Stripe réessaie) est refusée : le prochain webhook déferait le
  changement, qui se fait donc dans le tableau de bord de Stripe ; `show` dit le statut Stripe de chaque équipe.
- **Ce qui est vérifié** : `ops/cloud/check-service.sh` (« Cloud - Service check ») tire une clé jetable, donne une
  offre, ouvre la licence avec OpenSSL et la clé publique affichée, puis vérifie le 401 après un nouveau mot de passe,
  l'équipe effacée avec le compte, l'effacement 90 jours après la fin d'une offre, et le refus d'une offre à la main
  pour une équipe qui paie par Stripe, puis l'offre redonnée une fois l'abonnement fini.

## Service en ligne : le paiement par Stripe (23/12/2026)

Pas à pas à l'étape 11 du guide `ops/cloud/README.md` (dépôt de code) ; la conception et la procédure du CEO en
français : [[Systeme_Paiement_Stripe]], partie A.

- **Le mode test d'abord** : des clés `sk_test_...`, aucune carte débitée, jusqu'au lancement réel. Les clés, le secret
  du webhook et les deux prix viennent de l'environnement (`.env.dev` sur un poste, `.env.cloud` sur le serveur) ; c'est
  le CEO qui les pose. `STRIPE_AUTOMATIC_TAX` reste à `false` tant que le statut TVA n'est pas tranché.
- **Pas sur le serveur avant la PR 5** : tant que l'app ne sait pas ajouter quelqu'un à une équipe, les réglages de
  Stripe restent hors de `.env.cloud` ; sans eux, l'app ne propose aucun paiement.
- **Dans le tableau de bord** : les deux prix avec le même comportement fiscal ; les relances en 2 semaines au plus,
  puis « Cancel the subscription » (la grâce de l'équipe est de 14 jours) ; l'endpoint en `2025-03-31.basil`.
- **Sur le serveur** : le webhook `https://api.<domaine>/api/stripe/webhook` et ses six événements, puis
  `docker compose -f docker-compose.cloud.yml --env-file .env.cloud up -d backend`. Le journal du backend dit au
  démarrage si le paiement est ouvert, et dans quel mode, jamais une valeur, puis les prix lus chez Stripe, ou ce qui
  ne va pas avec eux.
- **Sur un poste** : `stripe listen`, lancé par le CEO avec son compte de test, relaie les webhooks vers le backend ;
  sous Windows, la CLI s'appelle par son chemin, la commande tient sur une ligne en PowerShell, et `license-key.sh`
  passe par Git Bash (le guide les donne).
- **Ce qui est vérifié** : les essais du backend simulent Stripe (aucune clé, aucun appel réseau, un secret de webhook
  tiré pour l'essai) ; l'essai de bout en bout, de la carte 4242 à l'avis de fin, se fait à la main en mode test.
