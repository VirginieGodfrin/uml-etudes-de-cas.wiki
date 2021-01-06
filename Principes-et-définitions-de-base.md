### Diagramme de classe

Point central dans un développement orienté objet

### Classe et objet

Un objet est une entité aux frontières bien définies, possédenat une identité et encapsulant un état et un comportement. Un objet est une instance (ou occurrence) d'une classe.

### Attribut et opération

Un attribut représente un type d'information contenu dans une classe

Une opération représente un élément de comportement (service) contenu dans une classe.

### Association

Une association représente  une relation sémantique durable entre deux classes.

Une associtaion entre concepts dans un modèle du domaine est par défaut bidirectionnelle.

ex: Une personne peut posséder des voitures. La relation _possède_ est une association entre les classes Personne et Voitures. Une voiture est possédées par une personne.

Comment les représenter?

Aux deux extrémités d'une association, on doit faire figurer une indication de multiplicité.

### Agrégation et composition

Agrégation : Implicitement elles signifient "contient", "est composée de"

Composition: est une agregation plus forte impliquant que:

* Un élément ne peut appartenir qu'à un seul agrégat composite
* La destruction de l'agrégat composite entraîne la destruction de tous ses éléments (le composite est responsable du cycle de vie des parties).

### Généralisation, super-classe, sous-classe

Une super-classe est une classe plus générale reliée à une ou plusieurs autres classes plus spécialisées (sous-classe) par une relation de généralisation. Les sous-classes "héritent" des propriétés de leur super-classe et peuvent comporter des propriétés spécifiques supplémentaires.

### Package

Mécanisme général de regroupement d'éléments en UML, qui qui est principalement utilisé en annalyse et conception objet pour regrouper des classes et des associations. **Les packages sont des espaces de noms**: deux éléments ne peuvent pas porter le même nom au sein du même package. Par contre, deux éléments appartenant à des packages différents peuvent porter le même nom.









