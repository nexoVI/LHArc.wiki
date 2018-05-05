# Championnat de hockey LHArc

Le but du projet est de créer un "simulateur" de championnat de hockey.
Le simulateur doit être capable de créer un championnat avec un certain nombre d'équipe avec au moins 5 joueurs. Ensuite, il faut faire jouer toutes les équipes l'une contre l'autre (toute les combinaisons possible, sauf contre elle-même). Le résultat est sous forme de score qui distribuera les points en fonction.
Un classement devra être fait après les matchs.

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
