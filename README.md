#Qu'est-ce qui fait la qualité d'un café ? Analyse de 207 cafés arabica

Mini-projet du Groupe 11 – Filière Informatique Décisionnelle et Intelligence Artificielle (IDIA), École Supérieure de Technologie.

Auteures : Salma El Mir, Wissal El Mir, Leila El Badaoui

 Contexte

Nous jouons le rôle de data analysts pour une coopérative qui exporte du café. Chaque lot reçoit un score de qualité sur 100 (Total Cup Points), attribué par des dégustateurs professionnels.

Problématique : quelles caractéristiques influencent ce score ? L'altitude de culture, la méthode de traitement ou le pays d'origine ?

 Données
Source : Coffee Quality Database du Coffee Quality Institute (CQI), disponible sur Kaggle.
Fichier : df_arabica_clean.csv
Contenu : 207 cafés arabica provenant de 22 pays, décrits par 41 colonnes (pays, altitude, méthode de traitement, notes de dégustation, défauts, score total, etc.).

 Contenu du dépôt
Fichier	et Description
projet_cafe.ipynb	Notebook Jupyter : chargement, nettoyage, statistiques et graphiques
df_arabica_clean.csv	:Jeu de données utilisé
graphique1.png à graphique5.png	:Graphiques générés par le notebook
Compte-rendudocx.pdf:	Compte-rendu du projet

 Démarche
1-Exploration du jeu de données.
2-Conversion de l'altitude : la colonne Altitude est un texte (par exemple 1700-1930). Nous l'avons transformée en nombre en prenant la moyenne des deux bornes, dans une nouvelle colonne altitude_m.
3-Contrôle de la qualité des données : recherche des valeurs manquantes, des doublons et des valeurs suspectes. Quatre altitudes supérieures à 3000 m, probablement exprimées en pieds, ont été exclues de l'analyse de l'altitude.
4-Statistiques descriptives : moyenne, écart-type, corrélations, et comparaisons par pays, par méthode de traitement et par tranche d'altitude.
5-Visualisation des résultats par des graphiques, puis formulation de recommandations.

 Résultats principaux
-Score global : moyenne de 83,71 (écart-type 1,73), avec des scores allant de 78 à 89,33.
-Altitude : la corrélation avec le score est faible (0,18). Cependant, les cafés cultivés au-dessus de 1800 m obtiennent un score moyen de 85,3, contre 83,4 à 83,7 pour les autres tranches (cette tranche ne contient que 22 cafés).
-Méthode de traitement : presque aucun effet (Natural : 83,70 ; Washed : 83,65 ; Pulped natural : 83,55).
-Pays : 3,4 points séparent le meilleur (Éthiopie, 84,96) du dernier (El Salvador, 81,53), parmi les pays ayant au moins 5 cafés.
-Défauts : les grains défectueux (Quakers, corrélation de -0,32) et les défauts de catégorie 2 (-0,31) sont les facteurs les plus liés à une baisse du score.

 Recommandations
-Privilégier les parcelles situées au-dessus de 1800 m pour l'export haut de gamme.
-Trier soigneusement les grains afin de réduire les défauts.
-Ne pas changer de méthode de traitement dans l'espoir de gagner des points.


 Limites
-L'échantillon est petit : seulement 207 cafés, dont 61 viennent de Taïwan.
-Une corrélation ne prouve pas une relation de cause à effet : l'altitude va souvent de pair avec d'autres facteurs (climat, variété, sol).


 Outils utilisés
-Python
-Pandas, NumPy
-Matplotlib, Seaborn
-Jupyter Notebook

Lancer le projet
##1-Cloner le dépôt :
bash
git clone https://github.com/wissal-elmir/Groupe11-mini-projet-cafe.git
cd Groupe11-mini-projet-cafe
##2-Installer les bibliothèques :
bash
pip install pandas numpy matplotlib seaborn jupyter
##3-Ouvrir le notebook (le fichier df_arabica_clean.csv doit rester dans le même dossier) :
bash
jupyter notebook projet_cafe.ipynb