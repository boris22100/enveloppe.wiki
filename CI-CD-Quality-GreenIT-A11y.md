# CI/CD : Qualité, Sécurité, Green IT & Accessibilité

Le workflow `.github/workflows/docker.yml` (dont toutes les actions tierces sont épinglées par SHA avec permissions minimales) valide chaque push (`main`, tags `v*`) et pull request avant toute publication multi-architecture (`linux/amd64`, `linux/arm64`) sur `ghcr.io` :

1. **Go (`go-checks`, Go 1.27.5)** : `go vet ./...`, `go test -race ./...` et `govulncheck ./...`.
2. **Frontend, Green IT & A11y (`frontend-green-it-a11y`)** : `svelte-check` (TypeScript 7 + `@sveltejs/ts-content-mapper`), `tsc --noEmit --runExternalCode`, **42 tests Vitest** (13 fichiers), suite E2E **Playwright**, contrôle du budget taille de `frontend/dist` (`<= 2 MiB`) et audit accessibilité **Lighthouse CI** (`>= 90 %`).
3. **Docker, Green IT, Trivy & Supply Chain (`docker-trivy-publish`)** : build multi-stage `FROM scratch`, contrôle de la taille de l'image finale (`<= 50 MiB`), scan Trivy CLI (`CRITICAL`, `HIGH` bloquants), génération SBOM, signature **Cosign** *keyless* et publication sur `ghcr.io`.
