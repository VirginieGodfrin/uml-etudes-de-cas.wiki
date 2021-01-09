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


