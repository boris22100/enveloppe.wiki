# Version 0.8.7

- **Brouillons** : sauvegarde *debounced* sur 2 s (`draftDebounce.ts`) et reprise directe depuis la liste (*Reprendre le brouillon*).
- **Raccourcis clavier** : module dédié `keyboardShortcuts.ts` (`j`/`k`, `r`, `e`, `/`, `?`) avec tests unitaires Vitest.
- **Calendrier & ICS** : normalisation des fuseaux `TZID` (IANA et alias Windows courants) et génération de réponses `METHOD:REPLY` (`PARTSTAT=ACCEPTED|TENTATIVE|DECLINED`).
- **Rendu HTML sombre** : ajustement de `buildSandboxedEmailDoc` dans `sanitize.ts` pour les blocs et textes clairs.
- **Qualité & tests** : 9 suites Vitest (30 tests), `svelte-check`, `tsc --noEmit`, `vite build` et tests `httptest` Go sur `internal/httpapi`.
