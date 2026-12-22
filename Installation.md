# 🚀 Installation

## Prérequis

- **Docker** et **Docker Compose** (`amd64` ou `arm64`, compatible Raspberry Pi).
- Un serveur de messagerie compatible **JMAP** (ex. **Stalwart Mail Server**).
- Un **reverse-proxy HTTPS** (Traefik, Nginx, Caddy, Pangolin...) : requis pour les cookies `Secure`, l'installation PWA et OIDC.

---

## 1. Installation sans SSO

Ce mode ne demande aucune configuration OAuth côté serveur mail : les utilisateurs se connectent avec leur **adresse email** et un **mot de passe d'application** (ou leur mot de passe de compte).

### Étape 1 — Récupérer les fichiers

```bash
mkdir -p ~/enveloppe && cd ~/enveloppe
curl -O [https://raw.githubusercontent.com/boris22100/enveloppe/main/docker-compose.yml](https://raw.githubusercontent.com/boris22100/enveloppe/main/docker-compose.yml)
curl -O [https://raw.githubusercontent.com/boris22100/enveloppe/main/.env.example](https://raw.githubusercontent.com/boris22100/enveloppe/main/.env.example)
```

### Étape 2 — Créer le fichier `.env`

```bash
cp .env.example .env
sed -i "s/remplace_moi_par_une_chaine_aleatoire_longue/$(openssl rand -hex 32)/" .env
```

Éditez `.env` avec vos valeurs (`ALLOWED_JMAP_SERVERS` est obligatoire et refuse `*`, `SESSION_SECRET` refuse les valeurs d'exemple) :

```env
PUBLIC_APP_URL=[https://webmail.mondomaine.fr](https://webmail.mondomaine.fr)
SESSION_SECRET=<cle_aleatoire_64_caracteres_hex>
ALLOWED_JMAP_SERVERS=mail.mondomaine.fr
```

### Étape 3 — Démarrer le conteneur

```bash
docker compose up -d
```

Le conteneur écoute sur le port interne `8080`, lié par défaut à `127.0.0.1:8089` dans `docker-compose.yml`. Adaptez le port et le réseau Docker (`proxy-net`) à votre infrastructure.

---

## 2. Installation avec SSO (OIDC)

Enveloppe détecte automatiquement `/.well-known/openid-configuration` sur votre serveur JMAP (ou sur `OIDC_ISSUER`) et authentifie les utilisateurs en **Authorization Code + PKCE (`S256`)** avec rafraîchissement automatique des jetons.

Suivez les étapes 1 et 2 ci-dessus, puis choisissez votre mode OIDC dans `.env` :

- **Mode CIMD (recommandé sur Stalwart)** : ajoutez `OIDC_USE_CIMD=true` dans `.env`, puis activez CIMD côté Stalwart (voir [Configuration — Mode CIMD](Configuration#3-configuration-avec-sso--mode-cimd-stalwart)).
- **Mode client OAuth classique** : laissez `OIDC_USE_CIMD` désactivé (le `client_id` par défaut est `enveloppe`), puis créez le client dans Stalwart (voir [Configuration — Client OAuth classique](Configuration#4-configuration-avec-sso--client-oauth-classique)).
- **Fournisseur OIDC externe (Authentik, Keycloak...)** : renseignez `OIDC_ISSUER`, `OIDC_CLIENT_ID` et si besoin `OIDC_CLIENT_SECRET` (voir [Configuration — OIDC externe](Configuration#5-configuration-avec-fournisseur-oidc-externe-oidc_issuer)).

Démarrez ensuite (ou redémarrez) le conteneur :

```bash
docker compose up -d
```

---

## 3. Reverse-proxy et portail SSO frontal

### Sans portail SSO frontal (Traefik, Nginx, Caddy)

Transférez le trafic HTTPS de `https://webmail.mondomaine.fr` vers `http://enveloppe:8080` (ou `http://127.0.0.1:8089`). Enveloppe gère nativement ses en-têtes de sécurité (`CSP`, `HSTS`, `X-Frame-Options`, `Referrer-Policy`) et la compression Gzip.

Pour que le rate-limit par IP et la détection `X-Forwarded-Proto` utilisent l'adresse réelle des clients derrière votre reverse proxy, renseignez le CIDR de votre réseau proxy dans `.env` :

```env
TRUSTED_PROXY_CIDRS=172.18.0.0/16
```

### Avec portail SSO frontal (Pangolin, Authelia, Authentik...)

Si votre reverse-proxy place un portail d'authentification devant l'URL d'Enveloppe, créez des règles de contournement (*bypass* / accès public) pour ces deux routes :

- `/manifest.webmanifest` : requis pour que le navigateur installe la PWA sans erreur CORS.
- `/oauth-client.json` *(uniquement si `OIDC_USE_CIMD=true`)* : requis pour que Stalwart puisse lire le document de métadonnées client d'Enveloppe.

---

## 4. Mise à jour

Tant que `SESSION_SECRET` reste inchangé dans `.env`, les sessions utilisateurs survivent à la mise à jour :

```bash
cd ~/enveloppe
docker compose pull && docker compose up -d
```
