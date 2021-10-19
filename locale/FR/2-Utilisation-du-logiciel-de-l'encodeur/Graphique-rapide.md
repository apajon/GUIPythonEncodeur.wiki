## 2.8 Graphique rapide

Cliquer sur le bouton `Graphique`, dans l'onglet `Graphique ` affichera le graphique à partir des dernières données enregistrées.

![48](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/48.jpg)

_Figure 48. : Interface graphique du logiciel de l'encodeur pour afficher le graphique_

Un graphique apparaîtra dans l'espace dédié, et s'affichera par rapport aux dernières données enregistrées avec :

– 
    Le titre du graphique sera le nom du fichier des données.
–
    L'axe des abscisses représente le temps des données enregistrées en secondes. 
–
    La vitesse enregistrée (bleu) en m/s est affichée avec son échelle sur le côté gauche.
–
    La position enregistrée (rouge) en m est affichée avec son échelle sur le côté droit.

![49](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/49.JPG)

_Figure 49. : Exemple de graphique_

**Note**: Le fichier de données utilisé pour afficher le graphique est basé sur le dernier chemin du dossier + fichier sauvegardé.

**Note**:  Le graphique cherche le dernier numéro de fichier consécutif. Cela signifie par exemple que si on a des fichiers de 00 à 05, mais que le 04 est manquant, le 03 sera affiché sous forme de graphique.