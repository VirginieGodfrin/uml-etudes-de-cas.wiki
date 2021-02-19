### Diagramme d'état simple

le réveil matin simplifié:

* Alarme sur "on" ou "off"
* Quand l'heure courante devient égale à l'heure d'alarme, le réveille sonne sans s'arrêter
* On peut interrompre la sonnerie

![diagramme d'état préliminaire du réveille matin](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/02-SD-r%C3%A9veil%20matin.png)

> le passage de l'état _Armé_ à l'état _Sonnerie_ est déclenché par une transition due à un changement interne, représenté au moyen du mot-clé _When._

> Le retour de l'état Sonnerie à l'état Armé ne s'effectue que sur un événement utilisateur.

