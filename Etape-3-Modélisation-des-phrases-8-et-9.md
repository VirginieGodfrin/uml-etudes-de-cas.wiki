* Un vol peut comporter des escales dans des aéroports.
* Une escale a une heure d'arrivée et une heure de départ.

> Il est clair qu'une escale a lieu dans un et un seul aéroport, et qu'un aéroport peut servir à plusieurs escales. De même, un aéroport peut servir de départ ou d'arrivée à plusieurs vols.
>
> Une escale peut donc appartenir à deux vols différents, en particuliers quand ces vols sont "imbriqués".
>
> * L'association entre Vol et Escale est une agrégation (elle est partageable)
> * Les escales sont ordonnées par rapport au vol.

![modélisation complète des phases 8 et 9](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/05-phrase%208-9-%20Vol%20-%20Aeroport%20-%20Escale.png)

> Considérons la notion d'escale comme un troisième rôle joué par un aéroport par rapport à un vol.
>
> Les attributs dateDepart et heureDepart appartiennent à l'association Vol-depart et que dateArrivee et heureArrivee appartiennent à l'association Vol-arrivee.
>
> On obtient trois classes d'associations.

![modélisation complète des phrases 8 et 9](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/05-b-%20phrase%208-9%20Vol-Aeroport-Escalle.png)




