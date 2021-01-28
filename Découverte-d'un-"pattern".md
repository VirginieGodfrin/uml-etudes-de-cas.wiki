### Modélisation d'un système des gestion de fichiers:

* _Les fichiers, les raccourcis et les répertoires sont contenus dans des répertoires et possèdent un nom._

* _Un raccourci peut concerner un fichier ou un répertoire._

* _Au sein d'un répertoire donné, un nom ne peut identifier qu'un seul élément (fichier, sous-répertoire ou raccourci)_.

![première version du modèle](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/21-A-gestion%20de%20fichier.png)

* Les trois compositions son qualifiées chacune avec l'attribut nom. Ce qualificatif représente en fait le nom relatif de chaque élément dans son répertoire englobant.

* Dans ce modèle rien n'empêche qu'un fichier ou qu'un raccourci aient le même nom. Le qualificatif doit être unique pour tout type d' élément contenu dans un répertoire. Et nom pas un qualificatif pour chacun.

**La solution élégante**

![version finale élégante](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/22-b-gestion%20fichier.png)

A noté la double raltion asymétrique entre les classes Repertoire et Element:
* _Repertoire_ est un composite par rapport à _Element_.
* _Repertoire_ est une sous-classe d'_Element_.

### Le Pattern "Composite"

Le paterne fournit une solution élégante pour modéliser des structures arborescentes qui représentent des hiérarchies composant/composé. Le client peut ainsi traiter des la même façon les objets individuels(feuilles) et leurs combinaisons (composites).

![pattern composite](https://github.com/VirginieGodfrin/uml-etudes-de-cas/blob/master/chap-4/png/23-composite.png)



