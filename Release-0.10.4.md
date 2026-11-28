# Notes de version — v0.10.4

- **Version dynamique (`APP_VERSION`)** : transmission systématique de la version aux étapes de build Frontend (Vite) et Backend (Go `-ldflags`) via le `Dockerfile` et GitHub Actions, corrigeant l'affichage `vdev`.
- **Publication multi-architecture** : image `ghcr.io/boris22100/enveloppe:0.10.4` (`linux/amd64` et `linux/arm64`) publiée et vérifiée.
