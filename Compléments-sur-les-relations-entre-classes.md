### **Composition et agrégation**

* Agrégation: _Une pièce contient des murs_.

Un mur peut appartenir à deux pièces contiguës, une pièce contient au moins un mur.

* Composition: _Un répertoire contient des fichiers_.

Un fichier appartient à un seul et un seul répertoire: **la multiplicité n'est pas supérieur à un du côté du composite.**
La destruction du répertoire entraîne la destruction de tous les fichiers: **Le cycle de vie des parties doit dépendre de celui du composite.**

![diagramme de classe des phrases 1 et 2](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/01-composition-agregartion.png)

### **Généralisation et spécialisation**

Les **super-classes** sont abstraites, elles ne s'instancient pas directement, mais toujours par l'intermédiaire d'une de leur sous-classes.

**Généralisation**: _Les modems et les claviers sont des périphériques d'entrée et sortie_.

l'arbre est incomplet, il existe d'autres périphériques...

**Spécialisation**: _Une transaction boursière est un achat ou une vente_.

![diagrammes de classes des phrases 3 et 4](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/02-specialisation-g%C3%A9n%C3%A9ralisation.png)

**"Ou exclusif" {xor}**: _Un compte bancaire peut appartenir à une personne physique ou morale_.

* Peut être modélisée grâce à la contrainte prédéfinie {xor} entre les deux associations qui portent une multiplicité strictement égale à 1.

![diagramme de classe de la phrase5](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/03-ou-exclusif.png)

* Une autre solution consiste à introduire une classe abstraite _Personne_, la spécialisation jouant implicitement le rôle du "ou exclusif"

![diagramme de classe bis de la phrases 5](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/04-classe%20abstraite-sp%C3%A9cialisation.png)

Cette dernière solution permet de factoriser des attributs (nom, adresse, etc) et des opérations (déménager, etc) dans la classe abstraite.

### Le pattern "Party"

Modélisation des entités qui ont un nom et une adresse unique par une classe abstraite et deux sous-classes spécialisées.

![le pattern Party](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/05-pattern%20Party.png)

### [Deux personnes peuvent être mariées](https://github.com/VirginieGodfrin/uml-etudes-de-cas/wiki/Deux-personnes-peuvent-%C3%AAtre-mari%C3%A9es)

### [Diagramme de classes: d'un modèle simple mais peu évolutif à un modèle souple, mais complexe](https://github.com/VirginieGodfrin/uml-etudes-de-cas/wiki/Diagramme-de-classes:-d'un-mod%C3%A8le-simple-peu-%C3%A9volutif,-%C3%A0-un-mod%C3%A8le-souple,-mais-complexe...)







