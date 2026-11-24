# ✉️ Enveloppe — Documentation

**Enveloppe** est un webmail **PWA** ultraléger et 100 % **JMAP** (*Messagerie, Filtres Sieve RFC 9661, Contacts JSContact, Calendrier JSCalendar*), conçu pour **Stalwart Mail Server** et compatible multi-serveurs.

## Points clés

* **Backend Go *stateless* (BFF)** : aucun volume Docker, aucune base de données intermédiaire. Vos emails, règles Sieve, contacts et agendas restent exclusivement sur votre serveur mail.
* **Sécurité & Accessibilité** : sessions chiffrées en **AES-GCM** dans un cookie `HttpOnly` / `Secure` (`SameSite=Lax`), image Distroless `nonroot` en lecture seule (`read_only: true`), validation anti-SSRF, en-têtes HTTP durcis (`CSP`, `HSTS`, `X-Frame-Options`), focus clavier visible et 3 thèmes (**BoWiz**, **Sombre**, **Clair**).
* **Sobriété numérique (Green-IT)** : image multi-arch (`linux/amd64` et `linux/arm64`) d'environ **9,95 Mo**, empreinte mémoire d'environ **8,04 Mio de RAM** (`0,00 %` CPU au repos) et compression Gzip native.

## Guides disponibles

1. **[Installation](Installation)** : déploiement Docker Compose sans SSO ou avec OIDC/SSO, et exposition HTTPS derrière un reverse-proxy ou un portail SSO.
2. **[Configuration](Configuration)** : référence complète du fichier `.env`, configuration Stalwart avec ou sans SSO (mode CIMD zéro-config, pré-enregistrement avec logo, ou client OAuth classique).
3. **[Utilisation](Utilisation)** : gestion multi-comptes, dossiers et sous-dossiers, éditeur de filtres serveur Sieve, contacts, calendrier, thèmes, accessibilité et installation PWA.

* **Ergonomie v0.6.1** : recherche et filtres rapides (*Non lus*, *PJ*), fils de discussion, *Répondre / Répondre à tous / Transférer* (`R` / `A` / `F`) et signatures par compte.

* **v0.6.1** : refonte UI inspirée d'AdGuard Home 1.0, thèmes **BoWiz**, **Sombre** et **Clair**, écran de connexion centré avec *Mentions légales* et *Politique de confidentialité*, et sous-menu *Déplacer vers* aligné dynamiquement.
