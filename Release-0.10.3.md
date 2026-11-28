# Notes de version — v0.10.3

- **Thème par message (`MailReader.svelte`)** : sélecteur *Auto / Clair / Sombre* accessible dans l'en-tête de lecture, actif sur le rendu HTML et sur le texte brut.
- **TypeScript strict** : activation de `strict: true` dans `frontend/tsconfig.json`, validée par `svelte-check`, `tsc --noEmit` et `Vitest` (34 tests).
- **Suite E2E Playwright** : validation des flux critiques (messagerie, calendrier, résilience hors-ligne) contre le binaire Go embarquant le frontend.
