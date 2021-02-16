## Diagramme d'états

Cycle de vie d'une instance générique d'une classe particulière.
Vue locale d'un objet qui décrit comment il réagit à des évènements en fonction de son état courant et comment il passe dans un nouvel état, est représenté graphiquement sous la forme d'un diagramme d'états.

### Pour quelles classes?

Celle qui ont un comportement dynamique complexe nécessitant une description poussée.
* Les objets de la classe peuvent-ils réagir différemment à l’occurrence du même évènements?
* La classe doit-elle organiser certaines opérations dans un ordre précis ? (états séquentiels - chronologie forcée des évènements d'activation)

### Comment?

1. Représentez la séquence d'état qui décrit le comportement nominal d'un objet, avec les transitions qui y sont associées.
2. Ajoutez progressivement les transitions (comportement alternatif ou d'erreur).
3. Complétez les effets sur les transitions et les activités dans les états.
4. Structurez le diagramme en sous-états s'il devient trop complexe.

## État

Un état est une situation durant la vie d'un objet pendant laquelle:
* Il satisfait une certaine condition
* Il exécute une certaine activité
* Il attends un certain évènement

Un objet passe par une succession d'états durant son existence.

Un état à une durée finie, variable selon la vie de l'objet, en fonction des évènements qui lui arrivent.

### Comment les identifier:

* l'expertise métier
* L'étude des attributs et des associations
* Une démarche systématique peut également être utilisée

### État initial et état final

* L'état initial : la création de l'instance
* Les états "normaux" : propre au cycle de vie de l'objet
* L'état final : destruction de l'instance

## Transition

Une transition décrit la réaction d'un objet lorsqu'un évènement se produit (changement d'état).

Une transition possède: 
* Un évènement déclencheur
* Une condition de garde
* Un effet et un état cible

## Évènement

Un évènement spécifie qu'il s'est passé quelque chose de significatif localisé dans le temps et dans l'espace.

### 4 sortes d'évènements

* La réception d'un message (asynchrone)
* L'appel d'une opération (call event - synchrone)
* Le passage du temps (time event - after - durée à partir de l'entrée dans l'état courant)
* Un changement (change event - when - bool l'évènement de changement se produit lorsque la condition passe à vrai)

## Message

Transmission unidirectionnelle entre deux objets, l’émetteur et le récepteur.

Synchrone ou asynchrone.
La réception d'un message est un évent qui doit être traité par le récepteur.

## Condition

Une condition est une exp bool vraie lorsque l'évent arrive pour que la transition soit déclenchée.

Concerne les attributs de l'objet, les paramètres de l'évent déclencheur.

Plusieurs conditions avec le même évènement doivent avoir des conditions de garde différentes.

## Effet: action activité

effet: un comportement optionnel réalisé par l'objet lorsque la transition est déclenchée.

_Actions_ élémentaires: 
* Mise à jour d'un attribut
* Appel d'opération
* Création ou destruction d'un autre objet
* Envoie d'un signal à un autre objet

_Les activités associées aux transitions_: elle ne peuvent être interrompues, ce sont des séquences d'actions.

_Les activités durables (do-activity)_: ont une certaine durée, sont interruptibles, sont associées aux états.
