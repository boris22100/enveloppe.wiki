# Version 0.8.8

- **Calendrier & invitations `.ics`** : extraction `DTEND;TZID=...`, `ORGANIZER`, `ATTENDEE` (`PARTSTAT`), `EXDATE`, envoi automatique de réponse `METHOD:REPLY` par e-mail JMAP vers l'organisateur et sélection de plage par glisser-déposer dans `CalendarView`.
- **Messagerie, brouillons & clavier** : synchronisation serveur JMAP des brouillons (`$draft`), sélection clavier (`x`, `Shift+J`, `Shift+K`) avec extension d'intervalle et aperçu rapide des pièces jointes (images, PDF sandboxé, texte brut).
- **Lecteur HTML sombre** : détection et assombrissement des fonds clairs inline (`rgb()`, `rgba()`, `hsl()`) dans `buildSandboxedEmailDoc`.
