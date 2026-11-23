# 📖 Utilisation

## 1. Connexion et multi-comptes

1. Choisissez un libellé de compte (ex. *Perso*, *Pro*), une couleur, puis saisissez l'URL de votre serveur JMAP (`https://mail.mondomaine.fr`).
2. Si le serveur expose OIDC, le badge **`OIDC détecté`** et le bouton **`Continuer avec OIDC (SSO)`** apparaissent automatiquement. La connexion classique par adresse mail + mot de passe d'application reste disponible juste en dessous.
3. Cliquez sur **`+`** dans le rail de gauche pour ajouter d'autres comptes (sur le même serveur ou sur des serveurs différents) et basculer de l'un à l'autre en un clic.

---

## 2. Messagerie et dossiers

### Dossiers et sous-dossiers
* **Arborescence complète** : affiche les dossiers système, les sous-dossiers imbriqués, les compteurs de non-lus et le quota de stockage serveur.
* **Icônes rapides au survol** (sur chaque dossier et sous-dossier) :
  * `✓` **Marquer comme lu(s)** : marque tous les messages non lus du dossier et de ses sous-dossiers comme lus (traitement JMAP par lots).
  * `🗑️` **Vider / Supprimer** : vide la **Corbeille**, supprime définitivement les **Indésirables** ou supprime un dossier personnalisé (toujours après confirmation).
* **Barre d'actions en en-tête** : accès direct en haut de la liste des messages aux boutons *Marquer comme lu(s)*, *Vider la corbeille*, *Supprimer les indésirables* ou *Supprimer le dossier*.
* **Menu contextuel (clic droit sur un dossier)** : *Marquer comme lu(s)*, *Vider la corbeille* / *Supprimer les indésirables*, *Nouveau sous-dossier*, *Renommer*, *Supprimer le dossier*.

### Messages
* **Menu contextuel (clic droit sur un email)** :
  * *Archiver*, *Supprimer* (avec modale de confirmation), *Marquer comme lu / non lu*.
  * *Déplacer vers* (sous-menu de l'arborescence complète).
  * *Marquer comme favori*, *Signaler comme indésirable*.
  * *Plus d'actions* : *Exporter en `.eml`*, *Imprimer*.
* **Lecture sécurisée** : assainissement HTML via **DOMPurify** et affichage dans une `<iframe>` sandboxée bloquant les images distantes par défaut.

---

## 3. Contacts et Calendrier

### Contacts (JSContact)
* Classement alphabétique automatique et recherche instantanée (nom, email, téléphone).
* Ajout, suppression (avec modale de confirmation) et **import / export** aux formats **vCard (`.vcf`)** et **JSON**.

### Calendrier (JSCalendar)
* Vues **Mois**, **Semaine** et **Jour**.
* Clic direct sur un jour ou une plage horaire pour créer un **Événement** (avec invitations iMIP par email), une **Tâche** ou un **Anniversaire** (récurrence annuelle).
* Clic sur un élément existant pour consulter ses détails ou le supprimer (avec modale de confirmation).
* **Import / Export** aux formats **iCalendar (`.ics`)** et **JSON**.

---

## 4. Sécurité, PWA et raccourcis

### Onglet Sécurité (`🛡️`)
* **Changement de mot de passe** directement via Stalwart (avec déconnexion immédiate par sécurité).
* **Mots de passe d'application** : création et révocation de mots de passe dédiés pour vos clients tiers (IMAP, CalDAV, CardDAV).

### Installation PWA & Notifications Push
* **PWA** : installez Enveloppe depuis le navigateur (Chrome, Edge, Brave, Safari iOS/macOS) pour l'ouvrir dans sa propre fenêtre.
* **Web Push (`🔔`)** : activez les notifications temps réel depuis le rail latéral (découverte automatique de la clé VAPID exposée par Stalwart).

### Raccourcis clavier

| Touche | Action |
| :---: | :--- |
| `C` | Nouveau message |
| `E` | Archiver le message ouvert |
| `Suppr` | Supprimer le message ouvert (avec confirmation) |
| `Échap` | Fermer la modale ou le menu contextuel |
