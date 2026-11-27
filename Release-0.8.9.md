# Version 0.8.9

- **Annulation d'envoi différée (*Undo Send*)** : file d'envoi différée sur 5 s (`undoSend.ts`) avec annulation avant exécution JMAP et envoi immédiat (`flushNow`).
- **Fils de discussion & tâches (`JSCalendar`)** : sélection du dernier message non lu pour répondre dans un fil, cumul des pièces jointes par fil et bascule/filtrage d'avancement des tâches (`threadHelpers.ts`).
- **Qualité & tests** : 11 suites Vitest (32 tests) et tests Go `httptest` sur les routes `/api/auth/logout` et `/api/jmap/session`.
