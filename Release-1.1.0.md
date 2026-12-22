# Notes de version — v1.1.0

Durcissement sécurité complet issu de l'audit interne (points **E1 à E9** et mesures transverses) :

- **Anti-SSRF & Anti-DNS-Rebinding (E1)** : `ALLOWED_JMAP_SERVERS` obligatoire (`*` et vide refusés), `net.Dialer.Control` bloquant les IP non publiques sur HTTP et SSE, épinglage *same-origin* des URLs de session JMAP.
- **Durcissement OIDC (E2, E4)** : endpoints `authorization`/`token` contraints au domaine de l'issuer ; `OIDC_CLIENT_SECRET` interdit sans `OIDC_ISSUER` fixe.
- **Anti-CSRF (E3)** : démarrage OIDC restreint à `POST`, contrôle `Sec-Fetch-Site` / `Origin` sur les mutations.
- **Confidentialité & limites HTTP (E5, E6)** : réinitialisation de `allowImages` à chaque changement d'e-mail, `MaxBytesReader` par route, rate-limit par IP et `TRUSTED_PROXY_CIDRS` pour valider `X-Forwarded-*`.
- **Messagerie & Sieve (E7, E8, E9)** : vérification des `methodResponses` avant suppression de brouillon, support multi-destinataires et *Répondre à tous* excluant vos identités, protection anti-écrasement des scripts Sieve avancés.
- **Sécurité CI & secrets** : rejet des valeurs d'exemple dans `SESSION_SECRET` / `OIDC_CLIENT_SECRET`, épinglage par SHA des GitHub Actions et permissions minimales.
