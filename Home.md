# Enveloppe — Wiki (v0.7.10)

Webmail et suite collaborative légère (Messagerie, Contacts, Calendrier, Filtres Sieve, Sécurité) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** et un frontend **Svelte** en **PWA**.

## Nouveautés & garanties v0.7.10
* **Sécurité & durcissement** : blocage SSRF des plages privées RFC1918 (`10.0.0.0/8`, `172.16.0.0/12`, `192.168.0.0/16`) et IPv6 privées (`IsPrivate()`), CSP stricte (`script-src 'self'`), conteneur `nonroot` (`65532`) avec `ReadOnlyRootfs: true`, 0 secret Gitleaks et 0 vulnérabilité `govulncheck` / `npm audit` / Trivy (`CRITICAL`, `HIGH`)[cite: 3, 4].
* **Tests & CI** : validation TypeScript (`tsc --noEmit`), tests unitaires Vitest (`ics`, `sieveGenerator`) et tests Go (`TestIsSafeExternalURL` et `crypto/vault_test.go`) exécutés automatiquement en CI[cite: 3, 4].
* **Calendrier (.ics) & filtres Sieve** : suppression du double envoi et du code mort dans `CalendarView.svelte`, `SEQUENCE` sur `CANCEL`, retour d'erreur visible en cas d'échec d'annulation `.ics`, et éditeur visuel compatible avec les scripts Sieve Stalwart (`# Rule:`, `fileinto :mailboxid`, `@metadata`)[cite: 3, 4].
* **Ergonomie, Green IT & accessibilité** : version `v0.7.10` affichée en haut à gauche, `aria-label` sur les champs fichiers masqués, 0 warning Svelte A11y, image `distroless` de **9,97 Mo** et **6,63 MiB** de RAM au repos (`0,00 %` CPU)[cite: 3, 4].
