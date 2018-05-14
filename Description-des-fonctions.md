## Classe Joueur
La classe joueur simule un joueur de hockey.

Elle possède les attributs suivants : 

`private:`
* `string nom;`  "contient le nom du joueur"
* `int nbButs;`  "contient le nombre de buts que le joueur a marqué durant ça carrière"
* `int level;`   "contient le niveau du joueur (Min 1 = faible, Max 1 = fort)"

les fonctions suivantes : 

`public:`
* `void afficher();`  "affiche à l'écran `nom`, `nbButs` et `level`"
* `int getLevel();`   "retourne `level`"
* `string getNom();`  "retourne `nom`"

et les constructeurs suivants : 

`public:`
* `Joueur();`  "initialise un joueur avec `nom = "no name"`, `nbButs = 0`et `level = 0`"
* `Joueur(string nom,int nbButs,int level);`  "initialise un joueur avec les attributs entrés en paramètres"
* `Joueur(const Joueur &source);`  "initialise un joueur avec les attributs égaux à ceux du joueur entré en paramètre"

## Classe Equipe
La classe Equipe simule une équipe formée de 1 ou plusieurs joueurs

Elle possède les attributs suivants : 

`public:`
* `string nom;`             "contient le nom de l'équipe"
* `list<string> palmares;`  "contient les nom des événements remportés par l'équipe" 
* `short ID;`               "contient l'ID (le numéros attribué) de l'équipe"
 
`private:`
* `int niveauEquipe=0;`       "contient la somme des niveaux des joueurs de l'équipe"
* `list<Joueur> listJoueur;`  "contient les joueurs de l'équipe"

les fonctions suivantes : 

`public:`
* `void engager(Joueur);`      "ajoute un joueur à l'équipe"
* `void addPalmares(string);`  "ajoute un événement au palmares de l'équipe" 
* `void afficher();`           "affiche à l'écran `nom`, `ID`, `listJoueur` et `palmares`"
* `int getNiveauEquipe();`     "retourne `niveauEquipe`"

et les constructeurs suivants : 

`public:`               
* `Equipe();`                     "initialise une équipe avec `nom = "no name"`, `ID = 0`et `niveauEquipe = 0`"
* `Equipe(string nom,short ID);`  "initialise une équipe avec les attributs entrés en paramètres"

## Classe Match

## Classe Championnat