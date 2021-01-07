* Paterne de la métaclasse

> La classe Vol a beaucoup de responsabilités différentes. Elle viole un principe important de la conception orientée objet: forte cohésion.
>
> Un _VolGenerique_ décrit une fois pour toutes des propriétés qui seront identiques pour de nombreux vols réels.
>
> La classe _Vol_ correspond à ce qui touche aux réservations(dateDépart - dateArrivée).
>
> Si des vols sont annulées ou supprimés, l'instance de _VolGénérique_ ne serra pas éffacée !
>
> Une compagnie à la possibilité d'ouvrir et fermé un Vol. Dans ce cas c'est le Vol daté qui est concerné et pas le vol générique.Ainsi Une relation supplémentaire est nécessaire entre _Vol_ et _CompagnieAerienne_.
>
> Pour ce il faut:
>
> *  Répartir les attributs, les opérations et les associations de l'ancienne classe _Vol_ entre les deux classes _VolGenerique_ et _Vol_.
>
> *  Ajouter une association de "1-*" décrit entre _VolGenerique_ et _Vol_.

![Répartition des responsabilités entre VolGenerique et Vol](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/08-repartition%20des%20responsabilit%C3%A9%20Vol-VolG%C3%A9n%C3%A9rique.png)

> Pattern de la métaclasse ou pattern "Type-Exemplaire" -> partage des responsabilités:
>
> On a une classe XX qui possède trop de responsabilités, dont certaines ne sont pas propres à chaque instances.
>
> On répartit les propriétés sur une nouvelle classe TypeXX et sur la classe XX. On les relie par une association "*-1".
>
> La classe TypeXX est qualifiée de "métaclasse" car elle contient des des informations qui décrivent la classe XX.
>
> Paterne utile pour modéliser les livres d'une bibliothèque.
>
> La classe Livre serait la métaclasse (attributs : date de parution, ISBN, nombre de pages ... ).
>
> La classe ExemplaireLivre jouerait quant à elle le rôle de la classe XX avec un attribut état(neuf, moyen...)et une association vers Adhérent.



 