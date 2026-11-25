# Calendrier & invitations `.ics` (v0.8.6)

## Comportement `.ics`
- **Création** : envoi d'un e-mail `Invitation : <Titre>` avec `invitation.ics` (`METHOD:REQUEST`, `SEQUENCE:0`) lorsque l'événement comporte des participants.
- **Modification** : mise à jour de l'événement avec `SEQUENCE` incrémentée et envoi d'un e-mail `Modification : <Titre>` (`METHOD:REQUEST`) aux participants, avec retour visuel d'état dans la modale d'édition.
- **Suppression** : envoi d'un e-mail `Annulation : <Titre>` avec `invitation.ics` (`METHOD:CANCEL`) si l'événement avait des participants.

## Ergonomie & persistance
- **Édition directe des participants** : badges avec retrait rapide en un clic et persistance des destinataires lors de l'enregistrement.
- **Bouton d'édition (`✏️`)** : accessible sur les événements en vues mois, semaine, journée et dans la modale de détail.
- **Persistance de la vue (`F5`)** : la vue active (`month`, `week` ou `day`) est mémorisée dans `localStorage` sous la clé `enveloppe_calendar_view_v1`.


## Réponse aux invitations `.ics` par e-mail (v0.8.6)
Un bandeau apparaît automatiquement sur les messages contenant une pièce jointe `.ics` / `text/calendar` : **Accepter** intègre directement l'événement dans le calendrier JSCalendar.
