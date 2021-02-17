Approche itérative et incrémentale.

### Diagramme d'états préliminaire : _Téléphoner_

![version préliminaire du diagramme de contexte dynamique](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/publiphone/png/05-Diagramme%20d'%C3%A9tat%20-%20Utilisation%20du%20publiphone.png)

**When**
Evènement interne. la plupart des évènements qui déclenchent les transition entre états correspondent à la reception d'un message émis par un acteur. Seul le passage de l'état "Attente pièces" à l'état "Attente numéro" est provoqué par un évènement interne au Publiphone: la detection du dépassement du seuil des 0.2.