* les voitures et les moteurs possèdent un moteur.
* Les voitures ont des roues.
* Les bateaux ont des hélices.
* Les moteurs sont composés de la même manière.
* Une instance de moteur ne pas appartenir simultanément à une instance de voiture et une instance de bateau.
* l'instance de moteur est détruite lorsque que sont instance conteneur est détruite.

![modélisation de l'utilisation d'un moteur dans un bateu ou une voiture](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/16-moteur-xor.png)

* Exemple avec une super classe

![introduction super classe abstraite](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/17-moteur-super-classe.png)

* Exemple douteux : les moteurs actionnent des roues dans les hélices et dans les bateaux, le moteur peut actionner les hélices d'un bateau ou les rues d'une autre instance de voiture.

![exemple douteux](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/18-moteur-xor.png)


