## 2.8 Graphique rapide

Cliquer sur le bouton _Graphique_, dans l'onglet _Graphique_ va afficher le graphique à partir du dernier fichier journal de données enregistrées.

![48](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/48.jpg)

_Figure 48. : Interface graphique du logiciel de l'encodeur pour afficher le graphique_

Un graphique va apparaître dans l'espace dédié, et s'afficher par rapport au dernier fichier journal de données enregistrées avec:

– 
    Le nom du fichier journal utilisé pour le graphique va être le titre du graphique.
–
    L'axe des abcisses représente le temps des données enregistrées en secondes. 
–
    La vitesse enregistrée (bleu) en m/s est affichée avec son échelle sur le côté gauche.
–
    La position enregistrée (rouge) en m est affichée avec son échelle sur le côté droit.

![49](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/49.JPG)

_Figure 49. : Exemple de l'affichage d'un fichier journal sous forme de graphique_

**Note**: Le fichier journal utilisé pour afficher les données sous forme de graphique est basé sur le dernier chemin de dossier + fichier sauvegardé.

**Note**:  Le graphique cherche pour les dernier des fichiers journaux consécutifs. Ça signifie par exemple que si on a des fichiers de 00 à 05, mais le 05 est manquant, le 03 va être affiché sous forme de graphique.