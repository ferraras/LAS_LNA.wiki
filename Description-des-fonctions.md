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
La classe Match simule un match joué entre deux équipes

Elle possède les attributs suivants :

`public:`
* `bool termine= false;`  "contient la variable qui détermine si le match a été joué"
* `string lieu;`          "contient le lieu ou se déroule le match"
* `Equipe hote;`          "contient le nom de l'équipe hôte"
* `Equipe invite;`        "contient le nom de l'équipe invitée"

`private:`
* `int scoreHote;`          "contient le score de l'équipe hôte"
* `int scoreInvite;`        "contient le score de l'équipe invitée"
* `string equipeGagnante;`  "contient le nom de l'équipe gagnante"

les fonctions suivantes:

`public: `
* `void generateurScore();`  "génère le score et définit l'équipe gagnante"
* `void afficherScore();`    "affiche à l'écran `lieu`, `hote.nom`, `invite.nom`, `equipeGagnante`, `scoreHote` et `scoreInvite`"
* `void reset();`            "réinitialise les attributs du match avec leur valeurs initiales"

et les constructeurs suivants:

`public:`
* `Match();`                      "initialise un match avec `lieu = " ";`, `scoreHote=0`, `scoreInvite=0` et `termine=false`"
* `Match(string,Equipe,Equipe);`  "initialise un match avec les attributs entrés en paramètres"

## Classe Championnat
La classe championnat simule un tournois entre plusieurs équipes

Elle possède les attributs suivants :

`private:`
* `list<Match> matches;`   "contient les matches agendés pour ce tournois"
* `list<Equipe> equipes;`  "contient les équipes participantes au tournois"
* `string nom;`            "contient le nom du tournois"

les fonctions suivantes :

`public:`
* `void ajouterEquipe(Equipe);`            "ajoute une équipe à `equipes`
* `void agenderMatch(Match);`              "ajoute un match à `match`
* `void jouerMatch(short ID1,short ID2);`  "prend en paramètre l'ID des deux équipe choisies, effectue le match correspondant dans `matches` et génère le score"
* `void reinitialiser();`                  "réinitialise le tournois"
* `void afficherEquipes();`                "affiche à l'écran `equipes`
* `void afficherMatchesJoues();`           "affiche à l'écran le résultats des match joués"

et les constructeurs suivants :

`public:`
* `Championnat();`        "initialise un championnat avec `nom = "a l'amiable"`" 
* `Championnat(string);`  "initialise un championnat avec les attributs entrés en paramètres"