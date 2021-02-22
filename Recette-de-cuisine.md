### Diagramme d'activité simple

![diagramme d'activité simple avec partitions](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/recette-cuisine/png/01-AD-mousse%20au%20chocolat%20simple.png)

* les barres d'embranchement (fork) et de jointure (join) permettent de représenter précisément le parallélisme dans les flots de contrôle de l'activité.

* _Accept time event_ : attendre 3h.

* Partition: les actions d'un diagramme d'activité peuvent être réparties dans des partitions séparées représentant les entités resposables de ces actions. Il s'agit d'une généralisation du concept UML "swimlane". (Deux ressources, deux partitions).

### Flots d'objets

![diagramme d'activité avec flos d'objets](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/recette-cuisine/png/02-Mousse%20au%20chocolat-flots%20d'objet.png)

* les flots de contrôle connectent des actions pour indiquer que l'action pointée par la flèche ne peut pas démarrer tant que k'action source n'est pas terminée.

* Les flots d'objets connectent des nœuds d'objets pour fournir des entrées (inputs) aux actions.

* Deux notations existent pour les flots d'objets _Noeuds d'objets_ et _Input Pin_ & _Output Pin_.

![diagramme d'activité avec input et output pins](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/recette-cuisine/png/03-Mousse%20au%20chocolat%20-pins.png)

### Région d'expansion: la boucle sur le remplissage des ramequins

Une région d’expansion est un nœud d'activité structuré qui s’exécute une fois pour chaque élément dans une collection d'entrée.

![exemple de région d'expansion](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/recette-cuisine/png/04-Mousse%20au%20chocolat%20-region%20d'expension.png)

### Région d'expansion et flot d'exception

![diagramme d'activité complété de la recette de la mousse au chocolat](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/recette-cuisine/png/05-Mousse%20au%20chocolat%20-%20exception.png)

* Nœud final : permet d'exprimer le fait que si le cuisiner rate la séparation du jaune et du blanc, il ne remplit pas les noeuds d'expansion de sortie.

* Région interruptible: un ensemble de nœuds et d'arcs d'activités au sein duquel l'activité se termine si l’événement désigné se produit. L'évènement d’interruption est signifié par une flèche éclaire partant de l'intérieur de la région interruptible et se dirigeant vers la bordure du gestionnaire d'interruption.








 



