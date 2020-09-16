# Expérimentation

Voici le pipeline de la solution mise en place pour l'entrainement d'un GCN. Pour chaque bloc, le module python correspondant est indiqué sur le schéma et je détaille ultérieurement le principe de fonctionnement.  

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/entrainement.PNG)

Le code de cet entrainement [se situe ici](https://github.com/NthnMgns/SLR_LIFAT/tree/master/Python/GatedGCN).

## Datasets

Première étape, le [dataset](https://github.com/dxli94/WLASL). Il s'agit d'un ensemble de vidéo de différents mots du langage des signes. Il compte 2000 classes et 10 vidéos en moyenne par classe. Toute la démarche pour l'installation est décrite sur le lien Github donné précédemment.

## Traitement vidéo 

Seconde étape, transformation des vidéos. L'entrée d'un GCN est un graph, il faut donc transformer nos vidéos de manière à former un graph pertinent et discriminant entre les signes. En effet, le GCN ici fait de la classification de graphs, il faut donc créer des graphs qui soient discriminants via les noeuds et les arcs. Avant de former des graphs dans le bloc **Builder**, une étape de pré-traitement est nécessaire. Ce traitement a pour but de réduire la quantité de données que représente une vidéo. On transforme donc nos vidéos en fichiers JSON comprenant les keypoints du squelette humain frame par frame pour chaque vidéo. 

Ces fichiers JSON ont le format suivant : 
* classId_itemId.json
* { ["frame" : frameId , "keypoints" : keypoints1], ["frame" : frameId + 1 , "keypoints" : keypoints2], ... }

Avec : 
* keypoints un dictionnaire de la forme { "pose_keypoints_2d" : tableau de 3*25 valeurs, "hand_left_keypoints_2d" : tableau de 3 * 21 valeurs, "hand_right_keypoints_2d" : tableau de 3 * 21 valeurs }

## Builder


## Loader

## Train 

## Résultats
