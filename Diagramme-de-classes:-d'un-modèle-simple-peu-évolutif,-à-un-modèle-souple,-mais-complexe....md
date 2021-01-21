* _Un pays a une capitale_

![modèle pays-capitale](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/08-pays-capitale.png)

* Un pays contient des villes, dont une seule joue le rôle de capitale.

* Une ville peut appartenir à plusieurs pays.

* Une capitale est une ville, mais elle possède des propriétés spécifiques (sous-classe)

![Solution avec super-classe concrète](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/09-capitale-ville-super-classe.png)

Le premier et le dernier modèle sont "légaux", le premier est très peu évolutif. Le dernier plus complexe à implémenter, il est très souple. Il résistera longtemps à l'évolution des besoins utilisateurs.

La super-classe _Ville_ n'est pas abstraite. Elle ne possède qu'une seule sous-classe. L'objectif d'une classe abstraite est de factoriser des propriétés communes à plusieurs sous-classes, et non pas à une seule. Il est possible qu'un modèle complet contienne une spécialisation unique. Dans ce cas la super-classe ne doit pas être abstraite.

_**Redefines**_

> Uml2 a introduit la notion de redéfinition de propriété: attribut ou terminaison d'association. Peuvent être redéfinis : le type, la valeur par défaut, l'état de dérivation, la visibilité, la multiplicité, les contraintes sur les valeurs.





