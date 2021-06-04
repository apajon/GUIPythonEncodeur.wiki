## 2.6 Intervalle de données

Dans la section Intervalle de données, dans l'onglet _Options_, la période d'échantillonnage des impulsions minimale peut être sélectionnée. Elle est en millisecondes.

![43](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/43.jpg)

_Figure 43. : Interface graphique du logiciel de l'encodeur avec la section Intervalle de données_

**Note**: Cette valeur n'influence pas de taux de rafraîchissement des données affichées.

**Note**: La dernière valeur sauvegardée est utilisée même si ce n'est pas la valeur écrite au démarrage du système.

**Note**: Les valeurs possible minimales et maximales sont bloquées. Voir dans le fichier `config.cfg` dans la section `[encoder]`, les valeurs de `minivaluedataint `et `maxvaluedataint`. Elles doivent suivre les spécifications de l'encodeur.

**Note**: La valeur de l'intervalle de données (en millisecondes) est affichée sur la barre de statut (en bas du programme).

![44](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/44.JPG)

_Figure 44. : Paramètres dans le fichier config.cfg de l'intervalle de données minimal et maximal_