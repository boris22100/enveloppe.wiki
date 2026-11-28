# CI/CD : Qualité, Sécurité, Green IT & Accessibilité

Le workflow `.github/workflows/docker.yml` valide chaque push (`main`, tags `v*`) et pull request avant toute publication multi-architecture (`linux/amd64`, `linux/arm64`) sur `ghcr.io` :

1. **Go (`go-checks`)** : `go vet ./...`, `go test -race ./...` et `govulncheck ./...`.
2. **Frontend, Green IT & A11y (`frontend-green-it-a11y`)** : `svelte-check`, `tsc --noEmit`, 34 tests Vitest (12 fichiers) et suite E2E Playwright, contrôle du budget taille de `frontend/dist` et audit accessibilité Lighthouse CI (`>= 90%`).
3. **Docker, Green IT & Trivy (`docker-trivy-publish`)** : build local, contrôle de la taille de l'image finale, scan Trivy CLI (`CRITICAL`, `HIGH`, `--ignore-unfixed`) puis push `ghcr.io`.
