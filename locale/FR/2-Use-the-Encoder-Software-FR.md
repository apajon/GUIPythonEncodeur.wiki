- [2 Utilisation du logiciel de l'encodeur](#2-utilisation-du-logiciel-de-l-encodeur)
  * [2.1 Ouvrir le logiciel d'enregistrement](#21-ouvrir-le-logiciel-d-enregistrement)
  * [2.2 Connexion à l'encodeur](#22-connexion---l-encodeur)
  * [2.3 Mesures affichées](#23-mesures-affich-es)
  * [2.4 Enregistrer les données](#24-enregistrer-les-donn-es)
  * [2.5 Réinitialiser la distance](#25-r-initialiser-la-distance)
  * [2.6 Intervalle de données](#26-intervalle-de-donn-es)
  * [2.7 Journal d'enregistrement de données](#27-journal-d-enregistrement-de-donn-es)
    + [2.7.1 Format du fichier](#271-format-du-fichier)
    + [2.7.2 Nom du fichier](#272-nom-du-fichier)
    + [2.7.3 Dossier](#273-dossier)
  * [2.8 Graphique rapide](#28-graphique-rapide)
  * [2.9 Language](#29-language)
  * [2.10 Paramètres de couleurs](#210-param-tres-de-couleurs)
    + [2.10.1 Le mode clair](#2101-le-mode-clair)
    + [2.10.2 Le mode sombre](#2102-le-mode-sombre)
    + [2.10.3 Personnaliser la couleur d'arrière plan](#2103-personnaliser-la-couleur-d-arri-re-plan)
    + [2.10.4 Personnaliser la couleur du texte](#2104-personnaliser-la-couleur-du-texte)
  * [2.11 Paramètres de style](#211-param-tres-de-style)
    + [2.11.1 Style](#2111-style)
    + [2.11.2 Le style par défault](#2112-le-style-par-d-fault)
  * [2.12 Menu aide](#212-menu-aide)
    + [2.12.1 À propos](#2121---propos)
    + [2.12.2 Aide sur Internet](#2122-aide-sur-internet)
    + [2.12.3 Wiki](#2123-wiki)

<small><i><a href='http://ecotrust-canada.github.io/markdown-toc/'>Table of contents generated with markdown-toc</a></i></small>

# 2 Utilisation du logiciel de l'encodeur

## 2.1 Ouvrir le logiciel d'enregistrement

Normalement, vous allez avoir un dossier `Encoder_Control` sur votre bureau, ouvrez-le.

![32](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/32.JPG)

_Figure 32. : Le bureau du RaspberryPi avec les raccourcis de contrôle du point d'accès_

Vous avec un exécutable `Encoder_Control_GUI`. Exécutez-le.

![33](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/33.JPG)

_Figure 33. : Dossier Encoder_Control_

Le RaspberryPi va demander comment exécuter ce logiciel. Sélectionner Exécuter (sans le termina).

**Note**: Exécuter va fournir de l'information additionnelle, mais principalement pour déboguer.

![34](https://github.com/apajon/GUIPythonEncodeur/blob/82c3b79f0fec7041edb303ac97dc88348e0c47e0/_IMAGES%20DOCUMENTATION/34.JPG)

_Figure 34. : Le bureau du RaspberryPi avec les raccourcis de contrôle du point d'accès.

Comme le logiciel est un paquet dans un fichier, il peut prendre du temps pour exécuter. Soyez patients!

![35](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/35.JPG)

_Figure 35. : Interface graphique principale du logiciel d'encodeur_

## 2.2 Connexion à l'encodeur

Cliquer sur _Connexion_, dans l'onglet _Connexion_ et un message _Connection succeed_ va apparaître.

_![36](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/36.jpg)_

_Figure 36. : Interface graphique du logiciel de l'encodeur avec une connexion réussie_

Si rien n'apparaît, ou la connexion échoue, essayez:

– 
    Débrancher/rebrancher l'encodeur.
– 
    Revenir à la section du logiciel de l'enncodeur et le réinstaller.
– 
    Contacter le développeur: adrien.pajon@gmail.com.

Si tout va bien, si vous déplacez la roue de l'encodeur, vous allez voir les numéros s'afficher relatifs aux mesures.

Chiquer sur `Déconnecter` va déconnecter l'encodeur.

## 2.3 Mesures affichées

Les mesures affichées, toutes dans l'onglet _Connexion_, en ordre de haut en bas sont:

-
    Le temps d'enregistrement: en secondes, affiche la durée depuis que le logiciel est ouvert.
-    
    La variation de position: Le nombre d'impulsions détectées par l'encodeur durant le dernier intervalle de temps avec une durée représentée par la variation de temps. 
-    
    La variation de temps: en millisecondes, l'intervalle de temps depuis la dernière impulsion de temps a été comptée, relativement au changmeent de position.
-
    Distance: en décimètres, la distance absolue totale mesurée par l'encodeur, en avançant and en reculant. La distance est seulement visuelle et n'est pas enregistrée.

Le taux de rafraîchissement (IPS) de l'affichage est de 10 Hz, même si la fréquence d'échantillonage des mesures est supérieure, car un rafraichissement plus rapide est trop vite pour être observable par l'oeil humain. 

![37](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/37.jpg)

_Figure 37. : Interface graphique du logiciel de l'encodeur avec des mesure de l'encodeur_

## 2.4 Enregistrer les données

Cocher sur la case _Enregistrement_, dans l'onglet _Connexion_, commence l'enregistrement des données dans un fichier journal.

![38](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/38.jpg)

_Figure 38. : Interface graphique avec la case enregistrement_

Une boite de message va s'ouvrir pour indiquer que la session d'enregistrement a commencé.

![39](https://github.com/apajon/GUIPythonEncodeur/blob/63555a6eb147f0d98f9cfbcde0f7cf748c96ecbe/_IMAGES%20DOCUMENTATION/39.jpg)

_Figure 39. : Interface graphique avec la boite de message qui indique que la session d'enregistrement a commencé_

Quand les mesures sont enregistrées, la case est cochée et le glisseur est vers la droite (le glisseur est seulement visuel).

![40](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/40.jpg)

_Figure 40. : Interface graphique quand les mesures sont enregistrées_

Décocher sur la casse enregistrement va arrêter l'enregistrement des mesures dans le fichier journal d'enregistrement et une boite de message va s'ouvrir pour indiquer que la session d'enregistrement s'est terminée.

![41](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/41.jpg)

_Figure 41. : Interface graphique avec la boite de message qui indique que la session d'enregistrement s'est terminée_

## 2.5 Réinitialiser la distance

Le bouton _Réinitialiser distance_, dans l'onglet _Connexion_, remet à 0 la distance affichée.

**Note**: la distance affichée est seulement visuelle et n'est pas enregistrée dans le fichier journal d'enregistrement.

![42](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/42.jpg)

_Figure 42. : Le bouton Réinitialiser distance sur l'interface graphique du logiciel de l'interface graphique l'encodeur_

## 2.6 Intervalle de données

Dans la section Intervalle de données, dans l'onglet _Options_, la période d'échantillonnage des impulsions minimale peut être sélectionnée. Elle est en millisecondes.

![43](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/43.jpg)

_Figure 43. : Interface graphique du logiciel de l'encodeur avec la section Intervalle de données_

**Note**: Cette valeur n'influence pas de taux de rafraîchissement des données affichées.

**Note**: La dernière valeur sauvegardée est utilisée même si ce n'est pas la valeur écrite au démarrage du système.

**Note**: Les valeurs possible minimales et maximales sont bloquées. Voir dans le fichier `config.cfg` dans la section `[encoder]`, les valeurs de `minivaluedataint `et `maxvaluedataint`. Elles doivent suivre les spécifications de l'encodeur.

![44](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/44.JPG)

_Figure 44. : Paramètres dans le fichier config.cfg de l'intervalle de données minimal et maximal_

## 2.7 Journal d'enregistrement de données

### 2.7.1 Format du fichier

Les données enregistrées sont sauvegardées dans in fichier texte (.txt) en format CSV.

La première ligne est la colonne d'entête du format CSV et le délimiteur de colonne “, “.

**Note**: ne pas oublier l'espace après la virgule dans le délimiteur de colonne.

![45](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/45.JPG)

_Figure 45. : Example d'un fichier journal d'enregistrement de données_

Les données enregistrées sont:

-
    Le temps d'enregistrement: en secondes, affiche la durée depuis que le logiciel est ouvert.
-    
    La variation de position: Le nombre d'impulsions détectées par l'encodeur durant le dernier intervalle de temps avec une durée représentée par la variation de temps. 
-    
    La variation de temps: en millisecondes, l'intervalle de temps depuis la dernière impulsion de temps a été comptée, relativement au changmeent de position.
– Index déclenché: Je ne sais pas ce que c'est car je ne l'ai pas utilisé. Regarder la documentation de Phidget22 pour plus d'informations.

### 2.7.2 Nom du fichier

VOus pouvez choisir le nom du fichier avec _Fichier_, dans l'onglet _Options_.

![46](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/46.jpg)

_Figure 46. : Interface graphique du logiciel de l'encodeur pour choisir le nom du fichier_

**Note**: Le nom du fichier est automatiquement incrémenté en commençant avec 00 quand l'enregistrement des données commence. Les fichiers créés avec un nom quelconque de fichier “XXXX_” sont: XXXX_00.txt, XXXX_01.txt, XXX_02.txt, …

**Note**: Le dernier nom de fichier sauvegardé est utilisé même si ce n'est pas le nom de fichier écrit au démarrage du système.

### 2.7.3 Dossier

Vous pouvez choisir le chemin du dossier avec _Dossier_, dans l'onglet _Options_. Le chemin du dossier est où les données sont sauvegardées dans les fichiers journaux. Le dossier est automatiquement créé si nécessaire.

![47](https://github.com/apajon/GUIPythonEncodeur/blob/99ce15f744514a98cf63d3dd374ec92ab557715d/_IMAGES%20DOCUMENTATION/47.jpg)

_Figure 47. : Interface graphique du logiciel de l'encodeur pour choisir le dossier_

**Note**: si vous utilisez “./” au début du nom du dossier, le dossier va être le même que celui du logiciel.

**Note**: si vous utilisez seulement “./” comme nom de dossier, le fichier journal va être directement enregistré dans le dossier contenant le logiciel.

**Note**: ne mettez pas un “/” à la fin du nom du dossier. Sinon, le nom du dossier va être utilisé et vous allez obtenir:

– Nom du dossier: “./YYYY”

– Nom du fichier: “XXXX”

– Nom du fichier résultant “YYYYXXXX_00.txt”

**Note**: Le dernier chemin de dossier sauvegardé est utilisé même s'il n'est pas le chemin de dossier écrit au démarrage du système.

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

## 2.9 Language

 Vous pouvez choisir la langue à laquelle vous voulez que le texte dans le logiciel soit affiché. Pour y parvenir, choisir dans la barre de menu _Affichage_, plus _Language_, et vous pouvez choisir entre l'anglais (ENG) et le français (FR).

![50](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/50.jpg)

_Figure 50. : Comment choisir la langue_

**Note:** Quand vous fermez l'application, le paramètre de langue est sauvagardé pour quand vous le ré-ouvrez. 

## 2.10 Paramètres de couleurs

Nous avons conçu cette application pour être très personnalisable. L'utilisateur peut modifier des paramètres de couleur comme il veut. 

### 2.10.1 Le mode clair

Le mode clair est principalement fait de blanc et de légers tons de gris, et le texte est noir. Pour le choisir, sélectionner dans la barre de menu _Affichage_, puis _Couleurs_, puis _Mode clair_ (`CTRL `+ `C`).

![51](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/51.jpg)

_Figure 51. : Comment changer les couleurs pour le mode clair_

![52](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/52.jpg)

_Figure 52. : Le mode clair_

### 2.10.2 Le mode sombre

Le mode sombre est principalement fait de tons de gris foncé, et le texte est blanc. Pour le choisir, sélectionner dans la barre de menu _Affichage_, puis _Couleurs_, puis _Mode sombre_ (`CTRL `+ `S`).

![53](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/53.jpg)

_Figure 53. : Comment changer les couleurs pour le mode sombre_

![54](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/54.jpg)

_Figure 54. : Le mode sombre_

### 2.10.3 Personnaliser la couleur d'arrière plan

Pour choisir une couleur d'arrière-plan, sélectionner dans la barre de menu _Affichage_, puis _Couleur_, puis _Palette de couleur arrière-plan_ (`CTRL `+ `P`). Un nouvel onglet avec une palette de couleur va apparaître, dans lequel vous pouvez choisir la couleur que vous voulez pour l'arrière-plan.

![55](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/55.jpg)

_Figure 55. : Comment personnaliser la couleur d'arrière-plan_

![56](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/56.jpg)

_Figure 56. : La palette de couleurs_

![57](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/57.jpg)

_Figure 57. : Un example d'une couleur d'arrière-plan personnalisée_

### 2.10.4 Personnaliser la couleur du texte

Pour choisir la couleur du texte, choisir dans la barre de menu _Affichage_, puis _Couleur_, puis _Palette de couleur texte_ (`CTRL `+ `Q`). Un nouvel onglet avec une palette de couleur va apparaître, dans lequel bous pouvez choisir la couleur que vous voulez pour le texte.

![58](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/58.jpg)

_Figure 58. : Comment personnaliser la couleur du texte_

![59](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/59.jpg)

_Figure 59. : La palette de couleurs_

![60](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/60.jpg)

_Figure 60. : Un exemple d'une couleur de texte personnalisée_

## 2.11 Paramètres de style

### 2.11.1 Style

Pour choisir le style du texte, sélectionner dans la barre de menu _Affichage_, plus _Modifier le style_, puis _Style_ (`CTRL `+ `M`). Un nouvel onglet de personnalisation de style va apparaître, dans lequel vous pouvez choisir différents paramètres pour le texte comme le style, sa taille et quelques éléments de style.

![61](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/61.jpg)

_Figure 61. : Comment personnaliser le style_

![62](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/62.jpg)

_Figure 62. : La fenêtre de personnalisation du style_

![63](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/63.jpg)

_Figure 63. : Un exemple d'un style d'écriture personnalisé_

### 2.11.2 Le style par défault

Pour réinitialiser les paramètres de style d'écriture à ceux par défaut, choisir la dans la barre de menu _Affichage_, puis _Modifier le style_, puis _Style par défaut_ (`CTRL `+ `D`). Ces paramètre par défaut sont un style _MS Shell Dlg 2_ à une taille 8.

![64](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/64.jpg)

_Figure 64. : Comment réinitialiser les paramètres de style à ceux par défaut_

![65](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/65.jpg)

_Figure 65. : Le style par défaut_

## 2.12 Menu aide

### 2.12.1 À propos

Si l'utilisateur veut voir qui a participé au développement de cette application, il peut sélectionner dans la barre de menu _Aide_, puis _À propos_. Ça va ouvrir un nouvel onglet, où il y a un peu d'information. On peut également seulement cliquer sur l'onglet _À propos_ pour faire la même chose. 

![66](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/66.jpg)

_Figure 66. : Comment accéder à la section À propos_

![67](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/67.jpg)

_Figure 67. : La section À propos_

### 2.12.2 Aide sur Internet

Si l'utilisateur veut en savoir plus sur cette application, il peut sélectionner dans la barre de menu _Aide_, plus _Aide sur Internet_. Ça va ouvrir une page Internet sur le repo Git de cette application: [https://github.com/apajon/GUIPythonEncodeur/](https://github.com/apajon/GUIPythonEncodeur/).

![68](https://github.com/apajon/GUIPythonEncodeur/blob/549947c5cbfcb1a8c0bfb416c9aa58764c06ad19/_IMAGES%20DOCUMENTATION/68.jpg)

_Figure 68. : Comment accéder au repo Git de cette application_

### 2.12.3 Wiki
Si l'utilisateur veut accéder directement à ce Wiki à partir de l'application, il peut sélectionner dans la barre de menu _Aide_, puis _Wiki_. Ça va ouvrir une nouvelle page Internet directement à la racine de ce Wiki.

![69](https://github.com/apajon/GUIPythonEncodeur/blob/2c2de622c0be1493206547f4f04b08287ca42d12/_IMAGES%20DOCUMENTATION/69.jpg)

_Figure 69. : Comment accéder au Wiki à partir de l'application_