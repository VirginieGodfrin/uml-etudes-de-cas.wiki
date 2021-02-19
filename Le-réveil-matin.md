### Diagramme d'état simple

le réveil matin simplifié:

* Alarme sur "on" ou "off"
* Quand l'heure courante devient égale à l'heure d'alarme, le réveille sonne sans s'arrêter
* On peut interrompre la sonnerie

![diagramme d'état préliminaire du réveille matin](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/02-SD-r%C3%A9veil%20matin.png)

> le passage de l'état _Armé_ à l'état _Sonnerie_ est déclenché par une transition due à un changement interne, représenté au moyen du mot-clé _When._

> Le retour de l'état Sonnerie à l'état Armé ne s'effectue que sur un événement utilisateur.

### Activité finie et transition automatique

* la sonnerie du réveil s'arrête d'elle même au bout d'un certain temps.

Pour ce on ajoute une activité durable _sonner_ à l'état _Sonnerie_ et une transition automatique en sortie de cet état.

![diagramme d'état complété du réveille-matin](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/03-SD-r%C3%A9veil%20matin.png)

**Activité continue ou finie - transition automatique**

> Une activitée durable à l'interieur d'un état peut être:
>
> Continue: elle ne cesse que lorsqu'un évènement fait sortir l'objet de l'état;
>
> Finie: Elle peut être interrompue par un évènement, mais elle cesse de toute façon d'elle même après un certain temps, ou quand une certaine condition est remplie.
>
> Une transition automatique ou transition de complétion d'une activitée finie est représentée sans nom d'état ni mot-clé.

### Diagramme de contexte statique

![diagramme de contexte statique étendu](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/04-SCD-reveil%20matin.png)




