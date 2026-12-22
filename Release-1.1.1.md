# Notes de version — v1.1.1

- **Toolchain Go 1.27.5** : montée dans `backend/go.mod`, épinglage `golang:1.27.5-alpine` dans le `Dockerfile` et mise à jour des workflows CI (correction des failles stdlib `GO-2026-7037` à `7052`).
- **Logs structurés (`log/slog`)** : ajout des variables `LOG_LEVEL` (`debug|info|warn|error`, défaut `info`) et `LOG_FORMAT` (`text|json`, défaut `text`) avec diagnostic détaillé du flux OIDC (**Authentik / Keycloak → Enveloppe → Stalwart**) sans jamais journaliser de secrets ni de jetons.
- **CI TypeScript 7** : ajout de `@sveltejs/ts-content-mapper` et `svelte-check` épinglés dans `frontend/package.json`, configuration `contentMappers` dans `tsconfig.json` et passage sur `tsc --noEmit --runExternalCode`.
- **Docker Compose** : liaison par défaut sur `127.0.0.1:8089:8080`.
