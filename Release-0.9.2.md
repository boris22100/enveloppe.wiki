# Version 0.9.2

- **Outbox hors-ligne** : file d'attente persistante (`createOutboxStore` dans `frontend/src/lib/outbox.ts`) capturant les envois en cas d'indisponibilité réseau et les rejouant séquentiellement au retour en ligne.
- **Ergonomie mobile & sélection multiple** : barre d'actions flottante (`Archiver`, désélection rapide) en bas de fenêtre dès qu'une sélection est active, couplée à un badge discret hors-ligne / Outbox.
