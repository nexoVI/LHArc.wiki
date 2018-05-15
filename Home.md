# Championnat de hockey LHArc

Le but du projet est de créer un "simulateur" de championnat de hockey.
Le simulateur doit être capable de créer un championnat avec un certain nombre d'équipe avec au moins 5 joueurs. Ensuite, il faut faire jouer toutes les équipes l'une contre l'autre (toute les combinaisons possible, sauf contre elle-même). Le résultat est sous forme de score qui distribuera les points en fonction. (victoire = 3 point, nul = 1 point, perdu = 0 point)

Un classement devra être fait après les matchs joués.

## Aperçu des classes

### Classe "Match"

La classe match permet de jouer un match entre deux équipes et d'en donner le score.
Voici son diagramme:

     +-------------------------+
     |          Match          |
     +-------------------------+
     | + Lieu : String         |
     | + Hote : Equipe         |
     | + Invite : Equipe       |
     | - scoreHote : int       |
     | - scoreInvite : int     |
     | - termine : boolean     |
     +-------------------------+
     | + getScoreHote() : int  |
     | + getScoreInvite() : int|
     | + isTermine() : boolean |
     | + jouer() : void        |
     +-------------------------+

Voici la marche a suivre pour utiliser la classe "Match":
1. Instancier un objet Match. Le constructeur prend en paramètres le lieu et les équipes:
    + Match(string Lieu, Equipe Hote, Equipe Invite)
    + Note: Equipe fait référence à la classe "Equipe", décrite plus loin.
2. Appeler la méthode "jouer()" qui permet d'effectuer le match et d'en sortir un score pour chaque équipe.
3. Attendre que le match soit terminé, c'est-à-dire que la méthode "isTermine()" renvoie "vrai".
4. Aller chercher le score de chaque équipe via les getteurs.

Si l'on utilise un "Championnat", il n'y a pas besoin de créer de "Match": c'est la classe "Championnat qui s'occupe de créer des "Match" entre toutes les équipes.

### Classe "Equipe"
La classe Equipe permet de mémoriser les palmarès gagnés, le niveau de l'équipe et tous les joueurs engagés . 
Voici son diagramme:

     +---------------------------+
     |          Equipe           |
     +---------------------------+
     | + nom: String             |
     | + iD:short                |
     | + palmares: list<String>  |
     | - joueurs: list<Joueur>   |
     | - lieu : String           |
     +---------------------------+
     | + getNiveauEquipe() : int |
     | + engager(Joueur) : void  |
     | + Afficher() : void       |
     | + addpalmares(String):void|
     | + getLieu() : String      |
     | + addButJoueur(int)       |
     +---------------------------+
Voici la marche a suivre pour utiliser la classe "Equipe":
1. Instancier un objet Equipe. Le constructeur prend en paramètres le nom de l'équipe, une list des palmarès déjà gagné, une iD de l'équipe et le lieu de l'équipe:
    + Equipe(String nom, list<String> palmares, short iD, String lieu)
2. Ensuite, il est possible de récupérer le niveau de l'équipe avec getNiveauEquipe(). Il est également possible d’engager avec la méthode engager(Joueur). Avec getLieu() il est possible de récupérer le lieu de l'équipe. Avec addButJoueur(int) il est possible d'ajouter un but à un joueur.  Pour finir, la fonction Afficher() affiche les palmarès gagnés par l'équipe et tous les joueurs engagés par cette équipe. 

### Classe "Joueur"

La classe joueur permet de mémoriser le nom, nombre de buts et le niveau d'un joueur.
Voici son diagramme:

     +--------------------------+
     |          Joueur          |
     +--------------------------+
     | - nom: String            |
     | - nombreButs: int        |
     | - niveauJoueur: int      |
     +--------------------------+
     | + getNiveauJoueur() : int|
     | + addBut() : void        |
     | + Afficher() : void      |
     +--------------------------+

Voici la marche a suivre pour utiliser la classe "Joueur":
1. Instancier un objet Joueur. Le constructeur prend en paramètres le nom du joueur, le nombre de Buts déjà marqué par le joueur et le niveau du joueur:
    + Joueur(string nom, int nombreButs, int niveauJoueur)
2. Ensuite, il est possible de récupérer le niveau du joueur avec getNiveauJoueur().
Il est également possible d'incrémenter le nombre de buts marqués par le joueur avec addBut().
Pour finir, la fonction Afficher() affiche (dans la console) le nom, nombre de buts et le niveau du joueur.

### Classe Championnat

Cette classe permet de simuler un championnat de hockey.
Voici son diagramme :

     +-------------------------------------------+
     |               Championnat                 |
     +-------------------------------------------+
     | - listMatches: List                       |
     | - listEquipe: List                        |
     | - nom : String                            |
     +-------------------------------------------+
     | + Championat(nom : string)                |
     | + AjouterEquipe(equipe : Equipe) : void   |
     | + AgenderMatch() : void                   |
     | + JouerMatche(t1: short, t2: short) : void|
     | + Reinitialser :void                      |
     | + AfficherEquipe() : void                 |
     | + AfficherMatchesJoues() : void           |
     | + AfficherClassement() : void             |
     +-------------------------------------------+

:warning: La classe championnat ne peut se créer qu'à l'aide de la classe Equipe et de la classe Match.

Voici la marche à suivre pour utiliser la classe Championnat : 

Prérequis : 
- Avoir créé déjà des équipes pour un championnat (4 conseillé).

  + Construire le championnat
  + Ajouter les équipes aux championnat créé avec Ajouterequipe()
  + Agender des matchs avec AgenderMatch() qui va créer les matchs en fonction du nombre d'équipes inscrites
  + Jouer les matchs avec JouerMatch(t1, t2);, t1 et t2 sont des id des équipes créées plus tôt
  + Afficher les résultats des matchs avec AfficherMatchJoues() 
    sont affichées
  + Afficher le classement avec le nombre de point gagné pendant le championnat

Il est aussi possible de voir les statistiques des équipes créées avec AfficherEquipe().
La méthode Reinitialiser() permet de vider les paramètres du championnat.

## Utilisation
### Marche à suivre
Voici un résumé de la marche à suivre pour jouer un championnat:
1. Instancier des "Joueur".
2. Instancier des "Equipe", et y ajouter les "Joueur" instanciés.
3. Instancier un "Championnat", et y ajouter les "Equipes". Voir ensuite le chapitre **Aperçu des classes - Classe "Championnat"** pour l'utilisation du "Championnat".