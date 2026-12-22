# Démarche & Architecture

## Comment Enveloppe est construit (Humain + IA)

Par souci de transparence, nous tenons à expliquer clairement comment le code d'**Enveloppe** est produit et maintenu.

- **Développement** : le code (Go BFF + Svelte 5) est écrit et itéré avec **Gemini**, utilisé comme copilote technique pour explorer les specs JMAP/JSCalendar/JSContact/Sieve, structurer les composants et accélérer les phases de prototypage.
- **Revue & contre-expertise** : les évolutions et la qualité globale sont relues et challengées avec **Mistral Vibe** afin de croiser les regards, repérer les angles morts et renforcer la maintenabilité.
- **Pilotage humain** : aucune fonctionnalité n'est livrée « à l'aveugle ». La vision produit, les arbitrages de sécurité, la sobriété numérique et la recette manuelle complète (60/60 scénarios) sur une instance **Stalwart Mail Server** réelle restent entièrement portés à la main — et avec cœur.

Cette approche hybride est systématiquement encadrée par la CI : typage strict, tests unitaires et Playwright E2E, analyse de vulnérabilités (`govulncheck`, Trivy 0 CVE `HIGH`/`CRITICAL`), audit d'accessibilité Lighthouse, budgets de poids (bundle et image Docker), SBOM et signature d'image Cosign.

---

## Architecture technique

- **Backend BFF (Go 1.27.5+)** : proxy léger et sans état vers Stalwart Mail Server (JMAP Mail, JSCalendar, JSContact, Sieve RFC 9661), sessions chiffrées en AES-GCM (`jmap_vault` `HttpOnly` / `Secure` / `SameSite=Lax`), flux OIDC + PKCE, logs structurés `log/slog` (`LOG_LEVEL` / `LOG_FORMAT`) et protection anti-SSRF/anti-CSRF (`ALLOWED_JMAP_SERVERS` obligatoire, `net.Dialer.Control`, épinglage des URLs de session).
- **Frontend PWA (Svelte 5 + TypeScript 7)** : interface réactive embarquée directement dans le binaire Go (`go:embed`), file d'envoi différée (*Outbox* en `localStorage`), notifications Push VAPID et rendu HTML isolé en iframe sandboxée.
- **Packaging & sobriété** : image multi-arch (`amd64`/`arm64`) basée sur **`FROM scratch`** (binaire statique compilé avec `-tags timetzdata` + `ca-certificates`, zéro paquet OS, aucun shell, utilisateur non-root `65532:65532`, `read_only: true`), accompagnée d'un SBOM et d'une signature **Cosign** *keyless* vérifiable dans Rekor.
