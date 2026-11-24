# Enveloppe — Wiki (v0.7.2)

Webmail et suite collaborative légère (Messagerie, Contacts, Calendrier, Filtres Sieve, Sécurité) bâtie sur **JMAP** (Stalwart), un **BFF Go stateless** et un frontend **Svelte** en **PWA**.

## Points clés de la v0.7.2
* **Barre latérale** ouverte par défaut après connexion, avec mémorisation de l'état et thèmes **BoWiz**, **Sombre** et **Clair**.
* **Contacts** : clic sur une adresse e-mail ouvrant *Nouveau message* pré-rempli, et bouton crayon (`✏️`) par ligne pour modifier un contact.
* **Calendrier** : génération et envoi automatique de `invitation.ics` (`METHOD:REQUEST`) à la création avec participants, et `METHOD:CANCEL` lors de la suppression d'un événement avec participants.
* **Sobriété & audits** : image `distroless` de **9,52 Mo**, **~1,48 MiB** de RAM au repos, **0** vulnérabilité `HIGH`/`CRITICAL` (Trivy), **0** fuite (Gitleaks), **0** alerte `govulncheck` / `npm audit` et **0** anomalie A11y statique.

## Évolutions v0.7.2
* **Interface Sieve modulaire** : extraction de `SieveRuleCard`, `SieveCodeEditor`, `SieveVacationCard`, `SieveTemplatesBar` et `SieveNewScriptModal`.
* **Accessibilité & sécurité** : association explicite des labels/interactions clavier, CSP stricte (`script-src 'self'`), garde SSRF et image `distroless` (< 10 Mo).
* **Tests & maintenance** : exécution des tests unitaires Go et frontend en CI, sans création automatique de PR Dependabot.
