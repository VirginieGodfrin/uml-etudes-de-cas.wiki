### Diagramme d'état simple

1. Le mode courant est le mode "Affichage"
2. Quand on appuie une fois sur le bouton mode, la montre passe en "modification heure". Chaque pression sur le bouton avance incrémente l'heure d'une unité.
3. Quand on appuie une nouvelle fois sur le bouton mode, la montre passe en "modification minute". Chaque pression sur le bouton avance incrémente les minutes d'une unité.
4. Quand on appuie une nouvelle fois sur le bouton mode, la montre repasse en mode "affichage".

![diagramme d'états préliminaire de la montre à cadran numérique](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/05-SD-montre%20num%C3%A9rique.png)

## Concepts avancés du diagramme d'états

### Évènement temporel

* Quand on appuie sur le bouton avance plus de deux secondes, les heures ou les minutes s'incrémentent rapidement jusqu'à ce qu'il se produise un relâchement dans la pression du bouton.

![diagramme d'état de la montre à cadran numérique](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/06-SD-montre%20num%C3%A9rique.png)

> Puisque la durée de pression sur le bouton influe sur le comportement de la montre, un nouvel évènement est inttroduit "relâchement bouton avance" afin de pouvoir gérer le temps de pression.

### Régions concurrentes

* Bouton éclairage: en le pressant, on éclaire le cadran de la montre, jusqu'à ce qu'on le relâche.
* Bouton alarme: fonctionnalité classique d'alarme.

Nous sommes en présence de trois comportements concurrents:

* La gestion de l'affichage

![diagramme d'états de la gestion de l'affichage](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/07-SD-affichage%20montre%20num%C3%A9rique.png)

* La gestion de l'alarme

![diagramme d'états de la gestion de l'alarme](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/08-SD-gestion%20de%20l'alarme.png)

* La gestion de l'éclairage

![diagramme d'états de la gestion de l'alarme](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/09-SD-gestion%20eclairage.png)

Pour faire en sorte que ces trois diagrammes décrivent le comportement de la montre à cadran numérique, il est possible d'utilisé le diagramme de structure composite ou de composant.

![diagramme de structure composite qui montre la relation de délégation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/10%20-%20CSD%20-%20la%20montre%20num%C3%A9rique.png)

Ou bien grâce à un diagramme d'état avec les régions concurrentes (Voir livre).

  
 