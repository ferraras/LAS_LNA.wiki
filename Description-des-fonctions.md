## Classe Joueur
La classe joueur simule un joueur de hockey.

Elle possède les attributs suivants : 
`private:`
* `string nom`  "contient le nom du joueur"
* `int nbButs` "contient le nombre de buts que le joueur a marqué durant ça carrière"
* `int level`   "contient le niveau du joueur (Min 1 = faible, Max 1 = fort)"

les fonctions suivantes :  
`public:`
* `void afficher()`  "affiche à l'écran `nom`, `nbButs` et `level`"
* `int getLevel()`   "retourne `level`"
* `string getNom()`  "retourne `nom`"

et les constructeurs suivants : 
`public:`
* `Joueur()`      "initialise un joueur avec `nom = "no name"`, `nbButs = 0`et `level = 0`"
* `Joueur(string nom,int nbButs,int level)` "initialise un joueur avec les attributs entrés en paramètres"
* `Joueur::Joueur(const Joueur &source)` " initialise un joueur avec les attributs égaux à ceux du joueur entré en paramètre"

## CNlasse Equipe    

## Classe Match

## Classe Championnat