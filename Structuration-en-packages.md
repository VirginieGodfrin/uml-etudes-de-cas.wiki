* Principes fondamentaux: Cohérence et indépendance.
1. **Cohérence** : Regrouper les classes proches d'un point de vue sémantique.

> **Critères de cohérences**:
>
> **Finalité**: Les classes doivent rendre des services de même nature aux utilisateurs.
>
> **Évolution**: On isole les classes réellement stable de celle qui vont évoluer au cours du projet et par la suite.
>
> **Cycle de vie des objets**: Ce critère permet de distinguer les classes dont les objets ont des durées de vie très différents.

2. **Indépendance** : Renforcer le recoupage initial en s'efforçant de minimiser les dépendances entre les packages.

***

**Deux Packages : Vols et Réservation (Voir livre).**

Le problème se situe à niveau de la classe Vol, la positionne t'on dans le package Vol ou le package Réservation ?

Si l'on souhaite privilégier le critère "durée de vie des objets", on la place dans Réservation. Les vols instanciés se rapprochant plus des réservations que des vols génériques.

Dans les deux cas on constate qu'au moins une association traverse la frontière entre les packages. **Si l'une de ces association est bidirectionnelle elle induit une dépendance mutuelle**. **Afin d'augmenter la modularité et l'évolutivité d'une application, les dépendances mutuelles ou cycliques doivent être réduites.**

***

**Si l'on place Vol dans le package Vols:**

Dans cette solution une seule relation traverse la frontière entre les packages: _Vol-Reservation_. Mais à elle toute seule, elle provoque une dépendance mutuelle.

> * Navigabilité et dépendance:
>
> Une association entre deux classes A et B permet par défaut de naviguer dans les deux sens entre des objets de la classe A et des objets de la classe B.
>
> Cependant, il est possible de limiter cette navigation à une seule des deux directions, pour éliminer une des deux dépendances induites par l'association. UML nous permet de représenter explicitement cette navigabilité en ajoutant une flèche sur l'association qui indique le seul sens possible.

**Afin d'éliminer une des deux dépendances nous allons privilégier un sens de navigation. Une réservation est d'office liée à un vol. Alors qu'un vol peut exister par lui même dépendamment de toute réservation.**

***

**Si l'on place Vol dans le package Réservations:**

Deux relations traversent les packages _Vol-CompagnieAérienne_ et_ Vol-VolGénérique_.
> Dans la relation _Vol-VolGénérique_ la navigabilité unique de fait de_ Vol_ vers _VolGénérique_.
>
> Dans la relation _Vol-CompagieAérienne_ La navigabilité est obligatoire de _CompagnieAerienne_ vers _Vol_ : "Un vol est ouvert à la réservation et refermé sur ordre de la compagnie."

**On se retrouve d'office avec deux associations navigables dans des sens différents. Ce qui impose une dépendance mutuelle entre les packages.**

***

**Solution**

![Diagramme de packages de la solution retenue](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/09-Diagrammes%20de%20package%20syst%C3%A8me%20de%20r%C3%A9servation%20de%20vols.png)





