# Version 0.9.1

- **Contacts (`JSContact`)** : mise à jour de contact via JMAP `ContactCard/set` (`updateContact` dans `contacts.ts`) avec conservation du repli REST dans `ContactsView.svelte`.
- **Compositeur** : autocomplétion des destinataires (`<datalist id="compose-to-suggestions">`) dérivée des expéditeurs présents dans les messages chargés (`App.svelte`).
