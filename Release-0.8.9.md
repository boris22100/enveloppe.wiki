# Version 0.8.9

- **Annulation d'envoi différée (*Undo Send*)** : file d'envoi différée sur 5 s (`undoSend.ts`) intégrée dans `App.svelte` avec bouton **Annuler** (réouverture du compositeur avec les champs conservés) ou envoi JMAP à l'échéance.
- **Calendrier & tâches (`JSCalendar`)** : filtre *Toutes / À faire / Terminées* et bouton de bascule *Terminée / À faire* sur chaque tâche (vue mois, vue jour et détail) dans `CalendarView.svelte`.
- **Fils de discussion & tests** : helpers de ciblage du dernier message non lu et cumul des pièces jointes (`threadHelpers.ts`), 11 suites Vitest (32 tests) et couverture HTTP Go (`httptest`) sur `/api/auth/logout` et `/api/jmap/session`.
