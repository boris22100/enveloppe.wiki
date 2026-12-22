# Sécurité & Sobriété

## Durcissement intégré (`v1.1.1`)

- **Isolation du conteneur** : image **`FROM scratch`** (~10 Mo, `0` paquet OS, `0` CVE OS, sans shell), utilisateur non-root (`65532:65532`), système de fichiers `read_only: true`, `no-new-privileges:true`, `cap_drop: ALL`.
- **Sessions chiffrées sans état** : identifiants et jetons OAuth2 (`access_token` / `refresh_token`) chiffrés en **AES-GCM** dans un cookie `HttpOnly`, `Secure`, `SameSite=Lax`. Les secrets d'exemple (`.env.example`) sont refusés au démarrage.
- **Anti-SSRF & Anti-DNS-Rebinding** :
  - `ALLOWED_JMAP_SERVERS` obligatoire (valeur vide et joker `*` refusés au démarrage).
  - `net.Dialer.Control` sur les clients HTTP et SSE bloquant loopback, RFC 1918, link-local (`169.254.0.0/16`, `fe80::/10`), CGNAT (`100.64.0.0/10`), ULA (`fc00::/7`) et NAT64 sur les IP résolues.
  - Épinglage *same-origin* des URLs de session JMAP (`apiUrl`, `downloadUrl`, `uploadUrl`, `eventSourceUrl`) et non-propagation de `Authorization` sur redirection cross-domain.
- **Durcissement OIDC & Anti-CSRF** :
  - `OIDC_CLIENT_SECRET` exige `OIDC_ISSUER` et les endpoints `authorization`/`token` doivent appartenir au même hôte que l'issuer.
  - Démarrage OIDC en `POST`, garde CSRF (`Sec-Fetch-Site` / `Origin`) sur toutes les mutations et `Content-Type: application/json` vérifié.
- **Résilience & limites HTTP** : `http.MaxBytesReader` par route, `ReadHeaderTimeout` / `ReadTimeout`, rate-limit par IP sur l'authentification et la découverte OIDC (avec `TRUSTED_PROXY_CIDRS` explicite).
- **Confidentialité des e-mails** : assainissement HTML via **DOMPurify**, rendu dans une `<iframe>` sandboxée et blocage des images distantes réinitialisé à chaque changement de message.
- **Observabilité sans fuite** : `LOG_LEVEL=debug` trace le diagnostic OIDC/Stalwart sans jamais écrire de mots de passe, secrets ou jetons bruts.

## Audits sécurité, Green IT & accessibilité

- **Toolchain & vulnérabilités** : **Go 1.27.5** (`0` vulnérabilité `govulncheck`), **0** CVE `HIGH`/`CRITICAL` sur Trivy, **0** secret détecté par Gitleaks, actions GitHub épinglées par SHA, SBOM et signature Cosign.
- **Green IT** : image finale **~10 Mo** (`FROM scratch`, multi-arch `amd64`/`arm64`), **~10 MiB** de RAM au repos, **~417 Ko** d'assets frontend (`dist/`, budget CI strict `<= 2 MiB`).
- **Accessibilité (A11y)** : audit Lighthouse CI vérifié à chaque build (`>= 90 %`, dernière mesure complète : `99` Performance / `100` Accessibilité / `100` Bonnes pratiques).
