# Version 0.9.3

- **Tests d'intégration Go (`httptest`)** : validation de `/api/jmap/session` avec session/cookie chiffré et mock JMAP ainsi que de `/api/auth/oidc/config` dans `backend/internal/httpapi/handlers_test.go`.
- **Budget CI (`dist/`)** : vérification de la taille du build frontend (`<= 1500 KiB`) dans `.github/workflows/docker.yml`.
