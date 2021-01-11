### **Composition et agrégation**

* Agrégation: _Une pièce contient des murs_

Un mur peut appartenir à deux pièces contiguës, une pièce contient au moins un mur.

* Composition: _Un répertoire contient de fichiers_

Un fichier appartient à un seul et un seul répertoire: **la multiplicité n'est pas supérieur à un du côté du composite.**
La destruction du répertoire entraîne la destruction de tous les fichiers: **Le cycle de vie des parties doit dépendre de celui du composite.**

![diagramme de classe des phrases 1 et 2](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/01-composition-agregartion.png)

### **Généralisation et spécialisation**

Les **super-classes** sont abstraites, elles ne s'instancient pas directement, mais toujours par l'intermédiaire d'une de leur sous-classes.

**Généralisation**: _Les modems et les claviers sont des périphériques d'entrée et sortie_. 

l'arbre est incomplet, il existe d'autres périphériques...

**Spécialisation**: _Une transaction boursière est un achat ou une vente_

![diagrammes de classes des phrases 3 et 4](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/02-specialisation-g%C3%A9n%C3%A9ralisation.png)


