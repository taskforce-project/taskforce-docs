---
id: auth-autorisation
title: Authentification & autorisation — TaskForce V1
doc_type: securite
statut: valide
version: 1.4
date: "27/12/2026"
auteur: Pierre MICHEL
tags: [auth, oidc, keycloak, rs256, jwt, rbac, securite, spring-security, memoire, rncp, soutenance]
---

# 🔐 Authentification & autorisation — TaskForce V1

> Documentation du mécanisme d'authentification (**tokens OIDC RS256 émis par Keycloak**)
> et du contrôle d'accès (RBAC à 3 niveaux). Tout est dérivé du code réel.
>
> **▶ v1.1 (05/07/2026)** — Ce document reflète la migration **[ADR-011]** : l'émission des JWT
> a été déléguée à Keycloak (RS256), le `JwtService` HS512 custom a été supprimé. Voir §2.
>
> **▶ v1.2 (28/08/2026)** — Refresh token porté par un **cookie `HttpOnly`** (§2.4, plus dans le corps ni
> `localStorage`), **login social OAuth** GitHub/Google (§2.5, `email_verified` exigé), et **autorisation
> des abonnements STOMP par canal** (§7). Le 2FA est traité au §6.
>
> **▶ v1.3 (22/12/2026)** : l'inscription crée le compte quand le code est tapé, avec le mot de passe et le nom
> donnés à ce moment-là (§1, §6.1, migration `V137`) ; les codes reçus par e-mail ont les mêmes limites à
> l'inscription et au mot de passe oublié (§6.2) ; une première entrée par GitHub ou Google ouvre un compte sans
> mot de passe (§2.5) ; une instance sans serveur de courrier renvoie vers un administrateur (§6.3) ; en ligne, la
> réinitialisation du service est la seule (§6.4).
>
> **▶ v1.4 (27/12/2026)** : un fournisseur ne crée jamais de compte. On s'inscrit par son adresse et un code ; GitHub
> et Google ouvrent ensuite un compte qui existe, une fois le lien confirmé (§2.5). L'état de la connexion externe est
> lié au navigateur qui l'a commencée (§2.5). Sans serveur de courrier, le premier lien se confirme par le mot de passe
> du compte (§6.3).
>
> **Fichiers de référence** :
> - `shared/security/SecurityConfig.java` (décodeur RS256 + chaînes de filtres)
> - `core/service/KeycloakAuthService.java` (flux OIDC : login ROPC / refresh / logout)
> - `core/service/KeycloakService.java` (Admin REST API : création, vérif email, suppression)
> - `core/service/AuthService.java` (orchestration)
> - `core/service/OtpService.java` (codes reçus par e-mail : envoi, vérification, limites, verrou de l'adresse)
> - `shared/security/JwtIdentityResolver.java` (résolution de l'utilisateur depuis le token)
> - `core/service/AuthorizationService.java` (RBAC)
> - `shared/security/RefreshTokenCookie.java` (cookie HttpOnly du refresh token)
> - `core/api/OAuthLoginController.java` · `shared/security/OAuthLoginService.java` (login social GitHub/Google)
> - `core/service/RealtimeAuthorizationService.java` (autorisation des abonnements STOMP par canal)

---

## 1. Vue d'ensemble

```
┌─────────────────────────────────────────────────────────────────┐
│                     Flux d'authentification                      │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  Inscription (3 étapes)                                          │
│  ─────────────────────                                           │
│  1. POST /api/auth/register ──▶ OtpVerification (adresse seule)  │
│                             ──▶ e-mail du code, aucun compte     │
│  2. POST /api/auth/verify-otp { code, mot de passe, nom }        │
│     ──▶ code valide ? ──▶ KeycloakService.createUser() + User    │
│  3. Compte prêt ──▶ PAS d'auto-login ──▶ le front redirige vers  │
│                     /auth/login                                  │
│                                                                  │
│  Login                                                           │
│  ──────                                                          │
│  POST /api/auth/login ──▶ AuthService.login()                    │
│    ──▶ KeycloakAuthService.authenticate()  (grant ROPC)          │
│    ──▶ Keycloak émet { access_token (RS256), refresh_token }     │
│    ──▶ { accessToken, user } + set-cookie                        │
│                                                                  │
│  Requête protégée                                                │
│  ─────────────────                                               │
│  Authorization: Bearer <access_token Keycloak>                   │
│    ──▶ SecurityConfig (NimbusJwtDecoder RS256, JWK Keycloak)     │
│    ──▶ signature + issuer valides ? ──▶ JwtIdentityResolver      │
│    ──▶ email ──▶ User (DB) ──▶ AuthorizationService (RBAC)        │
└─────────────────────────────────────────────────────────────────┘
```

> ✅ **PC-019 / TF-SEC-009 résolus** ([ADR-011], 05/07/2026) : les tokens sont désormais émis et
> signés par **Keycloak (RS256, clé asymétrique)**. Le backend n'émet plus aucun token et agit en
> pur **Resource Server**. Bénéfices : révocation de session native (`users().logout()`), refresh
> OIDC natif (rotation gérée par l'IdP), rotation automatique des clés (JWK), plus de secret
> symétrique partagé. La table `refresh_tokens` subsiste mais **n'est plus utilisée**.

---

## 2. Architecture des tokens (OIDC RS256)

### 2.1 Émission — par Keycloak (grant ROPC)

Le backend **ne signe plus aucun token**. Au login, il délègue à Keycloak via le
*Resource Owner Password Credentials Grant* (formulaire de connexion custom, pas de redirection) :

```java
// KeycloakAuthService.authenticate() — POST {realm}/protocol/openid-connect/token
params.add("grant_type", "password");
params.add("username", email);
params.add("password", password);
params.add("client_id", clientId);
params.add("client_secret", clientSecret);
// ← Keycloak renvoie { access_token (RS256), refresh_token, expires_in, ... }
```

`AuthService.login()` assemble ces tokens Keycloak + le profil DB (`AuthService.buildAuthResponse()`).
**`AuthController` détache ensuite le refresh token du corps et le pose en cookie `HttpOnly`**
(`AuthController.withRefreshCookie()`) — la réponse ne renvoie que `{ accessToken, user }` (cf. §2.4).

### 2.2 Validation — Resource Server RS256

```java
// SecurityConfig.jwtDecoder() — shared/security/SecurityConfig.java
String issuer   = keycloakUrl + "/realms/" + keycloakRealm;
String jwkSetUri = issuer + "/protocol/openid-connect/certs";

NimbusJwtDecoder decoder = NimbusJwtDecoder.withJwkSetUri(jwkSetUri).build();
decoder.setJwtValidator(JwtValidators.createDefaultWithIssuer(issuer)); // + exp, nbf
return decoder;
```

**Algorithme** : RS256 (signature asymétrique ; la clé privée ne quitte jamais Keycloak).
**Vérifications** : signature via le JWK Set public de Keycloak + `issuer` + expiration + **client émetteur**.
Aucun secret partagé côté backend.

**Client émetteur (`azp`, 19/10/2026).** `AuthorizedPartyValidator` n'accepte qu'un jeton délivré au client du
backend (`keycloak.client-id`, `taskforce-api`) ou à un runner (`tf-runner-*`), lu dans `azp` (à défaut
`client_id`). Avant, tout jeton du realm passait : une connexion sur les pages de Keycloak, par un autre client,
contournait la double authentification de l'app. ⚠️ En prod, `KEYCLOAK_CLIENT_ID` doit valoir le client des jetons,
sinon plus personne n'entre.

### 2.3 Claims exploités & résolution d'identité

Le token Keycloak porte les claims OIDC standards. La correspondance vers l'utilisateur local se
fait par **email** (jamais par un claim `userId` custom), via `JwtIdentityResolver` :

| Claim (Keycloak) | Usage TaskForce |
|---|---|
| `sub` | UUID Keycloak (fallback identité) |
| `email` / `preferred_username` | Résolution `User` en base (`findByEmail`) |
| `given_name` / `family_name` | Affichage profil |
| `iss` | Validé (défense contre un token d'un autre realm) |
| `exp` / `iat` | Durée de vie (gérée par Keycloak) |

```java
// JwtIdentityResolver.resolveEmail(Jwt) — utilisé par les ~21 contrôleurs
return firstNonBlank(jwt.getClaimAsString("preferred_username"),
                     jwt.getClaimAsString("email"), jwt.getSubject());
```

> **Conséquence clé de la migration** : comme la résolution passe par `email` (présent dans le
> token Keycloak), **aucun contrôleur n'a eu besoin d'être modifié**.

> **Adresse en minuscules (22/12/2026).** Keycloak écrit l'adresse en minuscules dans ses jetons. Un compte
> créé par TaskForce garde cette écriture ; un compte gardé avec des majuscules la prend à sa prochaine connexion,
> par mot de passe ou par un fournisseur (`AuthService.findAccount`).

### 2.4 Refresh & logout — natifs OIDC

| Opération | Mécanisme |
|---|---|
| Refresh | `KeycloakAuthService.refreshToken()` → `grant_type=refresh_token` (rotation gérée par l'IdP) |
| Logout | `KeycloakService.logoutUser()` → `users().logout()` (invalide **toutes** les sessions) |

Plus de table `refresh_tokens` custom, plus de rotation maison. **Le refresh token voyage désormais dans
un cookie `HttpOnly` (`tf_refresh`, `SameSite=Lax`, `Path=/api/auth`)** posé par le backend et jamais
lisible par JS — il n'est plus stocké en `localStorage`. Le client Axios (`client.ts`) l'envoie
automatiquement (`withCredentials`) et gère la séquence `401 → POST /api/auth/refresh-token → retry` en
**single-flight** (un seul refresh partagé par les 401 concurrents, car Keycloak fait tourner le refresh
token). Un refresh **sans cookie ni corps → 401** ; un refresh rejeté **purge le cookie**.
→ `shared/security/RefreshTokenCookie.java`, `core/api/AuthController.java` (repli transitoire : le corps
`refreshToken` reste accepté le temps que les sessions d'avant la migration basculent sur le cookie).

### 2.5 Login social OAuth (GitHub / Google)

Second chemin d'authentification, en plus du login mot de passe (ROPC) : la connexion via un fournisseur
externe. Deux endpoints publics (`OAuthLoginController`, préfixe `/api/auth/oauth`) :

| Étape | Endpoint | Rôle |
|---|---|---|
| Autorisation | `GET /api/auth/oauth/{provider}/authorize` | renvoie l'URL vers laquelle envoyer le navigateur — elle porte l'**état anti-CSRF signé côté serveur** (le client ne la construit pas) |
| Rappel | `POST /api/auth/oauth/callback` | vérifie le `state`, échange le `code` contre des jetons Keycloak, lit le profil, ouvre la session |

- **Liste blanche** des fournisseurs (`github`, `google`) : la valeur du chemin n'est jamais recopiée telle
  quelle dans `kc_idp_hint`.
- **Un fournisseur ne crée jamais de compte** (27/12/2026) : on s'inscrit par son adresse et un code (§6.1). GitHub
  et Google ouvrent ensuite un compte qui existe, une fois reliés à lui. Une identité sans compte est refusée deux
  fois. Keycloak ne crée aucun compte au premier passage et dit « No TaskForce account uses {adresse} yet. Create an
  account with this address, then sign in with GitHub or Google. » (thème `taskforce`, en français pour un navigateur
  réglé en français), avec « Back to TaskForce » vers `/auth/login`. L'adresse est celle que donne le fournisseur :
  la page d'erreur du thème l'échappe, et rien d'elle ne devient un élément de la page. L'API ne crée rien non plus et
  dit la même phrase (`AuthService.noAccount`), avec la suite qui aide (`next` : `register` ou `reset`) ; l'écran
  d'échec de l'app n'en fait un bouton que pour ce refus. La même règle vaut en ligne et en auto-hébergement.
- **Le premier lien vers un compte se confirme par son mot de passe** : une identité GitHub ou Google ne rejoint
  jamais seule un compte de même adresse. Keycloak le demande (« Account already exists »), puis demande le mot de
  passe de ce compte, dans le navigateur qui veut le lien : seul ce mot de passe les joint, et aucun e-mail. La page
  du mot de passe (`login.ftl` du thème) a son titre, « Confirm your TaskForce account », et une ligne fixe qui reste
  après une erreur : « Enter your TaskForce password, not your GitHub or Google one. » L'encadré d'information de
  Keycloak, qui dirait la même chose, n'y est pas montré ; une erreur l'est. L'adresse du compte se lit sans se
  changer, sur un fond atténué, et le curseur va au mot de passe ; un mauvais mot de passe se dit sous lui (« That
  isn't the password of this TaskForce account. »). La seule suite est le mot de passe, son bouton « Link account »,
  ou « Forgot password? » : ni GitHub, ni Google, ni « Remember me ». Le même chemin vaut avec ou sans serveur d'e-mails. La protection de Keycloak contre les essais
  répétés couvre cette page (cinq mauvais mots de passe ferment le compte un moment). Son « Forgot password? » mène à
  celui de TaskForce (`login.ftl` du thème, quand le realm n'a pas le sien) ; au retour, une nouvelle connexion par
  le fournisseur relie avec le nouveau mot de passe. Une personne déjà liée se connecte sans aucune page. GitHub
  garde `trustEmail` éteint ; Google dit lui-même si son adresse est confirmée.
- **Le flow `taskforce first broker login`** (`ops/kc-setup.sh`) : *Review Profile* et *Create User If Unique*
  éteintes ; *Detect existing broker user* exigée, avant *Handle Existing Account* (exigé), qui garde *Confirm link
  existing account* puis *Account verification options*, qui ne garde que *Verify Existing Account by
  Re-authentication* (*Verify existing account by Email* éteinte). Aucune étape ne joint ni ne crée un compte
  d'elle-même : `idp-auto-link` et `idp-create-user-if-unique` sont éteintes dans tout flow qui n'est pas un flow
  intégré de Keycloak, et `kc-setup.sh` finit en erreur s'il en reste une, ou si l'étape par e-mail reste active.
  Une étape du flow effacée à la main revient. Le realm passe par ce flow
  (`firstBrokerLoginFlow`), et chaque fournisseur aussi : un fournisseur ajouté plus tard le suit. Les trois
  fichiers de realm (`keycloak/realms/`) le portent pour une instance neuve. Sur un realm déjà installé,
  `kc-setup.sh` le pose, range chaque fournisseur dessus, et finit en erreur s'il en reste un ailleurs, si l'ordre
  des étapes n'est pas celui-là, ou si le flow a été renommé. Les actions de Keycloak que TaskForce n'utilise pas
  (`CONFIGURE_TOTP`, `webauthn-register`, `webauthn-register-passwordless`, `CONFIGURE_RECOVERY_AUTHN_CODES`,
  `UPDATE_PASSWORD`, `idp_link`) sont éteintes. La page d'inscription de Keycloak reste
  fermée (`registrationAllowed=false`, dans les trois fichiers) : on s'inscrit par TaskForce, et `kc-setup.sh` la
  ferme si elle est ouverte.
- **Une adresse confirmée** : un compte connu ne s'ouvre que si le profil dit `email_verified` vrai (le booléen
  `true` ou le texte `"true"`) ; sinon la connexion dit ce qu'il reste à faire au compte (`whatIsMissing`, §6.3).
  Résolution **par e-mail**, puis par l'identifiant Keycloak : qui s'est inscrit par mot de passe puis revient par
  GitHub retrouve son compte.
- **Les comptes qui ne viennent pas de l'inscription** : un compte de Keycloak que TaskForce ne connaît pas (préparé
  par un administrateur) ne naît dans TaskForce qu'en un endroit (`AuthService.adopt`), par deux chemins. **Sans
  serveur de courrier**, l'administrateur répond de l'adresse en allumant *Email verified*, et le compte s'ouvre par
  son mot de passe, qui reste ; ses liens vers GitHub ou Google partent et ses autres sessions se ferment (celle de
  la connexion reste, nommée par son `sid`). **Avec un serveur de courrier**, ce mot de passe n'ouvre rien : la
  connexion dit « Your account needs one more step. Reset your password to finish setting it up. » (`next` :
  `reset`, aussi sur `POST /api/auth/login`), sans rien créer ni changer ; la phrase et son bouton « Reset password »
  restent sur la page, sous le mot de passe, tant que l'adresse ne change pas ; « Mot de passe oublié » prouve
  l'adresse par son code, ne garde que le nouveau mot de passe (liens et autres identifiants de Keycloak partent, les
  sessions se ferment) et finit le compte. Une inscription sans serveur de
  courrier qui reprend un compte non confirmé lui retire ses liens. « Mot de passe oublié » sur un compte dont
  l'adresse n'était pas confirmée ne lui laisse que le nouveau mot de passe : ses liens, ses passkeys et ses autres
  identifiants de Keycloak partent, et ses sessions se ferment ; sur un compte confirmé, rien d'autre ne change.
- **L'état est lié au navigateur** : l'URL d'autorisation porte un état signé (`HmacSigner.issueBoundTo`) dont la
  signature couvre une valeur au hasard, gardée par le navigateur dans un cookie `HttpOnly` (`tf_oauth_state`,
  chemin `/api/auth/oauth`, `OAuthStateCookie`) ; l'état ne la porte pas. Le rappel vérifie l'état avec le cookie
  de ce navigateur : un état venu d'un autre navigateur ne vaut rien. Le cookie ne part que quand la connexion
  réussit : un refus le laisse, et la connexion commencée dans un autre onglet du même navigateur peut encore finir. `HmacSigner` dérive une clé
  par usage du même secret (`oauth-state`, `human-challenge`) : un jeton anti-robot ne vaut pas comme état.
- **Une instance déjà installée** : la mise à jour de l'app ne touche pas son realm. `SELF_HOSTING.md` dit de
  lancer `kc-setup.sh` une fois. Éteindre seulement *Create User If Unique* ne suffit pas : Keycloak refuse alors
  tout premier passage, vers un compte existant aussi, d'où *Detect existing broker user*. En attendant, l'API refuse
  d'ouvrir un compte qu'un fournisseur a créé dans Keycloak : une inscription par l'adresse remplace ensuite ce compte
  s'il n'est pas confirmé, et « mot de passe oublié » finit celui qui l'est
  (l'inscription le dit : « This email is already verified. Sign in, or use Forgot password? to choose a password. »).
- **Refresh en cookie `HttpOnly`**, exactement comme le login classique (§2.4). Si la personne a activé le 2FA,
  la session sociale n'est délivrée qu'après le code TOTP (`POST /api/auth/oauth/2fa`,
  `AuthService.completeOAuthTwoFactor`) : les jetons attendent dans un défi scellé.

**Preuve** : `OAuthLoginController`, `OAuthStateCookie`, `AuthService.completeOAuthLogin()` (aucune création,
contrôle `email_verified`), `AuthService.login()` et `resetPassword()`, `shared/security/OAuthLoginService.java`
(état lié, échange, `userinfo`), `HmacSigner` ; essais `AuthServiceTest`, `HmacSignerTest`,
`KeycloakAdminServiceTest`, `AuthUserControllersWebMvcTest`. Keycloak : `ops/check-first-login.sh` (CI :
*Keycloak - First sign-in*), sur un Keycloak jetable avec un faux GitHub, un faux fournisseur comme Google et un faux
serveur d'e-mails : les trois fichiers de realm, le realm tel que son fichier le fait, une personne sans compte
refusée sans rien créer, un compte créé par l'adresse puis joint par l'e-mail, un fournisseur ajouté sur le flow de
Keycloak, et un realm installé avant ce flow, amené à la règle par `kc-setup.sh`. En anglais comme en français,
aucune page ne montre « Keycloak », ni par ses mots ni par son logo, et les textes français du thème ont chaque clé
des textes anglais.

---

### 2.6 Passkeys (WebAuthn, 19/10/2026)

Une personne ajoute une passkey dans Réglages > Sécurité (Windows Hello, Touch ID, téléphone, clé de sécurité), puis
se connecte avec, sans mot de passe et sans écran Keycloak.

- **Vérification** : Spring Security (`spring-security-webauthn`, au-dessus de webauthn4j) ; relying party = l'hôte
  de `app.frontend-url`, origines = cette adresse (+ `security.passkeys.extra-origins` en dev) ; clé résidente et
  vérification de l'utilisateur exigées (`PasskeyConfig`).
- **Stockage** : `user_credentials` (schéma de Spring, V101) ; `users.passkey_handle` = identifiant WebAuthn tiré au
  hasard à la première passkey (rien sur la personne, stable si l'adresse change) ; `PasskeyUserEntities`.
- **Défis** : en mémoire, 5 min, à usage unique ; ceux de connexion (route publique) plafonnés à 10 000.
- **Session** : la passkey vérifiée, `KeycloakAuthService.impersonate` demande les jetons de la personne à Keycloak
  par échange de jetons (`requested_subject`, « direct naked impersonation »), réservé au client confidentiel du
  backend qui porte la permission `impersonate` sur les utilisateurs (`keycloak/scripts/passkey-sessions.sh`, une
  fois par realm ; fonctionnalités `token-exchange` et `admin-fine-grained-authz`, `:v1` sur Keycloak 26). Les
  jetons ont `azp = taskforce-api` et se renouvellent comme ceux du mot de passe. Keycloak qui refuse → message
  « passkeys indisponibles, utilisez votre mot de passe ».
- **2FA** : une passkey vaut les deux facteurs (possession + vérification de l'utilisateur) : le code TOTP n'est pas
  demandé.
- **Routes** : `POST /api/auth/passkey/options` (30/min/IP, la page de connexion le demande à chaque affichage pour
  suggérer les passkeys dans le champ e-mail) et `POST /api/auth/passkey/login` (10/min/IP) ; `/api/users/me/passkeys`
  (options, ajout, liste, retrait).

### 2.7 Sessions de l'app desktop (19/10/2026)

L'app desktop ne montre aucune page Keycloak : elle ouvre `/auth/desktop` de la webapp avec un défi PKCE (S256) et
une adresse de retour `http://127.0.0.1:47812-47815/callback` (RFC 8252). La personne s'y connecte comme d'habitude
(mot de passe et code, GitHub, Google ou passkey), accepte, et la webapp obtient de l'API un code à usage unique
(2 min, en mémoire) renvoyé à l'app. L'app l'échange (`POST /api/auth/desktop/token`, vérificateur PKCE) contre un
jeton de session `tfa_` (haché en SHA-256 dans `desktop_sessions`, V100 ; 90 jours glissants ; 20 par compte au
plus, la moins récente fermée), qu'elle vérifie au lancement (`/session`, 401 = fermée) et révoque à la déconnexion.
Réglages > Sécurité liste les ordinateurs et les déconnecte. `/account` donne la page du compte (sécurité comprise)
à un compte sans espace en ligne.

Depuis le 20/10, `/token` et `/session` rendent aussi les réglages du compte (`profile` : rôle, onboarding fait,
dernier profil de compétences, préférences de notification), que l'app reprend une fois par poste, là où elle n'a
encore rien, sans écraser ce qui a été réglé dans l'app. Rien d'autre ne sort du compte en ligne (ni espace, ni projet, ni conversation) ; une erreur de lecture
rend la session sans eux, sans bloquer la connexion.

### 2.8 La licence d'équipe de l'app desktop (22/12/2026)

Sur le service en ligne, `POST /api/auth/desktop/license` prend le jeton `tfa_` de la session dans le corps, comme
`/session` : la route est publique, limitée comme le renouvellement (20 par minute et par adresse), et figure dans
la liste exacte des routes du service (`CloudRoutes`). Une session fermée répond 401 ; sinon la réponse porte la
licence de l'équipe du compte, signée pour ce poste (l'empreinte SHA-256 de la session), ou `null` sans équipe
active, avec alors, pour une personne encore dans une équipe dont l'offre a fini, la date de cette fin (`ended`) :
l'app dit l'offre finie, et non qu'elle a quitté l'équipe. Cette date n'est pas signée : elle change ce que l'app dit,
jamais ce qu'elle ouvre. La licence est une enveloppe DSSE en Ed25519, signée à chaque demande et jamais gardée ; la clé privée vient
de `TF_LICENSE_SIGNING_KEY` (PKCS#8 en base64) ou `TF_LICENSE_SIGNING_KEY_FILE`, et sans elle le service ne donne
aucune licence. L'app l'ouvre hors ligne avec les clés publiques qu'elle porte ([[Specification_App_Desktop]] §5.11).
Une licence n'ouvre pas de session et ne remplace pas le jeton : elle dit seulement l'offre de l'équipe.

### 2.9 Le paiement de l'équipe depuis l'app desktop (23/12/2026)

`POST /api/auth/desktop/billing/checkout` et `/portal` prennent aussi le jeton `tfa_` de la session dans le corps :
routes publiques de la liste exacte du service (`CloudRoutes`), limitées plus strictement (10 par minute et par
adresse : chacune ouvre une session chez Stripe). Une session fermée répond 401 ; une personne qui n'est pas la
propriétaire de son équipe, 403 ; une équipe qui paie déjà, qui a plus de membres que de sièges demandés, ou dont la
page de paiement précédente est payée sans que son abonnement soit arrivé, 409, avec la raison (`data.refusal`). La
coque reçoit l'adresse de Stripe et n'ouvre dans le navigateur que `checkout.stripe.com` ou `billing.stripe.com` ; le
jeton n'atteint jamais la page. `GET /api/auth/desktop/billing/prices`, ce que coûte un siège, est public, sans
session, dans la même limite. Un refus pour trop d'appels (429) se lit « plus tard » ; avec des équipes (la PR 5), ces
appels authentifiés devraient se compter par session plutôt que par adresse.
`POST /api/stripe/webhook` est public aussi, sans jeton possible : la signature HMAC du corps
(`STRIPE_WEBHOOK_SECRET`) l'authentifie, et un événement mal signé est refusé (400). Le détail :
[[Systeme_Paiement_Stripe]], partie A.

## 3. Rôle de Keycloak

Keycloak est à la fois **référentiel d'identité** (Admin REST API) **et émetteur des tokens** (OIDC) :

```java
// KeycloakService.java — Admin REST API
createUser(email, password, firstName, lastName)  // POST /admin/.../users
verifyEmail(keycloakId)                            // marque email_verified
deleteUser(keycloakId)                             // effacement RGPD (TF-RGPD-007)
logoutUser(keycloakId)                             // révocation de session
```

| Responsabilité | Qui la prend |
|---|---|
| Création de compte | `KeycloakService.createUser()` (Admin REST) |
| Vérification email | `KeycloakService.verifyEmail()` |
| Validation credentials au login | `KeycloakAuthService.authenticate()` (ROPC) |
| **Émission & signature des tokens** | **Keycloak (RS256)** |
| Refresh / logout | `KeycloakAuthService.refreshToken()` / `KeycloakService.logoutUser()` |
| Effacement identité (RGPD) | `KeycloakService.deleteUser()` |

---

## 4. Chaînes de sécurité Spring

`SecurityConfig` définit les `SecurityFilterChain`, conditionnées par `keycloak.enabled` :
un mode **dev sans OAuth** (`permitAll`) et le mode **Keycloak** (défaut) avec chaînes publique + protégée.

### Chaîne publique (`@Order(1)`)

```java
// PUBLIC_MATCHERS : /api/auth/**, /api/stripe/**, /api/sales/**, /ws/**, /actuator/**, ...
.securityMatcher(PUBLIC_MATCHERS)
.authorizeHttpRequests(authz -> authz.anyRequest().permitAll())
.csrf(csrf -> csrf.disable());
```

### Chaîne protégée (`@Order(2)`, toutes les autres routes)

```java
.authorizeHttpRequests(authz -> authz.anyRequest().authenticated())
.oauth2ResourceServer(oauth2 -> oauth2.jwt(jwt -> jwt.decoder(jwtDecoder()))) // RS256 Keycloak
.sessionManagement(s -> s.sessionCreationPolicy(SessionCreationPolicy.STATELESS))
.csrf(csrf -> csrf.disable());
```

### En-têtes de sécurité (toutes chaînes)

```
HSTS            maxAge=31_536_000s, includeSubDomains, preload
X-Frame-Options DENY
X-Content-Type-Options nosniff
CSP             default-src 'none'; frame-ancestors 'none'; form-action 'none'
Referrer-Policy strict-origin-when-cross-origin
Permissions-Policy camera=(), microphone=(), geolocation=(), payment=(), usb=(), ...
```

---

## 5. RBAC — Contrôle d'accès par rôle

### 5.1 Hiérarchie des rôles

```java
public enum WorkspaceRole { OWNER, ADMIN, MEMBER }  // OWNER ⊃ ADMIN ⊃ MEMBER
```

### 5.2 Implémentation — AuthorizationService

**Signatures réelles** (`core/service/AuthorizationService.java`) — chaque méthode prend
l'**identifiant de l'appelant en second paramètre** : le service ne lit jamais le contexte de sécurité
lui-même, il reçoit l'identité de l'appelant. C'est ce qui rend ces gardes testables unitairement.

```java
public WorkspaceMember requireMember(Long workspaceId, Long userId);                   // sinon 403
public WorkspaceMember requireRole(Long workspaceId, Long userId, WorkspaceRole... r); // sinon 403
public WorkspaceMember requireManager(Long workspaceId, Long userId);                  // = requireRole(OWNER, ADMIN)
public boolean         isMember(Long workspaceId, Long userId);                        // prédicat, ne jette pas
```

⚠️ **`assertIsOwner` n'appartient pas à ce service.** C'est une méthode **privée** de
`WorkspaceService`, appelée à exactement **deux** endroits (`WorkspaceService:362` et `:394`).
Recensement vérifié le 24/07/2026 : il n'existe aucun autre appel dans le dépôt.

### 5.3 Matrice rôles × actions

> **▶ Corrigée le 24/07/2026.** La version précédente comportait **quatre erreurs**, toutes dans le sens
> restrictif : elle annonçait des verrous qui n'existent pas. Une matrice d'habilitations trop sévère est
> aussi trompeuse qu'une matrice trop permissive — elle donne l'illusion d'un contrôle qui n'est pas là.

| Action | MEMBER | ADMIN | OWNER | Garde réelle |
|---|:---:|:---:|:---:|---|
| Lire issues / projets / **pages / cycles** | ⚠️ | ✅ | ✅ | `ProjectVisibilityGuard.assertCanView` — **pas le rôle workspace** (cf. §5.5) |
| Créer / modifier des issues | ⚠️ | ✅ | ✅ | `assertCanWrite` — **refusé au `VIEWER` du projet** (cf. §5.5) |
| **Créer un projet** | **✅** | ✅ | ✅ | `resolveWorkspaceAndAssertMember` — **simple appartenance** |
| Inviter des membres | ❌ | ✅ | ✅ | `requireManager` |
| **Changer le rôle d'un membre** | ❌ | **❌** | ✅ | `assertIsOwner` (`WorkspaceService:362`) |
| Configurer les intégrations | ❌ | ✅ | ✅ | `IntegrationController.requireManager` |
| **Modifier les paramètres workspace** | ❌ | **✅** | ✅ | `assertCanManage` = « **tout sauf MEMBER** » (`WorkspaceService:490`) |
| Consulter le journal d'audit | ❌ | ✅ | ✅ | `WorkspaceService:253` |
| Supprimer le workspace | ❌ | ❌ | ✅ | `assertIsOwner` (`WorkspaceService:394`) |
| Exporter ses données RGPD | ✅ | ✅ | ✅ | portée **self** |
| **Gérer l'abonnement Stripe de l'équipe** | n/a | n/a | n/a | **hors axe workspace** : le propriétaire de l'équipe (cf. §5.6) |

**Les quatre corrections, et ce qu'elles changent :**

1. **Créer un projet n'est pas réservé aux gestionnaires.** `ProjectService.createProject` n'exige que
   l'appartenance au workspace. C'est cohérent avec le modèle « dépôt » retenu (§5.5), mais il fallait
   le dire : la matrice affirmait l'inverse.
2. **Modifier les paramètres du workspace n'est pas réservé à l'OWNER.** `assertCanManage` rejette le
   rôle `MEMBER` et laisse donc passer `ADMIN`.
3. **« Gérer les membres » confondait deux droits distincts.** Inviter relève de `requireManager` ;
   **changer un rôle** est l'une des deux seules actions strictement OWNER. Un ADMIN ne peut pas se
   promouvoir, ce qui est précisément l'intérêt de la distinction.
4. **Le portail de facturation n'est pas gardé par un rôle** — voir §5.6, la raison est structurelle.

### 5.4 Rôle projet (`ProjectRole`)

> **▶ Corrigé le 24/07/2026.** La version précédente décrivait deux rôles, `MANAGER` et `MEMBER`.
> **`MANAGER` n'existe pas** dans l'enum, et le troisième rôle — `VIEWER` — était absent alors qu'il
> porte la seule restriction d'écriture du modèle.

```java
public enum ProjectRole { LEAD, MEMBER, VIEWER }   // core/enums/ProjectRole.java
```

| Rôle | Droits | Effet |
|---|---|---|
| `LEAD` | Contribue **et** administre le projet | Peut archiver le projet (`assertCanManageProject`) |
| `MEMBER` | Contribue | Lecture et écriture |
| `VIEWER` | **Lecture seule** | `canWrite` renvoie faux, **même sur un projet public** |

Un OWNER/ADMIN du workspace a un accès complet à tous les projets, y compris privés.

### 5.5 Second axe — visibilité du projet (`ProjectVisibilityGuard`)

**C'est cette garde, et non le rôle workspace, qui décide de l'accès aux issues.** Elle croise la
visibilité du projet (public/privé) avec le rôle projet, selon le modèle « dépôt » de GitHub et Linear.

```java
// core/service/ProjectVisibilityGuard.java — source unique du contrôle d'accès au contenu projet
canView(project, userId)   // public OU membre du projet OU OWNER/ADMIN du workspace
canWrite(project, userId)  // OWNER/ADMIN partout ; sinon membre non-VIEWER ; sinon projet public
```

Cette garde n'est pas réservée aux issues : elle est consommée par `ProjectService`, `IssueService`,
`PageService` et `CycleService`. **Tout ce qui appartient à un projet passe par elle** — c'est le point
qui rend le modèle cohérent, et c'est aussi pourquoi la matrice du §5.3 ne peut pas répondre « ✅ » à
« lire une page » sans préciser de quel projet il s'agit.

**Trois propriétés de sécurité à retenir :**

1. **Un projet privé invisible renvoie `404`, jamais `403`.** Répondre « interdit » confirmerait
   l'existence du projet et de son nom. `assertCanWrite` appelle d'ailleurs `assertCanView` **en
   premier** : on ne discute jamais des droits d'écriture sur un objet dont l'appelant n'a pas le droit
   de connaître l'existence.
2. **`VIEWER` reste en lecture seule même sur un projet public.** Un rôle explicite l'emporte sur
   l'ouverture du projet.
3. **Un non-membre peut contribuer à un projet public.** L'absence de rôle n'est pas un refus : dans ce
   modèle, l'ouverture est le défaut et la restriction un acte délibéré.

Les vues agrégées (analytique, workflows) ne sont **pas masquées** aux non-gestionnaires : elles sont
restreintes par `viewableProjectIds`. Deux collaborateurs ouvrent donc la même page et y lisent des
chiffres différents, chacun réduit à son propre périmètre.

### 5.6 Facturation : hors de l'axe des rôles du workspace

Depuis le 23/12/2026, l'abonnement est porté par **l'équipe** du service en ligne (`organizations`), et seul son
propriétaire (le membre `OWNER`) ouvre Checkout et le portail de Stripe : la personne dont la carte paie est celle
dont le compte porte l'équipe. Un admin ou un membre de l'équipe ne paie pas et ne gère pas l'abonnement ; les rôles
du workspace n'y jouent aucun rôle. La quantité facturée est le nombre de sièges, 2 au moins et jamais moins que les
membres de l'équipe ([[Systeme_Paiement_Stripe]], partie A).

> **Avant le 16/10/2026** (facturation V1, retirée par ADR-016) : l'abonnement était porté par le compte utilisateur
> (`BillingController`, `subscriptionRepository.findByUserId`), sans garde de rôle, et la quantité était le nombre de
> membres distincts des workspaces du compte.

> ⚠️ **Conséquence à assumer devant un jury** : la question « qui peut résilier l'abonnement ? » a pour
> réponse « le titulaire du compte », et non « le propriétaire du workspace ». Les deux coïncident dans
> l'usage nominal, puisque c'est le créateur du workspace qui souscrit.

---

## 6. Flux OTP — inscription et réinitialisation

**L'OTP n'intervient jamais au login.** Il sert à deux flux, pas un seul — l'enum `OtpType` en déclare
trois, dont un inutilisé :

| `OtpType` | Utilisé ? | Où |
|---|:--:|---|
| `EMAIL_VERIFICATION` | ✅ | Inscription et renvoi de code (`AuthService.register`, `resendOtp`) |
| `PASSWORD_RESET` | ✅ | Mot de passe oublié (`AuthService.forgotPassword`, vérifié dans `resetPassword`) |
| `TWO_FACTOR_AUTH` | ❌ | **Valeur d'enum inutilisée** — la 2FA passe par un TOTP applicatif (RFC 6238), pas par l'OTP e-mail (voir ci-dessous) |

> **▶ Corrigé le 24/07/2026.** Ce paragraphe affirmait « uniquement à l'inscription ». La
> réinitialisation de mot de passe manquait. Le point importe pour l'analyse de risque : c'est un second
> chemin par lequel un code à usage unique circule par courriel.
>
> **▶ MAJ 28/08/2026 — la 2FA EST implémentée (TOTP applicatif).** La valeur d'enum `TWO_FACTOR_AUTH`
> reste inutilisée car la double authentification **ne passe pas par l'OTP e-mail** : elle repose sur un
> **TOTP RFC 6238 géré par l'application** (secret chiffré dans `user_two_factor`, migration `V79`), via
> `TwoFactorService` + `TotpService`. Elle est **exigée à la connexion par mot de passe**
> (`AuthService.login` renvoie `twoFactorRequired=true` sans émettre de token tant que le code n'est pas
> fourni), activable par utilisateur (`GET/POST /api/users/me/2fa[/setup|/confirm]`, dialog QR côté front),
> avec verrouillage anti-brute-force. Elle ne gate PAS le login social (chemin OAuth). Le cycle de vie du
> code OTP e-mail (distinct) est décrit dans [[Diagramme_Etats_UML]] §7.
>
> **▶ Corrigé le 22/12/2026** : le login social passe aussi par le 2FA, qui demande le code TOTP au retour du
> fournisseur (§2.5).

### 6.1 Inscription : le compte naît au code (22/12/2026)

```
1. POST /api/auth/register { email, password, firstName, lastName, challengeToken }
   └─▶ défi anti-robot, puis verrou de l'adresse (OtpService.lockAddress)
   └─▶ adresse libre ? (requireFreeAddress) ; sinon : adresse déjà utilisée, se connecter
   └─▶ OtpVerification { email, code, expiresAt: now+15min }, sans user_id ni keycloak_id (V137)
   └─▶ e-mail du code ; aucun compte n'est créé, ni dans Keycloak ni dans TaskForce

2. POST /api/auth/verify-otp { email, otpCode, password, firstName, lastName }
   └─▶ OtpService.verifyOtp : code + TTL (15 min, 5 essais) ; sinon InvalidCode
   └─▶ un compte Keycloak remplaçable (voir plus bas) est supprimé
   └─▶ KeycloakService.createUser(email, password, firstName, lastName)
   └─▶ User.save() (adresse en minuscules) + workspace initial + e-mail de bienvenue
   └─▶ si la création échoue : le compte Keycloak est supprimé, la transaction revient
       en arrière et le code reste valable

3. Compte prêt, PAS de tokens émis ici
   └─▶ le front redirige vers /auth/login (cf. [ADR-011])
```

Le mot de passe de l'étape 1 ne sert qu'à une instance sans vérification d'e-mail (§6.3), et le prénom salue la
personne dans l'e-mail du code : le front garde le mot de passe et le nom, et les envoie avec le code.

- **Recommencer** : tant que le code n'est pas tapé, l'inscription peut repartir de l'étape 1, avec un autre mot de
  passe ou un autre nom. Chaque demande envoie un nouveau code, et les codes en attente pour l'adresse passent
  `EXPIRED`. `POST /api/auth/resend-otp` renvoie un code à une adresse qui en a déjà reçu un.
- **Côté front**, l'inscription en attente est gardée dans l'onglet avec son mot de passe (`sessionStorage`,
  `lib/auth/register-storage.ts`) : elle s'efface à toute connexion réussie et une heure après sa dernière
  écriture. Rouverte, la page du code n'en demande pas d'autre si un code est parti il y a moins de 15 minutes ;
  « Resend code » en envoie un. Une connexion essayée pendant qu'une inscription attend dans l'onglet ramène à la
  page du code.
- **Comptes déjà dans Keycloak** : un compte qu'une inscription peut remplacer (`AuthService.replaceable` : adresse
  non confirmée, compte actif, sans lien d'annuaire `federationLink`, jamais utilisé dans TaskForce) laisse sa
  place à la personne qui tape le bon code, à ce moment-là seulement ; aucun travail de nuit ne l'efface. Un compte
  désactivé ou relié à un annuaire reste en place, et l'inscription répond que l'adresse est déjà utilisée.

**Preuve** : `AuthService.register()`, `verifyOtpAndCompleteRegistration()` (retourne `authData = null`),
`replaceable()` · migrations `V6__otp_verifications.sql` et `V137__sign_up_code_before_the_account.sql`, qui lève
la contrainte `check_otp_has_identifier` posée en `V3` : une ligne d'`otp_verification` peut ne porter que
l'adresse, sans `user_id` ni `keycloak_id`.

### 6.2 Limites des codes

Les mêmes pour l'inscription et le mot de passe oublié : un seul endroit les vérifie (`OtpService`).

| Règle | Valeur |
|---|---|
| Code | 6 chiffres, valable 15 minutes |
| Essais par code | 5 ; après cinq codes faux, il passe `EXPIRED` et il faut en demander un autre |
| Codes envoyés | 5 par heure et par adresse ; au-delà, le refus dit combien de minutes attendre |
| Adresse | lue sans majuscules, comme Keycloak l'écrit : une boîte, une limite |
| Demandes simultanées | une à la fois par adresse (`tryLockAddress`, un verrou PostgreSQL pris sans attendre) : une autre est refusée et invitée à réessayer. Le même verrou couvre la création du compte, à l'inscription comme à la première connexion (§2.5) |
| Code refusé | toujours la même phrase : le code est faux ou ne vaut plus rien, en demander un autre. L'essai reste compté : `OtpService.InvalidCode` n'annule pas la transaction (`noRollbackFor`) |
| Code de l'application d'authentification (TOTP) | 5 codes faux par quart d'heure et par compte, puis le refus dit d'attendre 15 minutes, à la connexion par mot de passe comme au retour de GitHub ou Google (`TwoFactorService`) |
| Par adresse IP | `register`, `verify-otp`, `resend-otp`, `forgot-password`, `reset-password`, `login` et `oauth/2fa` : 10 requêtes par minute (`RateLimitFilter`) |

### 6.3 Sans serveur de courrier, et le compte qui n'est pas prêt

- **Une instance sans SMTP** coupe la vérification d'adresse (`taskforce.signup.email-verification`, variable
  `SIGNUP_EMAIL_VERIFICATION=false`) : l'étape 1 crée le compte tout de suite, sans code, avec le mot de passe et le
  nom saisis. « Mot de passe oublié » répond que la réinitialisation par e-mail n'est pas disponible sur l'instance,
  et renvoie à un administrateur. Les comptes y naissent confirmés. GitHub et Google n'y créent pas plus de compte
  qu'ailleurs, et le premier lien vers un compte s'y confirme par son mot de passe (§2.5).
- **Un compte qui n'est pas prêt** (Keycloak refuse d'ouvrir la session parce qu'une étape du compte reste à faire,
  ou l'adresse n'est pas confirmée) le dit au bon mot de passe seulement (`AuthService.whatIsMissing`) :

| Cas | Ce que dit la connexion |
|---|---|
| Compte qu'une inscription peut remplacer | confirmer l'adresse en s'inscrivant avec elle |
| Avec un serveur de courrier | réinitialiser le mot de passe : « mot de passe oublié » complète un prénom ou un nom manquant (le prénom par le début de l'adresse, le nom par « - »), change le mot de passe, confirme l'adresse et ferme les sessions ouvertes |
| Sans courrier, avec prénom, nom et adresse confirmée | demander à un administrateur de réinitialiser le mot de passe |
| Sans courrier, dans les autres cas | demander à un administrateur de finir de préparer le compte |

`SELF_HOSTING.md` liste ce qu'un compte préparé dans la console Keycloak doit avoir : un prénom, un nom, **Email
verified** allumé, et un mot de passe posé avec **Temporary** éteint. Ce compte s'ouvre une première fois par son mot
de passe, qui reste ; GitHub ou Google s'y relient ensuite (§2.5).

### 6.4 En ligne : la réinitialisation du service est la seule

Le royaume `taskforce-prod` (`keycloak/realms/prod/taskforce-prod-realm.json`), celui du service en ligne, coupe la
réinitialisation propre à Keycloak (`resetPasswordAllowed: false`) : un mot de passe oublié passe par le code envoyé
par e-mail (`forgot-password` puis `reset-password`, §6.2). `Cloud - Service check` vérifie que la page de Keycloak
répond 400.

---

## 7. StompAuthInterceptor — WebSocket

Les connexions WebSocket STOMP sont authentifiées à la commande `CONNECT` via le **même
`JwtDecoder` RS256** (injecté) — elles bénéficient donc automatiquement de la migration OIDC :

```java
// shared/config/StompAuthInterceptor.java
private final JwtDecoder jwtDecoder;   // = décodeur RS256 Keycloak
// ...
Jwt jwt = jwtDecoder.decode(authorization.substring(7)); // valide signature + issuer
// principal injecté dans la session STOMP ; sinon connexion rejetée
```

Un client STOMP sans token Keycloak valide est rejeté avant de pouvoir s'abonner à un topic.

**Au-delà du `CONNECT`, chaque `SUBSCRIBE` est autorisé par canal** (fix **H2**, TF-RT-AUTH-CHANNELS) : un
client authentifié ne peut plus s'abonner au flux d'un autre tenant en énumérant des ids. `StompAuthInterceptor`
reste mince et délègue la lecture en base à `RealtimeAuthorizationService` :

| Canal | Règle d'abonnement |
|---|---|
| `/topic/notifications.{userId}` | l'abonné **doit être** ce `userId` |
| `/topic/projects.{projectId}` | l'abonné **doit voir** le projet (`ProjectVisibilityGuard` : public / membre / OWNER-ADMIN) |
| `/topic/projects.{projectId}.analysis` | même règle : les workflows d'analyse IA du projet (depuis le 31/10/2026) |
| `/topic/analysis.{workspaceId}` | **retiré le 31/10/2026**, tout abonnement est refusé : ouvert à tout membre de l'espace, il montrait le nom des projets privés et la question du modèle |

Un abonnement non autorisé est refusé (frame `ERROR`), sans révéler l'existence de la ressource.
**Preuve** : `StompAuthInterceptor`, `RealtimeAuthorizationService`, `StompAuthInterceptorTest`.

---

## 8. Gestion des secrets

| Secret | Stockage | Variable d'env |
|---|---|---|
| Keycloak client secret | Variable d'env | `KEYCLOAK_CLIENT_SECRET` |
| Keycloak admin password | Variable d'env | `KEYCLOAK_ADMIN_PASSWORD` |
| Stripe secret key | `.env.cloud` du serveur (`.env.dev` sur un poste), posée par le CEO, mode test d'abord | `STRIPE_SECRET_KEY` |
| Stripe webhook secret | idem ; sur un poste, celui que `stripe listen` affiche | `STRIPE_WEBHOOK_SECRET` |
| Prix de l'offre Équipe (identifiants, pas des secrets) | idem | `STRIPE_PRICE_TEAM_MONTHLY`, `STRIPE_PRICE_TEAM_YEARLY` |
| DB password | Variable d'env | `POSTGRES_PASSWORD` |
| Clé de signature des licences (service en ligne) | `.env.cloud` du serveur, tirée sur place par `ops/cloud/license-key.sh`, copie dans le gestionnaire de mots de passe | `TF_LICENSE_SIGNING_KEY` (ou `TF_LICENSE_SIGNING_KEY_FILE`) |

> **▶ Depuis [ADR-011]** : plus de `JWT_SECRET` (le backend ne signe plus rien ; la validation
> repose sur la clé **publique** JWK de Keycloak). Aucun secret en dur dans le code
> (`application.yml` → `${VAR:default_dev_only}` ; les défauts ne servent qu'en dev local).

---

## 9. Pré-requis de déploiement (post-migration)

- Le realm Keycloak doit **inclure le claim `email`** dans l'access token (scope `email`, actif par
  défaut) — sinon `JwtIdentityResolver` échoue.
- Le client Keycloak doit autoriser le **grant `password`** (Direct Access Grants activé).
- `application-prod.yml` : `spring.security.oauth2.resourceserver.jwt.issuer-uri` / `jwk-set-uri`
  pointant sur le realm de prod.
- **Cookie de refresh** : `auth.refresh-cookie.secure=true` en prod (HTTPS) ; `SameSite=Lax` suppose
  `app.*` et `api.*` sur le même site (eTLD+1).
- **Login social** : les fournisseurs `github`/`google` configurés comme *Identity Providers* du realm par
  `ops/kc-setup.sh` (la règle du premier lien, §2.5), avec l'URL de rappel du front enregistrée sur le client
  Keycloak.

---

> 🔗 Voir aussi : [[Sécurité]] — [[Spec_API_OpenAPI]] §1.2 — [[Journal_Decisions_ADR]] (ADR-003, **ADR-011**)
> — [[Diagrammes_Sequence_UML]] §1 (inscription OTP) §2 (login) — [[Threat_Model_STRIDE]] — [[PSSI]]

**Dernière mise à jour :** 27/12/2026 · **Version :** 1.4 (un fournisseur ne crée jamais de compte, le premier lien vers un compte se confirme, l'état de la connexion externe est lié au navigateur) · **Projet :** Taskforce
