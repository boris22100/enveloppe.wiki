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
  * *Plus d'actions* : *Exporter en `.eml`*, *Imprimer*, **⚡ *Créer un filtre*** (ouvre l'éditeur Sieve pré-rempli avec l'expéditeur du message).
* **Lecture sécurisée** : assainissement HTML via **DOMPurify** et affichage dans une `<iframe>` sandboxée bloquant les images distantes par défaut.

---

## 3. Filtres serveur (Sieve)

Accessible depuis l'onglet **`⚡ Filtres`** dans le rail de gauche, l'éditeur Sieve repose sur le protocole standard **JMAP Sieve (RFC 9661)** : vos règles sont stockées et exécutées directement par votre serveur Stalwart dès la réception des messages, même lorsque votre navigateur est fermé.

### Gestion multi-scripts
* La colonne de gauche liste l'ensemble de vos scripts Sieve enregistrés sur le serveur.
* Cliquez sur **`+ Script`** pour créer un nouveau script nommé (ex. *enveloppe*, *vacances*, *tri-pro*).
* Un seul script peut être **actif** (`● Actif`) à la fois sur Stalwart : utilisez le bouton **`▶` / `⏸`** pour basculer le script actif ou **`🗑️`** pour supprimer un script (avec confirmation).

### Mode 🧩 Règles visuelles
* **Conditions** : combinez une ou plusieurs conditions (*Si TOUTES les conditions sont vraies* ou *Si AU MOINS UNE condition est vraie*) sur :
  * **De (`From`)**, **À / Cc (`To`, `Cc`)**, **Objet (`Subject`)** ou un **En-tête personnalisé** (ex. `List-Id`) avec les opérateurs *contient*, *est exactement* ou *correspond à (`*`, `?`)*.
  * **Taille du message** (*dépasse* ou *est inférieur à*, ex. `5M`, `500K`).
* **Actions** : enchaînez une ou plusieurs actions sur les messages correspondants :
  * 📁 *Déplacer vers le dossier* (liste synchronisée avec vos dossiers et sous-dossiers JMAP).
  * 📭 *Marquer comme lu* (`\Seen`).
  * ★ *Ajouter aux favoris* (`\Flagged`).
  * ↪️ *Transférer à l'adresse* (`redirect`).
  * 🚫 *Rejeter avec message* (`reject`).
  * 🛑 *Arrêter les règles suivantes* (`stop`).
* **Répondeur automatique (Absence / Vacances)** : activez l'extension RFC 5230 `vacation` en un clic en précisant la fréquence d'envoi en jours, l'objet et le texte de réponse.

### Mode `</>` Code Sieve (façon SievePad)
* **Éditeur complet** avec numérotation des lignes, coloration syntaxique temps réel et indentation par tabulation (`Tab`).
* **Modèles prêts à l'emploi** en un clic : *Trier les newsletters*, *Notifications auto-lues*, *Répondeur d'absence*, *Transfert avec copie locale*.
* Si un script contient des instructions Sieve avancées (`elsif`, `envelope`, `regex`, variables...), Enveloppe les détecte et vous invite à éditer le code brut afin de ne rien écraser.

### Validation et sauvegarde
* **✓ Valider la syntaxe** : envoie le script à Stalwart (`SieveScript/validate`) pour vérifier sa validité avant toute mise en production.
* **💾 Enregistrer sur Stalwart** : pousse le script sur le serveur (`SieveScript/set`) et l'active automatiquement s'il s'agit de votre script courant.

---

## 4. Contacts et Calendrier

### Contacts (JSContact)
* Classement alphabétique automatique et recherche instantanée (nom, email, téléphone).
* Ajout, suppression (avec modale de confirmation) et **import / export** aux formats **vCard (`.vcf`)** et **JSON**.

### Calendrier (JSCalendar)
* Vues **Mois**, **Semaine** et **Jour**.
* Clic direct sur un jour ou une plage horaire pour créer un **Événement** (avec invitations iMIP par email), une **Tâche** ou un **Anniversaire** (récurrence annuelle).
* Clic sur un élément existant pour consulter ses détails ou le supprimer (avec modale de confirmation).
* **Import / Export** aux formats **iCalendar (`.ics`)** et **JSON**.

---

## 5. Thèmes, Accessibilité, PWA et raccourcis

### Thèmes d'affichage (BoWiz, Sombre, Clair)
* Cliquez sur l'icône de thème (`🌊` / `🌙` / `☀️`) dans le rail latéral gauche pour basculer instantanément entre :
  * **BoWiz** : charte pétrole et vert menthe d'origine.
  * **Sombre** : tons ardoise neutres avec accent vert menthe.
  * **Clair** : surfaces claires douces adaptées aux environnements lumineux.
* Le thème choisi est mémorisé automatiquement dans le navigateur.

### Accessibilité (`a11y`) & Ergonomie
* Panneaux flottants arrondis, typographie lisible et zones d'action élargies.
* Navigation clavier prise en charge avec indicateur de focus visible (`focus-visible`) et rôles/labels ARIA sur les formulaires, menus et boîtes de dialogue.

### Onglet Sécurité (`🛡️`)
* **Changement de mot de passe** directement via Stalwart (avec déconnexion immédiate par sécurité).
* **Mots de passe d'application** : création et révocation de mots de passe dédiés pour vos clients tiers (IMAP, CalDAV, CardDAV).

### Installation PWA & Notifications Push
* **PWA** : installez Enveloppe depuis le navigateur (Chrome, Edge, Brave, Safari iOS/macOS) pour l'ouvrir dans sa propre fenêtre.
* **Web Push (`🔔`)** : activez les notifications temps réel depuis le rail latéral (découverte automatique de la clé VAPID exposée par Stalwart).

#### Recherche, filtres et fils de discussion (v0.7.10)
* Utilisez la barre de recherche pour filtrer instantanément par expéditeur, objet ou aperçu.
* Basculez les filtres rapides **Non lus**, **📎 PJ** et **Fils** (regroupement par conversation avec sélecteur de messages dans le lecteur).

### Répondre, transférer et signatures par compte
* Depuis le lecteur de message, utilisez **Répondre**, **Tous** ou **Transférer** pour pré-remplir destinataires, objet et citation.
* Configurez la **Signature de messagerie** par compte dans l'onglet **Sécurité (`🛡️`)** : elle est insérée automatiquement dans vos nouveaux messages et réponses.

## Raccourcis clavier

| Touche | Action |
| :---: | :--- |
| `C` | Nouveau message |
| `E` | Archiver le message ouvert |
| `R` | Répondre au message ouvert |
| `A` | Répondre à tous |
| `F` | Transférer le message ouvert |
| `Suppr` | Supprimer le message ouvert (avec confirmation) |
| `Échap` | Fermer la modale ou le menu contextuel |

### Thèmes et écran de connexion (v0.7.10)
* Trois thèmes disponibles : **BoWiz**, **Sombre** et **Clair**.
* L'écran de connexion affiche la mention *Enveloppe par BoWiz* ainsi que l'accès direct aux **Mentions légales** et à la **Politique de confidentialité**.

## Nouveautés d'usage (v0.7.10)

* **Barre latérale** : reste ouverte par défaut après connexion ; vous pouvez la replier à tout moment (préférence conservée localement).
* **Écran de connexion** : accès direct aux **Mentions légales** et à la **Politique de confidentialité**.
* **Contacts** :
  * Cliquez sur une adresse e-mail pour ouvrir immédiatement la fenêtre **Nouveau message** avec le destinataire renseigné.
  * Cliquez sur l'icône crayon (`✏️`) sur la ligne d'un contact pour éditer ses informations.
* **Calendrier** :
  * Renseignez un ou plusieurs participants (séparés par des virgules) lors de la création d'un événement pour envoyer automatiquement un e-mail avec `invitation.ics` (`METHOD:REQUEST`).
  * La suppression d'un événement ayant des participants déclenche l'envoi d'un e-mail d'annulation avec `invitation.ics` (`METHOD:CANCEL`).
