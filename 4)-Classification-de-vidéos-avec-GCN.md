# Expérimentation

Voici le pipeline de la solution mise en place pour l'entrainement d'un GCN. Pour chaque bloc, le module python correspondant est indiqué sur le schéma et je détaille ultérieurement le principe de fonctionnement.  

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/entrainement.PNG)

Le code de cet entrainement [se situe ici](https://github.com/NthnMgns/SLR_LIFAT/tree/master/Python/GatedGCN).

## Datasets

Première étape, le [dataset](https://github.com/dxli94/WLASL). Il s'agit d'un ensemble de vidéo de différents mots du langage des signes. Il compte 2000 classes et 10 vidéos en moyenne par classe. Toute la démarche pour l'installation est décrite sur le lien Github donné précédemment.

## Traitement vidéo - Openpose

Seconde étape, transformation des vidéos. L'entrée d'un GCN est un graph, il faut donc transformer nos vidéos de manière à former un graph pertinent et discriminant entre les signes. En effet, le GCN ici fait de la classification de graphs, il faut donc créer des graphs qui soient discriminants via les noeuds et les arcs. Avant de former des graphs dans le bloc **Transform**, une étape de pré-traitement est nécessaire. Ce traitement a pour but de réduire la quantité de données que représente une vidéo. On transforme donc nos vidéos en fichiers JSON comprenant les keypoints du squelette humain frame par frame pour chaque vidéo avec Openpose (voir page consacrée ou le compte-rendu 8/9 pour plus de détails).

Ces fichiers JSON ont le format suivant : 
* classId_itemId.json
* { ["frame" : frameId , "keypoints" : keypoints1], ["frame" : frameId + 1 , "keypoints" : keypoints2], ... }

Avec : 
* keypoints un dictionnaire de la forme : 
* { "pose_keypoints_2d" : tableau de 3*25 valeurs, "hand_left_keypoints_2d" : tableau de 3 * 21 valeurs, "hand_right_keypoints_2d" : tableau de 3 * 21 valeurs }

## Transform

La seconde transformation se fait dans le module pyhton _builder_. Ce dernier récupère les fichiers JSON enregistrés et les transforme en graph dans un format [DGL](https://docs.dgl.ai/en/0.4.x/install/index.html). Il s'agit d'une librairie python de graph spécialisé pour l'apprentissage de GCN.

La structure des graphs construits est la suivante : 

![](schemaGraph.PNG)

Chaque noeud correspond à un keypoints avec sa position spatial (x,y), son score d'openpose (s), son instant dans la vidéo (f), et sa position dans le squelette (définie par catégorie en one-hot).

La matrice A est une matrice d'affinité entre noeuds. A_ij_ correspond à l'affinité entre le noeud i et j. L'affinité sert à relier les noeuds qui sont proches selon un certain seuil. Elle permet donc de construire et de donner une valeur aux arcs. Elle est défini avec des distances spatiales, temporelles et de positions. 

* Spatiale est la norme euclidienne entre la position de deux keypoints.
* Temporelle la norme euclidienne entre deux frames
* De position correspond aux nombres de liaisons séparant deux keypoints dans le squelette.

## Loader

Cette étape est une procédure de Pytorch, elle permet juste de transférer les données dans un DataLoader objet nécessaire à l'entrainement.

## Train 

Bloc d'entrainement. Il est disponible en module python avec main ou dans un [Jupiter Notebook ici](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Python/GatedGCN/GatedGCN.ipynb). En exécutant ce script on réalise tout le processus du dataset jusqu'à l'enregistrement du modèle entraîné. 

L'ensemble des graphs est splité en un ensemble d'entrainement, de test et de validation. L'entrainement s'effectue ensuite jusqu'à ce que le loss de la validation augmente. A chaque augmentation du loss de la validation, le taux d'apprentissage diminue et on continue l'entrainement. Ce dernier s'arrête lorsque le taux d'apprentissage est inférieur à un certain seuil.

Tous les paramètres utilisés pour l'apprentissage et la construction des graphs sont défini dans [ce fichier](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Python/GatedGCN/graph_classification_GatedGCN.json).

## Résultats

On retrouve l'ensemble des résultats et des tests dans les [comptes rendus](https://github.com/NthnMgns/SLR_LIFAT/tree/master/Compte-Rendu) de 7 à 9.