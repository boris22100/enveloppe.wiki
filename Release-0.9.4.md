# Version 0.9.4

- **Injection dynamique de version** : résolution dynamique de la version (`APP_VERSION` / tag Git / `frontend/package.json`) dans `.github/workflows/docker.yml` et transmission via `ARG APP_VERSION` + `-ldflags "-X main.appVersion=..."` dans le `Dockerfile`, avec repli cohérent en `0.9.4` dans `backend/main.go`, `backend/internal/httpapi/router.go` et `frontend/package.json`.
