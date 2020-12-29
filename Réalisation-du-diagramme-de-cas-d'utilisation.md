Identifier un gros cas d'utilisation qui contient la totalité du déroulement normal d'utilisation de la caisse et un autre cas qui traite de l'initialisation de la caisse par le responsable du magasin.

![ebauche du diagramme de cas d'utilisation](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/caisse/png/01-caisse.png)

La flèche de navigabilité sur l'association avec l'acteur non-humain _Gestion des stocks_ qui permet de préciser que l'acteur ne fait que recevoir des messages du système, sans jamais lui en envoyer.

Le choix du mode de payement par le client, conduit à séparer, grâce à une relation d'inclusion, la procédure générique de paiement du processus englobant de traitement du passage en caisse. Cela permet de décrire des cas d'utilisation spécialisés, faisant chacun apparaître des acteurs spécifiques.

![découpe séquentielle du cas d'utilisation principal](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/caisse/png/02-caisse-elabor%C3%A9.png)

La prise en compte optionnelle des bons de réduction se traduit assez naturellement par une relation d'extension avec le cas d'utilisation principal.
![Diagramme de cas d'utilisation complété](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/caisse/png/03-caisse-compl%C3%A9t%C3%A9.png)

