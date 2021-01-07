* Un client peut réserver un ou plusieurs vols, pour des passagers différents.
* Une réservation concerne un seul vol et un seul passager.
* Une réservation peut être annulée ou confirmé.

***

* Distinction entre concepts _Client_ et _Passager_
> 
> Le concept client est fondamentale pour les aspect facturation et comptabilité, alors que le concept de passager est plus utile pour les aspects liées au vol lui-même.
>
> Nous avons besoin de stocker des instances persistantes de passagers, même s'ils n'ont pas tous de réservation à l'instant courant.
>
>Pour l'application qui gère l'embarquement, un passager a une et une seule réservation, mais ici il faut prévoir "0..*".

![modélisation complète des phrases 4 et 5](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/06-phrase%204-5%20Vol-Reservation-Passager%20.png)

* Alternative aux phrases 4 et 5

![modélisation alternative des phrases 4 et 5](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/6b-phrase%204-5%20Vol-Passager-Reservation-Client.png)