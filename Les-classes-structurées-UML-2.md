## Limitations de la relation de composition

* les voitures et les moteurs possèdent un moteur.
* Les voitures ont des roues.
* Les bateaux ont des hélices.
* Les moteurs sont composés de la même manière.
* Une instance de moteur ne peut pas appartenir simultanément à une instance de voiture et une instance de bateau.
* L'instance de moteur est détruite lorsque que sont instance conteneur est détruite.

![modélisation de l'utilisation d'un moteur dans un bateau ou une voiture](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/16-moteur-xor.png)

* Exemple avec une super classe:

![introduction super classe abstraite](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/17-moteur-super-classe.png)

* Exemple douteux : les moteurs actionnent des roues dans les hélices et dans les bateaux, le moteur peut actionner les hélices d'un bateau ou les roues d'une autre instance de voiture.

![exemple douteux](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/18-moteur-xor.png)

* ### Le diagramme de structure composite:

Deux contextes différents : _Voiture_ / _Bateau_

A l'intérieur de chaque contexte, des participants, chacun à un rôle et un type.

le schéma exprime: 
* Dans chaque voiture il y a un moteur, deux roue avant et deux roues arrières;
* Le moteur actionne les roues avant situées dans la même voiture que le moteur;
* Ce moteur n'actionne rien d'autre dans la voiture, ni dans d'autres voitures ou dans des bateaux;

![composition dans un contexte ](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/19-voiture!bateau.png)

> Une classe structurée est une classe dotée d'une structure interne. Elle contient des participants reliés par des connecteurs. Une instance d'une classe structurée contient un ou un ensemble d'objets correspondants à chaque participant. Au sein de son conteneur, un participant possède un type et une multiplicité. Tous les objets d'un objet structuré unique sont implicitement reliés par le fait qu'ils sont contenus par le même objet.

> Un connecteur est une relation contextuelle entre deux participants dans une classe structurée. Les connecteurs d'une classe structurée partagent un contexte unique.


