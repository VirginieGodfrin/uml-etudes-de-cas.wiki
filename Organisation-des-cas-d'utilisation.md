Il est possible de détailler, organiser les cas d'utilisation en:

Ajoutant des relation d'inclusion, d'extension, généralisation.

Les regroupant en packages (blocs fonctionnels).

### La relation d'inclusion: `<<include>>` 
le cas d'utilisation de base en incorpore un autre de façon obligatoire à un endroit spécifié dans son enchaînement.
![Relation d'inclusion entre cas d'utilisation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!10-Relation%20d'inclusion%20entre%20cas%20d'utilisation.png)

Si on examine la description textuelle de _Retirer de l'argent_, on peut identifier un cas d'utilisation commun aux _Porteur de carte_ et _Client banque_ : _S'authentifier_.
[Ex: retirer de l'argent et s'authentifier](https://github.com/VirginieGodfrin/uml-etudes-de-cas/wiki/Inclusion-entre-cas-d'utilisation)

### Extension entre cas d'utilisation : `<< extend >>`
Le _client de la banque_ à la possibilité de _Consulter son solde_. La relation d'extention va l'intercaler à l'intérieur de _Retirer de l'argent_ au point d'extension "Verifiation montant". Ce point d'extension doit être déclarer dans la description textuelle.

> ...
>
> 7. Le SI banque donne son accord et indique le solde hebdomadaire
>
> 8. Le GAB demande au Client Banque de saisir le montant désiré du retrait.
>
> Point d'extension : Vérification du solde
>
> 9. Le Client Banque saisit le montant désiré du retrait.
>
> 10. Le GAB contrôle le montant demandé par rapport au solde hebdomadaire.
>
> ...

![Relation d'extension entre cas d'utilisation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!13-Relation%20d'extension%20entre%20cas%20d'utilisation.png)

### Généralisation / spécialisation entre cas d'utilisation
Un client client de la banque à la possibilité de deposer de l'argent de deux manières différentes: _Déposer du numéraire_ et _Déposer des chèques_. Le résultat des deux opérations est le même: augmenter la somme d'argent sur le compte du client.
Déposer de l'argent : cas d'utilisation généralisé - abstrait - italique

![Relation d'extension entre cas d'utilisation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!14-relation%20de%20generalisation%20entre%20cas%20d'utilisation.png)

### Diagramme d'utilisation du _Client banque_:
![Cas d'utilisation du client banque](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!15-%20ud%20Client%20Banque.png)

### Diagramme de cas d'utilisation complet du GAB:
![Diagramme de cas d'utilisation complet du GAB](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!16-complet%20GAB.png)

### Structuration des cas d'utilisation en packages
Il est possible de regrouper les cas d'utilisation par acteur. Le cas d'utilisation inclus S'authentifier est mis dans un package à part, en tant que fragment commun. 
![Diagramme de package des cas d'utilisation de GAB](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!18-diagramme%20de%20package%20des%20cas%20d'utilisation.png)

Il est essuite possible de dessiner un diagramme de cas d'utilisation par package.

![ud Poteur de carte](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/GAB/png/Model!17-Porteur%20de%20carte.png)


