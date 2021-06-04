## 2.7 Journal d'enregistrement de données

### 2.7.1 Format du fichier

Les données enregistrées sont sauvegardées dans in fichier texte (.txt) en format CSV.

La première ligne est la colonne d'entête du format CSV et le délimiteur de colonne est `,`.

**Note**: ne pas oublier l'espace après la virgule dans le délimiteur de colonne.

![45](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/45.JPG)

_Figure 45. : Example d'un fichier journal d'enregistrement de données_

Les données enregistrées sont:

-
    Le temps d'enregistrement: en secondes, affiche la durée depuis que le logiciel est ouvert.
-    
    La variation de position: Le nombre d'impulsions détectées par l'encodeur durant le dernier intervalle de temps avec une durée représentée par la variation de temps. 
-    
    La variation de temps: en millisecondes, l'intervalle de temps depuis la dernière impulsion de temps a été compté, relativement au changement de position.
- 
    Index déclenché: Je ne sais pas ce que c'est, car je ne l'ai pas utilisé. Regarder la documentation de Phidget22 pour plus d'informations.

### 2.7.2 Nom du fichier

Vous pouvez choisir le nom du fichier avec `Fichier`, dans l'onglet `Options`.

![46](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/46.jpg)

_Figure 46. : Interface graphique du logiciel de l'encodeur pour choisir le nom du fichier_

**Note**: Le nom du fichier est automatiquement incrémenté en commençant avec 00 quand l'enregistrement des données commence. Les fichiers créés avec un nom quelconque de fichier `XXXX_` sont: `XXXX_00.txt`, `XXXX_01.txt`, `XXX_02.txt`, …

**Note**: Le dernier nom de fichier sauvegardé est utilisé même si ce n'est pas le nom de fichier écrit au démarrage du système.

**Note**: Le nom du fichier dans lequel le journal d'enregistrement des données sera sauvegardé est indiqué sur la barre de statut (en bas).

### 2.7.3 Dossier

Vous pouvez choisir le chemin du dossier avec `Dossier`, dans l'onglet `Options`. Le chemin du dossier est où les données sont sauvegardées dans les fichiers journaux. Le dossier est automatiquement créé si nécessaire.

![47](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/47.jpg)

_Figure 47. : Interface graphique du logiciel de l'encodeur pour choisir le dossier_

**Note**: si vous utilisez `./` au début du nom du dossier, le dossier va être le même que celui du logiciel.

**Note**: si vous utilisez seulement `./` comme nom de dossier, le fichier journal va être directement enregistré dans le dossier contenant le logiciel.

**Note**: ne mettez pas un `/` à la fin du nom du dossier. Sinon, le nom du dossier va être utilisé et vous allez obtenir:

-
    Nom du dossier: `./YYYY`
- 
    Nom du fichier: `XXXX`
- 
    Nom du fichier résultant `YYYYXXXX_00.txt`

**Note**: Le dernier chemin de dossier sauvegardé est utilisé même s'il n'est pas le chemin de dossier écrit au démarrage du système.

**Note**: Le nom du dossier est inscrit sur la barre de statut (en bas).
