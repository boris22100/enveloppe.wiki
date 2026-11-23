# ⚙️ Configuration

## 1. Variables d'environnement (`.env`)

| Variable | Obligatoire | Défaut | Rôle |
| :--- | :---: | :--- | :--- |
| `PUBLIC_APP_URL` | **Oui** | — | URL HTTPS publique de votre instance (sans `/` final), ex. `https://webmail.mondomaine.fr`. |
| `SESSION_SECRET` | **Oui** | — | Clé de chiffrement AES-GCM des cookies de session (`openssl rand -hex 32` recommandé). |
| `ALLOWED_JMAP_SERVERS` | Non | `*` | Liste des serveurs JMAP autorisés séparés par des virgules (`mail.dom1.fr,mail.dom2.fr`), ou `*` pour tout serveur externe. Les adresses locales (`localhost`, `127.0.0.0/8`, `::1`, `169.254.0.0/16`) sont systématiquement bloquées. |
| `OIDC_ISSUER` | Non | *(vide)* | URL de l'issuer OIDC externe (ex. Authentik, Keycloak) lorsque l'authentification n'est pas portée directement par le serveur JMAP. Son domaine est automatiquement autorisé. |
| `OIDC_USE_CIMD` | Non | `false` | Active le mode **Client ID Metadata Document** : utilise `https://<PUBLIC_APP_URL>/oauth-client.json` comme `client_id`. |
| `OIDC_CLIENT_ID` | Non | `enveloppe` | Force un `client_id` OAuth2 spécifique (prioritaire sur `OIDC_USE_CIMD`). |
| `OIDC_CLIENT_SECRET` | Non | *(vide)* | Secret pour un client OAuth confidentiel. À laisser vide pour PKCE public (recommandé). |

---

## 2. Configuration sans SSO

Aucune manipulation n'est requise dans Stalwart :

1. Vérifiez que JMAP est actif sur votre serveur mail (`https://mail.mondomaine.fr/.well-known/jmap`).
2. Laissez les variables `OIDC_*` commentées dans `.env`.
3. Restreignez si souhaité `ALLOWED_JMAP_SERVERS=mail.mondomaine.fr` pour limiter votre instance Enveloppe à votre propre serveur.
4. Sur la page de connexion, renseignez l'adresse du serveur, l'adresse email et un **mot de passe d'application** (recommandé si la 2FA est activée sur Stalwart).

---

## 3. Configuration avec SSO — Mode CIMD (Stalwart)

Enveloppe publie automatiquement son document d'identité OAuth sur `https://<PUBLIC_APP_URL>/oauth-client.json`.

### Activation rapide (zéro-config)

1. Dans `.env`, activez :
   ```env
   OIDC_USE_CIMD=true
   ```
2. Dans l'interface d'administration de Stalwart (**Settings → OAuth2 → Client Registration**), réglez **Client ID Metadata Documents** sur :
   * **`Same domain only`** *(recommandé)* : autorise Enveloppe s'il partage le même domaine racine que Stalwart (ex. `webmail.mondomaine.fr` et `mail.mondomaine.fr`).
   * **`Any HTTPS URL`** : autorise toute instance HTTPS externe.
3. Redémarrez Enveloppe (`docker compose up -d`).

### Afficher un logo et retirer le badge « Unverified application »

Par sécurité, Stalwart affiche tout client CIMD non pré-enregistré comme *Unverified application* avec un simple monogramme. Pour le marquer comme vérifié et afficher le logo d'Enveloppe :

1. Générez le logo SVG encodé en Base64 (`data:image/svg+xml;base64,...`) :
   ```bash
   printf '<svg xmlns="http://www.w3.org/2000/svg" viewBox="0 0 64 64"><rect width="64" height="64" rx="14" fill="#0D3A4D"/><rect x="12" y="18" width="40" height="28" rx="4" fill="none" stroke="#48B17F" stroke-width="4"/><path d="M14 21l18 14 18-14" fill="none" stroke="#48B17F" stroke-width="4" stroke-linecap="round" stroke-linejoin="round"/></svg>' | base64 -w 0 | sed 's/^/data:image\/svg+xml;base64,/'
   ```
2. Dans Stalwart (**Settings → OAuth2 → Create OAuth client**) :
   * **Client ID** : `https://webmail.mondomaine.fr/oauth-client.json`
   * **Description** : `Enveloppe`
   * **Client Secret** : *(laisser vide)*
   * **Redirect URIs** : `https://webmail.mondomaine.fr/api/auth/oidc/callback` puis cliquer sur **`+`**
   * **Logo** : coller la chaîne `data:image/svg+xml;base64,...` générée ci-dessus
   * **Allowed Scopes** : cocher **Mail**, **Contacts** et **Calendars**
   * **Allowed Grant Types** : laisser **Authorization code** et **Refresh token** cochés, puis cliquer sur **Create**.

*(Une fois pré-enregistré, vous pouvez même repasser **Client ID Metadata Documents** sur `Disabled` dans Stalwart : le client pré-enregistré continue de fonctionner.)*

---

## 4. Configuration avec SSO — Client OAuth classique

Si vous ne souhaitez pas utiliser CIMD :

1. Laissez `OIDC_USE_CIMD` absent ou à `false` dans `.env` (`client_id` par défaut : `enveloppe`).
2. Dans Stalwart (**Settings → OAuth2 → Create OAuth client**) :
   * **Client ID** : `enveloppe` (ou votre valeur `OIDC_CLIENT_ID`)
   * **Description** : `Enveloppe`
   * **Client Secret** : *(laisser vide pour PKCE public)*
   * **Redirect URIs** : `https://webmail.mondomaine.fr/api/auth/oidc/callback` puis **`+`**
   * **Logo** : *(optionnel)* chaîne `data:image/...`
   * **Allowed Scopes** : **Mail**, **Contacts**, **Calendars**
   * **Allowed Grant Types** : **Authorization code**, **Refresh token**

---

## 5. Configuration avec fournisseur OIDC externe (`OIDC_ISSUER`)

Lorsque Stalwart délègue la validation des jetons à un fournisseur d'identité tiers (**Authentik**, **Keycloak**, **Pocket ID**...), renseignez `OIDC_ISSUER` dans votre `.env` :

```env
OIDC_ISSUER=https://auth.mondomaine.fr/application/o/enveloppe/
OIDC_CLIENT_ID=<client_id>
OIDC_CLIENT_SECRET=<client_secret>
```

* La découverte s'effectue alors sur `<OIDC_ISSUER>/.well-known/openid-configuration` et le domaine de l'issuer est autorisé automatiquement, même lorsque `ALLOWED_JMAP_SERVERS` est restreint.
* **Côté fournisseur (ex. Authentik)** : déclarez l'URL de redirection `${PUBLIC_APP_URL}/api/auth/oidc/callback` et activez le scope `offline_access` pour permettre le renouvellement silencieux des jetons.
