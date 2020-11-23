# Les GCNs

GCN est l'abréviation de Graph Convolutional Network. Il s'agit d'un type de réseaux applicable aux graphs. On définit une convolution entre les noeuds des graphs d'une manière analogue aux CNN avec les images. L'article majeur est celui de [Kipf and Welling 2017](https://arxiv.org/abs/1609.02907).

Un cours de Polytech Tours à ce sujet est [disponible ici](http://romain.raveaux.free.fr/document/graph%20neural%20networks%20romain%20raveaux.pdf) ainsi qu'un [TD ici](http://romain.raveaux.free.fr/document/TP%20DI%20Graph%20Letter%20Classification%20Student-Correction.html).

Pour aller plus loin dans les GCNs, on trouve sur [cette page](https://towardsdatascience.com/benchmarking-graph-neural-networks-d644e0bf54d5) un article synthétisant les nombreux types de GCNs qui existent.

# Expérimentation 

Afin de me familiariser avec les GCNs et pouvoir les utiliser ensuite dans des vidéos, j'ai décidé de réaliser une classification d'image en utilisant ce type de réseau.

## Datasets

J'ai décidé de continuer de travailler sur [RWTH-PHOENIX-Weather Handshapes](https://www-i6.informatik.rwth-aachen.de/~koller/1miohands-data/):

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/RWTH.png)

## Transformation des données

En input d'un GCN doit se trouver un graph de la forme G = (A, N) avec A la matrice adjacente et N l'ensemble des noeuds du graph G. Cette partie va donc consister à passer des images à classifier/entraîner à des graphs représentants ces images.

Dans un premier temps, OpenPose transforme les images en keypoints. Pour ce dataset, nous n'avons que les mains, il faut donc transformer les keypoints des mains en graph. J'ai donc choisi cette représentation correspondant aux liaisons naturels de la main : 

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/Representation%20main%201.jpg)

Dans chaque noeud est stocké un angle, une longueur et un score : 
* L'angle est défini par le point précédent P1, le point dans lequel est stocké l'information P0 et le points suivant P2. Il est orienté et correspond à l'angle (P1, P0, P2).
* La longueur correspond à la distance entre le point stockant l'information et le point précédent.
* Le score correspond à la valeur attribuée par OpenPose traduisant la qualité de détection du points.

Voici le résultat :
 
![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/Main%20representation%20resultat.PNG)

## Méthode 

Une fois mes données transformés en graphs G = (A, N), je les split en un ensemble d’entraînement et un ensemble de test.
Avec le set d'entrainement je vais nourrir mon réseau. 
Ce dernier est écrit en PyTorch. Il nécessite donc la création d'une classe data.Dataset retournant une méthode __len__ et une méthode __getitem__. Dans un premier temps je me suis appuyé sur [le model du TD](http://romain.raveaux.free.fr/document/TP%20DI%20Graph%20Letter%20Classification%20Student-Correction.html) cité en haut de la page.
Vous pouvez trouver un [tuto Pytorch ici](https://pytorch.org/tutorials/beginner/deep_learning_60min_blitz.html). 

## Résultats

Le code est disponible sous [Jupyter Notebook ici](https://github.com/NthnMgns/SLR_LIFAT/blob/master/JupyterNotebook/GNN%20Classification.ipynb). Les modules python complémentaires sont [disponibles ici](https://github.com/NthnMgns/SLR_LIFAT/tree/master/Python).