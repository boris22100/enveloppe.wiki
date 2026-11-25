# Enveloppe — Wiki (v0.8.0)

Webmail et suite collaborative légère (Messagerie, Contacts, Calendrier, Filtres Sieve, Sécurité) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** et un frontend **Svelte** en **PWA**.

## Nouveautés v0.8.0
* **Calendrier & récurrences JSCalendar** : expansion des occurrences (`daily`, `weekly`, `monthly`, `yearly`, `interval`, `count`, `until`, `recurrenceOverrides`) et glisser-déposer d'événements d'un jour à l'autre dans la vue mois.
* **Messagerie & recherche JMAP** : recherche serveur `Email/query` (`searchEmails`), glisser-déposer d'e-mails vers les dossiers de la barre latérale, retrait individuel des pièces jointes et bandeau d'images externes bloquées.
* **Bilingue FR/EN, version dynamique & backend** : module `i18n` maison FR/EN (`0` dépendance) avec basculeur `FR | EN`, endpoint `/api/version` avec repli `__APP_VERSION__`, et extraction des handlers HTTP vers `backend/internal/httpapi`.
