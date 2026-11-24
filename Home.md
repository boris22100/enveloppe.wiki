# Enveloppe — Wiki (v0.7.10)

Webmail et suite collaborative légère (Messagerie, Contacts, Calendrier, Filtres Sieve, Sécurité) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** et un frontend **Svelte** en **PWA**.

## Points clés de la v0.7.10
* **Barre latérale** ouverte par défaut après connexion, avec mémorisation de l'état et thèmes **BoWiz**, **Sombre** et **Clair**.
* **Contacts** : clic sur une adresse e-mail ouvrant *Nouveau message* pré-rempli, et bouton crayon (`✏️`) par ligne pour modifier un contact.
* **Calendrier** : génération et envoi automatique de `invitation.ics` (`METHOD:REQUEST`) à la création avec participants, et `METHOD:CANCEL` lors de la suppression d'un événement avec participants.
* **Sobriété & audits** : image `distroless` de **9,52 Mo**, **~1,48 MiB** de RAM au repos, **0** vulnérabilité `HIGH`/`CRITICAL` (Trivy), **0** fuite (Gitleaks), **0** alerte `govulncheck` / `npm audit` et **0** anomalie A11y statique.

## Évolutions v0.7.10
* **Interface Sieve modulaire** : extraction de `SieveRuleCard`, `SieveCodeEditor`, `SieveVacationCard`, `SieveTemplatesBar` et `SieveNewScriptModal`.
* **Accessibilité & sécurité** : association explicite des labels/interactions clavier, CSP stricte (`script-src 'self'`), garde SSRF et image `distroless` (< 10 Mo).
* **Tests & maintenance** : exécution des tests unitaires Go et frontend en CI, sans création automatique de PR Dependabot.

## Audit Sécurité, Green IT & Accessibilité (v0.7.10)
* **Sécurité** : 0 secret Gitleaks, 0 vulnérabilité `govulncheck` / `npm audit` / Trivy (`CRITICAL, HIGH`), conteneur `nonroot` (`65532`) + `ReadOnlyRootfs: true` et en-têtes de sécurité HTTP en place.
* **Green IT** : image de **9.97 MB** et empreinte mémoire d'environ **6.63 MiB** (`0.00%` CPU au repos).
* **Accessibilité (A11y)** : 0 warning Svelte A11y, 0 image sans `alt`, 0 bouton sans libellé et `aria-label` explicites sur les `<input type="file">` masqués.

## Nouveautés v0.7.10
* **Sécurité & tests** : blocage SSRF RFC1918 / IPv6 privé (`IsSafeExternalURL`), tests `crypto/vault_test.go`, `tsc --noEmit`, Vitest et tests Go en CI.
* **Calendrier (.ics) & Sieve** : fin du double envoi et du code mort dans `CalendarView.svelte`, `SEQUENCE` sur `CANCEL`, erreur d'annulation visible et prise en charge des règles Stalwart.
* **Interface & Green IT** : version `v0.7.10` en haut à gauche, `aria-label` sur les champs fichiers masqués et image `distroless` de **9,97 Mo**.
