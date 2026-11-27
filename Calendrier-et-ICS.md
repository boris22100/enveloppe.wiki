# Calendrier & invitations `.ics` (`v0.8.8`)

## Comportement `.ics`
- **Création** : envoi d'un e-mail `Invitation : <Titre>` avec `invitation.ics` (`METHOD:REQUEST`, `SEQUENCE:0`) lorsque l'événement comporte des participants.
- **Modification** : mise à jour de l'événement avec `SEQUENCE` incrémentée et envoi d'un e-mail `Modification : <Titre>` (`METHOD:REQUEST`) aux participants, avec retour visuel d'état dans la modale d'édition.
- **Suppression** : envoi d'un e-mail `Annulation : <Titre>` avec `invitation.ics` (`METHOD:CANCEL`) si l'événement avait des participants.

## Réponse aux invitations `.ics` par e-mail
- Un bandeau s'affiche automatiquement sur les messages contenant une pièce jointe `.ics` / `text/calendar`, avec affichage de l'organisateur (`ORGANIZER`), de la liste des participants (`ATTENDEE` + `PARTSTAT`) et des exclusions (`EXDATE`).
- Les boutons **Accepter**, **Peut-être** et **Refuser** mettent à jour le calendrier JSCalendar local et expédient un courriel `METHOD:REPLY` (`reply.ics`) à l'organisateur via JMAP.
- Les fuseaux horaires `TZID` (IANA et alias Windows courants) sont normalisés automatiquement lors du parsing de `DTSTART` et `DTEND`.

## Ergonomie & persistance
- **Sélection de plage par glisser-déposer** : cliquez-glissez sur une plage horaire en vue journée pour ouvrir la modale de création pré-remplie avec l'heure de début et de fin.
- **Édition directe des participants** : badges avec retrait rapide en un clic et persistance des destinataires lors de l'enregistrement.
- **Bouton d'édition (`✏️`)** : accessible sur les événements en vues mois, semaine, journée et dans la modale de détail.
- **Persistance de la vue (`F5`)** : la vue active (`month`, `week` ou `day`) est mémorisée dans `localStorage` sous la clé `enveloppe_calendar_view_v1`.

## Suivi des tâches (`JSCalendar`)
- **Filtrage rapide** : sélecteur *Toutes*, *À faire* et *Terminées* dans l'en-tête du calendrier.
- **Bascule d'état** : bouton **Terminée / À faire** (et raccourci d'action en vue mois, jour et modale de détail) mettant à jour l'état de la tâche via `updateEvent`.

## Récurrence & durée à la création
- **Récurrence (`recurrenceRules`)** : sélection rapide *Aucune*, *Quotidienne*, *Hebdomadaire*, *Mensuelle* ou *Annuelle*.
- **Durée (`duration`)** : saisie en minutes (format ISO `PTnM` appliqué lors de l'enregistrement si différent de 60 min).
