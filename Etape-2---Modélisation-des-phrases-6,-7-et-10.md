* Un vol a un jour et une heure de départ, et un jour et une heure d'arrivée.
> Si l'on ne peut demander à un éléments que sa valeur, il s'agit d'un simple attribut.
>
> Si plusieurs questions s'appliquent à un élément il s'agit d'un objet qui possède lui-même plusieurs attributs.

![classe vol](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/03-phrase%206%20-%20Vol.png)

* Association multiples entre classes
> La notion d'aéroport est complexe; elle fait partie du "métier".
>
> Pour indiquer que les deux aéroports liés au vol sont ordonnés (l'arrivée après le départ), il est possible d'ajouter une contrainte {ordered} du côté Aéroport. Mais il existe une meilleure solution.
>
> **Le concept UML de rôle** s'applique parfaitement dans cette situation. La façon la plus précise de procéder consiste donc à créer deux associations entre les classes _Vol_ et _Aéroport_, chacune affectée d'un rôle différent avec une multiplicité égale à 1.

![modélisation phrase 6](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/04-phrase%206-vol-aeroport.png)

* Discussion sur les multiplicités - Chaque aéroport dessert une ou plusieurs villes.
> Par combien d'aéroports une ville est-elle désservie ?
> Si "desservir" vaut par exemple pour tout moyen de transport aérien se trouvant à moins de trente kilomètres, alors une ville peut être désservie par 0 ou plusieurs aéroports (multiplicité: *).
![modélisation phrase 10](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/04-b-phrase%2010.png)





