# Enveloppe — Wiki (`v1.1.1`)

Webmail et suite collaborative légère (**Messagerie**, **Contacts**, **Calendrier**, **Filtres Sieve**, **Sécurité**) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** (`FROM scratch`) et un frontend **Svelte 5** en **PWA**.

## Nouveautés récentes (`v1.0.0` → `v1.1.1`)

- **Observabilité & diagnostic OIDC (`v1.1.1`)** : logs structurés `log/slog` pilotés par `LOG_LEVEL` (`debug|info|warn|error`) et `LOG_FORMAT` (`text|json`) pour diagnostiquer les flux **Authentik / Keycloak → Enveloppe → Stalwart** sans jamais journaliser de secrets, et montée en **Go 1.27.5**.
- **Durcissement sécurité complet (`v1.1.0`)** : `ALLOWED_JMAP_SERVERS` obligatoire (joker `*` refusé), garde anti-DNS-rebinding (`net.Dialer.Control`), épinglage *same-origin* des URLs de session JMAP, `OIDC_CLIENT_SECRET` lié à `OIDC_ISSUER`, garde CSRF (`Sec-Fetch-Site` / `Origin`) + `POST /api/auth/oidc/start`, rate-limit par IP (`TRUSTED_PROXY_CIDRS`), plafonds de taille par route et réinitialisation de l'affichage des images distantes à chaque changement d'e-mail.
- **Fiabilité messagerie & Sieve (`v1.1.0`)** : vérification stricte des réponses JMAP lors de l'envoi (sans perte de brouillon), découpage multi-destinataires et *Répondre à tous* filtrant vos identités, et verrouillage de l'éditeur Sieve en mode Code dès qu'une directive avancée non représentable est détectée.
- **Calendrier, invitations `.ics` & productivité (`v1.0.0`)** : recette 60/60 validée, réponses iMIP (`METHOD:REPLY`), normalisation `TZID`, brouillons auto-synchronisés (`$draft`), *Undo Send* (5 s), *Outbox* hors-ligne et thème par message (*Auto / Clair / Sombre*).

## Notes de version
- [Version 1.1.1](Release-1.1.1) — Go 1.27.5, logs structurés `LOG_LEVEL`/`LOG_FORMAT` et CI TypeScript 7
- [Version 1.1.0](Release-1.1.0) — Audit sécurité (E1–E9), durcissement SSRF/CSRF/OIDC & fiabilité messagerie/Sieve
- [Version 0.10.4](Release-0.10.4) · [Version 0.10.3](Release-0.10.3) · [Version 0.9.4](Release-0.9.4) · [Version 0.8.9](Release-0.8.9) · [Version 0.8.8](Release-0.8.8) · [Version 0.8.7](Release-0.8.7)
