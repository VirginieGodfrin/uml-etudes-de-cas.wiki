![Diagramme de cas d'utilisation préliminaire du GAB](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/03-Diagram%20de%20cas%20dutilisation%20pr%C3%A9liminaire%20de%20GAB.png)

***

### Généralisation entre acteurs
![Version plus sophistiquée du diagramme de cas d'utilisation préliminaire](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/04-Diagram%20de%20cas%20d'utilisation%20de%20GAB%20-%20version%20%C3%A9labor%C3%A9e.png)

UML permet de décrire une relation de généralisation / spécialisation entre acteurs;

***

### Acteurs secondaires

Lorsqu'un _Porteur de carte non client_ retire de l'argent il faut faire appel au _Système d'authorisation_ qui ferra appel au _SI de la banque du porteur_.
Lorsque un _Client de la banque_ retire de l'argent le GAB contacte directement le _SI de la banque_.

![version simple du diagramme de cas d'utilisation complété](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/05-Diagram%20de%20cas%20d'utilisation%20avec%20acteurs%20secondaires.png)

Une autre solution consiste à distinguer deux cas d'utilisation pour le retrait d'argent: _Retirer de l'argent_ et _Retirer de l'argent avec une carte de la banque_.

![version plus précise du diagramme de cas d'utilisation complété](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/06-Diagram%20de%20cas%20d'utilisation%20de%20GAB%20-%20pr%C3%A9cis.png)