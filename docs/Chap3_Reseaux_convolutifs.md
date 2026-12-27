# Chapitre III : Réseaux de neurones convolutifs

Ce chapitre traitera des réseaux de neurones de base pour l'analyse d'images : les "Réseaux de Neurones Convolutifs" (CNN).
Il introduira en amont les principales problématiques de "vision par ordinateur" auxquelles les CNN peuvent répondre, ainsi que les réseaux de neurones plus classiques que sont les "perceptrons multicouches".
L'idée sera de comprendre l'intérêt des CNN par rapport aux perceptrons multicouches.

Nous nous concentrerons ici sur l'architecture : les méthodes pour déterminer les paramètres de ces réseaux de neurones feront l'objet du chapitre suivant.

![En-tête chapitre III](img/Chap3_header.png)

_SPOONER : "You are just a machine. An imitation of life. Can a robot write a symphony? Can a robot turn a canvas into a beautiful masterpiece?"_

_SONNY : "Can you?"_

**I Robot, film réalisé par Alex Proyas, 2004**

---

## Images exemples

Ce chapitre sera illustré par quelques images exemples.

Vous trouverez la première image [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Bohemian_waxwing.jpg).

Il s'agit d'une photographie d'un _Bombycilla garrulus_, aussi connu sous le nom de "Bohemian Waxwing", prise en 2023 à Boulder (Colorado, USA).

![Image exemple du Chapitre 3](img/Chap3_example_image_bohemian_waxwing.png)

Vous trouverez la seconde image [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Steller_jay.jpg)

Il s'agit d'une photographie d'un _Cyanocitta stelleri_, aussi connu sous le nom de "Steller's Jay", prise en 2023 au Rocky Mountain National Park (Colorado, USA).

![Image exemple du Chapitre 3](img/Chap3_example_image_Steller_jay.png)

Vous trouverez la troisième image [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Canada_jay.jpg)

Il s'agit d'une photographie d'un _Perisoreus canadensis_, aussi connu sous le nom de "Canada Jay", prise en 2023 au Rocky Mountain National Park (Colorado, USA).

![Image exemple du Chapitre 3](img/Chap3_example_image_Canada_jay.png)

Nous utiliserons ces images pour illustrer les problèmes de classification.

Vous trouverez la dernière image [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Bohemian_waxwing_2.jpg).

Il s'agit cette fois-ci d'une photographie d'un groupe de _Bombycilla garrulus_, également prise en 2023 à Boulder.

![Image exemple du Chapitre 3](img/Chap3_example_image_bohemian_waxwing_2.png)

Nous utiliserons cette image pour illustrer les problèmes de segmentation.

N'hésitez pas à aller regarder les détails de la prise de vue des différentes photographies dans les métadonnées des images !

## Problématiques de vision par ordinateur

### La classification d'images

![Classification binaire](img/Chap3_binary_classification.png)

![Classification multiclasse](img/Chap3_multiclass_classification.png)

![Classification multi-étiquette](img/Chap3_multilabel_classification.png)

![Matrice de confusion pour une classification binaire](img/Chap3_confusion_matrix_binary.gif)

![Matrice de confusion pour une classification multiclasse](img/Chap3_confusion_matrix_multiclass.png)

### La segmentation d'images

![Segmentation sémantique](img/Chap3_semantic_segmentation.png)

![Segmentation par instance](img/Chap3_instance_segmentation.png)

![Segmentation panoptique](img/Chap3_panoptic_segmentation.png)

![Indice de Jaccard](img/Chap3_Jaccard_index.gif)

### Autres problématiques

## Le Perceptron Multicouche (MLP)

### Copier les neurones

### Couches de normalisation

### Couches linéaires

### Couches d'activation

### Couches de sortie

### Architecture pour la classification d'images

### Les limites du perceptron multicouches

## Les Réseaux de Neurones Convolutifs (CNN)

### Copier le cortex visuel

### Couches convolutives

### Couches de réduction

### Couches d'augmentation

### Couches non-linéaires

### Couches totalement connectées

### Couches de sortie

### Architecture pour la classification d'images

### Architecture pour la segmentation d'images

## Vers le Deep Learning