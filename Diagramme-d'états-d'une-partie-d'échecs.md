* la possibilité de commencer un partie à partir d'une position données:
utilisation d'un point d'entrée "position". Celui-ci permet de démarrer directement une partie dans l'état "NoirsJouent" alors que le sous-état initial par défaut est "BlancJouent".

* Les évents "pat" et "répétition" sont factorisés.
* "Abandon" et "mat" mènent à des états de sortie différents suivant l'état source.

![diagramme d'états complété de la partie](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-6/png/01-partie-d'echec.png)
