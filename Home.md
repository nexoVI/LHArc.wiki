# Championnat de hockey LHArc

LHArc est un "simulateur" de championnat de hockey.
Le simulateur permet de créer un championnat avec un certain nombre d'équipe avec au moins 5 joueurs, de faire jouer toutes les équipes l'une contre l'autre (toute les combinaisons possible, sauf contre elle-même), et enfin d'afficher le classement avec le score des différentes équipes. Le score se calcule de la manière suivante :
 + une victoire = 3 points,
 + un match nul = 1 point,
 + un match perdu = 0 point.

## Utilisation
### Marche à suivre
Voici un résumé de la marche à suivre pour jouer un championnat:
1. Instancier des "Joueur".
2. Instancier des "Equipe", et y ajouter les "Joueur" instanciés.
3. Instancier un "Championnat", et y ajouter les "Equipes". Voir ensuite le chapitre **Aperçu des classes - Classe "Championnat"** pour l'utilisation du "Championnat".