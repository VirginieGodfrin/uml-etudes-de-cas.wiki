Approche itérative et incrémentale.

### Diagramme d'états préliminaire : _Téléphoner_

![version préliminaire du diagramme de contexte dynamique](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/05-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

**When**
Évènement interne. la plupart des évènements qui déclenchent les transitions entre états correspondent à la réception d'un message émis par un acteur. Seul le passage de l'état "Attente pièces" à l'état "Attente numéro" est provoqué par un évènement interne au Publiphone: la détection du dépassement du seuil des 0.2.

### Solution élégante

Représentation du fait que l'appelant peut raccrocher à tout moment et pas seulement dans l'état conversation.

![solution élégante diagramme d'état Téléphoner](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/05-b-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

Le symbole graphique de l'état initial à l'intérieur de décroché indique le sous état initial.
Cette manière de procéder permet de découper le diagramme d'états en deux niveaux:
* Un premier niveau ne faisant apparaître que les états _Raccroché_ et _Décroché_
* Un second niveau correspondant à la décomposition de _Décroché_

![représentation des deux états de plus haut niveau](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/06-diagramme%20etats%20-%20haut%20niveau%20-%20T%C3%A9l%C3%A9phoner.png)

### Comment le crédit de l'appelant peut-il atteindre 0.2 ?

Pour que le crédit atteigne 0.2, il faut que l'appelant introduise une ou plusieurs pièces.

Nous plaçons une transition propre (qui ramène vers l'état de départ) sur l'état "Attente pièces".

Un attribut _crédit_ est incrémenté à chaque introduction de pièce.

Il est préférable d'en un premier temps de modifier une donnée par une action ou activité et ensuite la testée.

![Incrémentation crédit](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/07-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

### Gestion du crédit de l'appelant

* Dès que le crédit dépasse 0.2 la transition de changement "when" amène le Publiphone en l'état "Attente numéro".
* A partir de _débuterComm_ le crédit est décrémenté régulièrement, l'action _taxer_ représente la chute d'une pièce à chaque impulsion.
* Action de rendre les pièce quand l'appelant raccroche.
* Introduction du nouvel état "Fin communication": la communication est intérrompue par le Publiphone faute de crédit suffisant.

![Prise en compte de la gestion du crédit](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/08-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

### Ajouter des pièces à tout moment - Transition propre / transition interne

* Transition propre: l'objet quitte son état de départ pour le retrouver.
>Effets secondaires:
>
> Interruption et redémarrage d'une activité durable.
>
> Réalisation d'effets en entrée "entry" ou en sortie "exit".
>
> Lorsqu'il y a sous état, une transition ramène forcément l'objet dans le sous-état initial.

* Transition interne: elle représente un couple (évènement/effet) qui n'a aucune influence sur l'état courant. La transition interne est ainsi notée à l'intérieur du symbole de l'état.

![solution correcte avec transition interne factorisée](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/09-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

nb: lorsqu'il n'y a pas d'effet secondaire, on préfère utiliser la transition propre qui est plus visuelle.

* **History**
l'activation du pseudo-état "history" permet à un super état de se souvenir du dernier sous-état séquentiel qui était actif avant une transition sortante, une transition vers l'état history rend à nouveau actif le dernier sous-état actif, au lieu de ramener vers le sous-état initial.

![Solution correcte alternative avec pseudo-état](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/10-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

### Fin 

#### _Après l'introduction de la monnaie, l'utilisateur à 2 minutes pour composer son numéro (délai décomposé par le standard)_

-> Deux messages:

* _timerNumérotation_: envoyé par le publiphone au standard.
* _timeoutNumérotation_: envoyé par le standard au Publiphone.

-> Nous avons une transition qui sera déclechée par la réception du message timeoutNumérotation

**Send**: le mot clé "send" représente le fait d'envoyer un message à un autre objet sur déclenchement d'une transition. Syntaxe: "/send cible.message".

#### _La ligne peut être libre ou occupée._

-> Le standard renvoie un état ligne(occupée), 

#### _L'appelé ne décroche pas._

-> Le standard renvoie un message _timeoutAppel_ qui produit une erreur.

#### _Le correspondant peut raccrocher le premier_

-> Transition entre les états "Communication" et "Fin communication"

![Modélisation complète de toutes les phrases de l'énoncé](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/11-mod%C3%A9lisation-compl%C3%A8te-t%C3%A9l%C3%A9phoner.png)

### Diagramme de contexte statique étendu

* Les opération publiques correspondent aux noms des messages émis par les acteurs.
* Les opérations privées correspondent aux noms des messages envoyés à soi-même.
* Les attributs correspondent aux noms des données rémanentes, manipulées dans les effets ou les conditions.

> l'activité durable _do/ transmettreVoix_ peut être ajoutée à la liste des opérations privées.

> _verifierPièce_ -> [p ok]

> Les attributs intéressants: la donnée la plus importante gérée par le publiphone est _crédit_ on peut éliminer du diagramme les opérations implicites de lecture ou écriture (_incrémenterCredit, taxer_).

![diagramme de contexte etendu](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/12-diagramme%20de%20contexte%20etendu-%20telephoner.png)

> ### Le diagramme de contexte statique étendu est un diagramme de contexte statique dans lequel nous ajoutons des attributs et des opérations de niveau système à la classe qui représente le système (appréhendé comme une boîte noire), ainsi qu'aux acteurs non-humains.

Sur un acteur non-humain, la liste des opérations représente son interface (au sens d'une API, par exemple) telle qu'elle est utilisée par le système étudié.

* "-": privé
* "+": public
* "=": permet de spécifier la valeur initiale d'un attribut 
















  









