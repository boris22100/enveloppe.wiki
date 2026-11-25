# Sécurité & Sobriété

## Audits sécurité, Green IT & accessibilité (v0.8.6)

* **Green IT** : image finale **9,52 Mo** (< 10 Mo), **~1,48 MiB** de RAM au repos, **412 Ko** d'assets frontend (`dist/`).
* **Sécurité** : **0** vulnérabilité `HIGH`/`CRITICAL` sur Trivy (Debian 12.15 & binaire Go), **0** secret détecté par Gitleaks, **0** vulnérabilité `govulncheck` et **0** vulnérabilité `npm audit` (production).
* **Accessibilité (A11y)** : **0** anomalie sur le contrôle statique des composants Svelte (boutons, images, champs de formulaire).

- **Lighthouse (v0.8.6)** : `99` Performance / `100` Accessibilité / `100` Bonnes pratiques.
