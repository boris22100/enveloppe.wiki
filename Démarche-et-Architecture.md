# Démarche & Architecture

## Comment Enveloppe est construit (Humain + IA)

Par souci de transparence, nous tenons à expliquer clairement comment le code d'**Enveloppe** est produit et maintenu.

* **Développement** : le code (Go BFF + Svelte 5) est écrit et itéré avec **Gemini**, utilisé comme copilote technique pour explorer les specs JMAP/JSCalendar/JSContact/Sieve, structurer les composants et accélérer les phases de prototypage.
* **Revue & contre-expertise** : les évolutions et la qualité globale sont relues et challengées avec **Mistral Vibe** afin de croiser les regards, repérer les angles morts et renforcer la maintenabilité.
* **Pilotage humain** : aucune fonctionnalité n'est livrée « à l'aveugle ». La vision produit, les arbitrages de sécurité, la sobriété numérique et la recette manuelle complète sur une instance **Stalwart Mail Server** réelle restent entièrement portés à la main — et avec cœur.

Cette approche hybride est systématiquement encadrée par la CI : typage strict, tests unitaires et Playwright E2E, analyse de vulnérabilités (`govulncheck`, Trivy 0 CVE HIGH/CRITICAL), audit d'accessibilité Lighthouse, budgets de poids (bundle et image Docker) et signature d'image Cosign.

---

## Architecture technique

* **Backend BFF (Go)** : proxy léger et sans état vers Stalwart Mail Server (JMAP Mail, JSCalendar, JSContact, Sieve RFC 9661), gestion des sessions chiffrées en AES-GCM (`jmap_vault` `HttpOnly` / `Secure` / `SameSite=Lax`), flux OIDC + PKCE et protection anti-SSRF (`ALLOWED_JMAP_SERVERS`).
* **Frontend PWA (Svelte 5)** : interface réactive embarquée directement dans le binaire Go (`embed`), cache hors-ligne, file d'envoi différée (*Outbox*), notifications Push VAPID et rendu HTML isolé en iframe sandboxée.
* **Packaging & sobriété** : image multi-arch (`amd64`/`arm64`) basée sur `gcr.io/distroless/static-debian12:nonroot`, sans shell, exécutable en lecture seule (`read_only: true`), accompagnée d'un SBOM et d'une signature **Cosign** *keyless* vérifiable dans Rekor.
