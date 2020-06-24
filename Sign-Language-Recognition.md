# Classification d'images avec SVM

L'objectif de cette première partie est de bien prendre en main OpenPose en réalisant une classification d'image du langage des signes avec un SVM.

## Datasets

Le choix a été fait de travailler sur 2 datasets différents. Un très bien résolu, 1920x1080 et un autre moins bien résolu. L'un travaille uniquement sur les mains, le second sur l'ensemble du corps. 

Il s'agit du [LSA16 : handshape](http://facundoq.github.io/unlp/lsa16/) : 

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/LSA16.png)

Et du [RWTH-PHOENIX-Weather Handshapes](https://www-i6.informatik.rwth-aachen.de/~koller/1miohands-data/):

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/RWTH.png)

## Pipeline de la méthode 

On applique OpenPose à chacune des images. En sortie d'OpenPose on obtient pour chaque image un vecteur de 201 dimensions : 
* 25 keypoints x (x, y, score) pour le corps
* 21 keypoints x (x, y, score) pour la main gauche 
* 21 keypoints x (x, y, score) pour la main droite

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/Pipeline%20SVM%201.PNG)

On split ensuite l'ensemble de ces vecteurs obtenus pour former un ensemble de test et un ensemble d'entrainement. Avec ces deux ensembles, on entraîne et on teste un Support Vecteur Machine ([SVM](https://scikit-learn.org/stable/modules/classes.html#module-sklearn.svm)). 

![](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Media/Pipeline%20SVM%202.PNG)

## Résultats

Les codes sont disponibles sur des Jupyter Notebooks [ici](https://github.com/NthnMgns/SLR_LIFAT/blob/master/JupyterNotebook/SLR_LSA16_SVM.ipynb) et [ici](SLR_RWTH-PHOENIX-Weather_SVM.ipynb).

* Score pour LSA16 : 0.28 (+/- 0.06)
* Score pour RWTH : 0.77 (+/- 0.14)

Alors que le dataset LSA16 semble plus facile visuellement, le dataset RWTH a de meilleurs scores. Une des raisons vient du fait que les personnes sur les images du LSA16 portent des gants hors OpenPose a du mal à évaluer les keypoints des mains lorsque l'utilisateur possède des gants.

## Optimisation

Dans un but de gain de temps, les images sont pré-traités par OpenPose et le résultat obtenu est enregistré sous un format JSON. OpenPose possède un paramètre qui génère automatiquement les fichiers JSON pour chaque image. Ensuite il a fallu créer des [fonctions pour transformer](https://github.com/NthnMgns/SLR_LIFAT/blob/master/Python/myOpenpose.py) ces fichiers JSON en vecteur sur Python (Numpy).