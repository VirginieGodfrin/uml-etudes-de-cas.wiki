* Modélisation préliminaire du système de réservation avec les attributs métiers
>
> On ne doit pas lister dans les attributs des références à d'autres classes: c'est le but même de l'identification des associations.
>
> Les noms des attributs commencent toujours par une minuscule.
>
> les noms de classes commencent toujours par une majuscule.
>
> Il est préférable de ne pas utiliser d'accents ni de caractères spéciaux.
>
> Ces conventions s’appliquent au nommage des rôles des associations ainsi qu'aux opérations. 

![modélisation préliminaire du système de réservation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/07a-mod%C3%A9lisation%20pr%C3%A9liminaire%20du%20syst%C3%A8me%20de%20r%C3%A9servation.png)

* Ajout d'attributs dérivés
>
> Un attribut dérivé est une propriété évaluée intéressante pour l'analyste, mais redondante, car sa valeur peut être déduite d'autre informations disponibles dans le modèle. 
>
> Ex: la notion de _durée_ d'un vol: elle est calculée à partie de l'heure de départ et l'heure d'arrivée.

![ajout des attributs dérivés](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/07b-mod%C3%A9lisation%20pr%C3%A9liminaire%20du%20syst%C3%A8me%20de%20r%C3%A9servation.png)

> Attributs dérivé en conception:
>
> Garder un attribut "normal" en conception, qui aura ses méthodes d'accès (get & set) comme les autres attributs : Il ne faut pas oublier de déclencher la mise à jour de l'attribut dès qu'une information dont il dépend est modifiée.
>
> ou
>
> Ne pas stocker la valeur redondante, mais la calculer à la demande au moyen d'une méthode publique.

* Ajout de contraintes et de qualificatifs
>
> Il est préférable de répertorier les contraintes dans le texte qui accompagne le diagramme et de noter les plus importantes sur le diagramme.
>
> {frozen}: Une réservation concerne un vol et un seul client. Pour changer de vol ou de client, il faut annuler la réservation en question et en créer une nouvelle. En uml cela se traduit par la contrainte frozen sur les rôles des association concernées ( frozen en voie de dispariton).
>
> L'attribut _numéro_ de la classe _Vol_ est transformé en qualificatif de l'association _propose_ entre _CompagnieAerienne_ et _Vol_. Chaque vol est identifié d'une façon unique par un numéro propre à la compagnie.

![Ajout des contraintes et du qualificatif](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/reservation-vol/png/07c-mod%C3%A9lisation%20pr%C3%A9liminaire%20du%20syst%C3%A8me%20de%20r%C3%A9servation.png)







