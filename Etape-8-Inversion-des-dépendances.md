l'inversion de dépendance:
Nous avons deux classes A & B reliées reliées par une association unidirectionnelle de A vers B.

**A appartient au package P1.**
**B appartient au package P2.**

Nous souhaitons inverser les dépendances entre P1 et P2 sans déplacer les classes A et B.
Pour ce Il faut il faut créer **une interface I implémentée par B et reliée à A**.
**L'interface I serra placée dans le package P1 avec la classe A.**

**P1::I est en relation avec P1::A et est implémentée par P2::B**

***

La contrainte: Le package Vols doit dépendre du package Réservation, et non l'inverse.

La solution: 

![Ajout d'une interface pour inverser la dépendance](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/10-diagramme%20package%20et%20interface.png)

L'inversion des dépendances est un problème classique de conception objet. On le résout généralement en introduisant une classe abstraite - Interface. 





