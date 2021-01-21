### _Le feutre et le stylos_

* Nous identifions deux classes _Feutre_ et _Stylo_
* Genéralisation/spécialisation avec la classe abstraite _Pen_
* Agrégation entre _Feutre_ et _Bouchon_: un feutre peut perdre son bouchon et un bouchon le corps de son feutre d'origine
* Composition entre _Corps_ et _Pen_: la notion de corps est partagée avec les stylos et les feutres
* Utilisation de deux associations entre les classes Personne et Pen:
> Une personne peut jouer le rôle de propriétaire par rapport à un nombre quelconque de _pens_, mais un _pen_ n'a qu'un et un seul propriétaire.

> Une personne peut utiliser au maximum un _pen_ à la fois et un _pen_ peut avoir au maximum un utilisateur.

* La spécialisation de _Feutre_ en _feutreEffaçable_ est remarquable:
> _Feutre_ n'est pas devenue une classe abstraite et ne possède qu'une seule spécialisation.

> La spécialisation ne concerne que le comportement

> Une super-classe n'est pas forcément abstraite.

> la relation de généralisation/spécialisation ne conduit pas toujours à un "arbre" d'héritage.

![modélisation feutre stylo](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/10-feutre-stylos.png)

