# Enveloppe — Wiki (`v0.10.4`)

Webmail et suite collaborative légère (**Messagerie**, **Contacts**, **Calendrier**, **Filtres Sieve**, **Sécurité**) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** et un frontend **Svelte** en **PWA**.

## Nouveautés récentes (`v0.8.7` → `v0.10.4`)

- **Calendrier & invitations `.ics`** : extraction `DTEND;TZID=...`, `ORGANIZER`, `ATTENDEE` (`PARTSTAT`), `EXDATE`, normalisation des fuseaux `TZID` (IANA & alias Windows), réponse rapide (`METHOD:REPLY` : *Accepter*, *Peut-être*, *Refuser*) envoyée par e-mail JMAP à l'organisateur et sélection de plage horaire par glisser-déposer.
- **Messagerie, brouillons & clavier** : sauvegarde automatique *debounced* (2 s) avec synchronisation serveur JMAP (`$draft`), sélection clavier (`x`, `Shift+J`, `Shift+K`), aperçu intégré des pièces jointes (images, PDF sandboxé, texte brut) et recherche serveur `Email/query`.
- **Lecteur HTML sombre** : assombrissement adaptatif des fonds clairs inline (`hex`, `rgb()`, `rgba()`, `hsl()`) dans `buildSandboxedEmailDoc`.

## Notes de version
- [Version 0.10.4](Release-0.10.4)
- [Version 0.10.3](Release-0.10.3)
- [Version 0.8.9](Release-0.8.9)
- [Version 0.8.8](Release-0.8.8)
- [Version 0.8.7](Release-0.8.7)
- **v0.9.0** : ciblage du dernier message non lu et cumul des pièces jointes dans les fils (`threadHelpers.ts` / `App.svelte`), sélecteur de récurrence et durée d'événement dans le calendrier (`CalendarView.svelte`).
- **v0.9.1** : mise à jour de contact via JMAP `ContactCard/set` (`updateContact`) et autocomplétion des destinataires dans le compositeur (`App.svelte`).
- **v0.9.2** : file d'attente hors-ligne (`outbox.ts`) avec rejeu automatique au retour réseau et barre d'actions flottante en sélection multiple (`App.svelte`).
- **v0.9.3** : tests d'intégration Go `httptest` (`JMAP` / `OIDC`) et contrôle du budget de taille `frontend/dist` en CI.
- **v0.9.4** : alignement sur `0.9.4` et injection dynamique de version (`APP_VERSION` / `-ldflags`) dans `Dockerfile` et `.github/workflows/docker.yml`.
