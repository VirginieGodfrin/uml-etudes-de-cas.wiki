### Modèle d'analyse complet de la réservation de vols

![modèle d'annalyse complet de reservation de vol](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/11-Mod%C3%A8le%20d'analyse%20complet%20r%C3%A9servation%20vols.png)

Nous ajoutons à ce modèle des voyage en bus
* Un voyage en bus a une ville de départ et une ville d'arrivée avec des dates et heures associées.
* Le trajet peut comporter des arrêtes dans des villes intermédiaires.
* Un client peut réservé un ou plusieurs Voyages, pour plusieurs passagers.

### Modèle du domaine de la réservation de voyages en bus

![modèle du domaine de la réservation de voyage en bus](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/12-mod%C3%A8le%20du%20domaine%20de%20voyages%20en%20bus.png)

Les deux modèles sont presques simailaires. 
* La notion d'aéroport n'a pas d'équivalent.
* La classe ville est directement associée à la classe VoyageEnBus.
La distinction entre Vol et VolGeneriques ne semble pas transportable, car les voyages en bus ne sont pas aussi réguliers et ne sont pas définis à l'avance.

### Optimisation de l'architecture logique

* Certaines classes sont communes aux deux modèles: Ville, Client, Passager.
* Certianes classes ont des points communs: ReservationBus et Reservation, InfosEscales et InfosArret.

> * Isoler les classes communes dans de nouveaux packages, afin de pouvoir les réutiliser.
> * Factoriser les propriétés communes dans des classes abstraites.

La classe Ville est très importante pour la description des vols et des voyages en bus. Il serait pertinent de l'isoler dans un package à part qui pourra être réutilisé à volonté, voire m^me qui pourra être acheté dans le commerce, avec sa déclinaison par pays... Afin que ce nouveau package soit vraiment un composant réutilisable, il ne faut pas qu'il dépende des packages applicatifs qui contiennent les classes Aéroport et VoyagesBus. -> **NAVIGABILITE DES ASSOCIATIONS**.
Les classes Client et Passager sont également communes aux deux types de réservations. Nous aurons donc intérêt à les isoler dans un nouveau package -> La classe abstarite Reservation et les deux classes Client et Passager sont isolées dans un nouveau package appelé Reservations.

* Isolation de la classe ville dans un nouveau package réutilisable
![Isolation de la classe ville dans un nouveau package reutilisable](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/13-isolation%20de%20la%20classe%20ville%20dans%20un%20package%20geographie.png)

* Identification du package réutilisable Géographie
![identification du package réutilisable Géographie](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/14-identification%20du%20package%20reutilisable%20geographie.png)

* Introduction de la classe abstraite Réservation par généralisation
![Introduction de la classe abstraite Réservation par généralisation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/15-Introduction%20de%20la%20classe%20abstraite%20Reservation%20par%20g%C3%A9n%C3%A9ralisation.png)





