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

Comme évoqué dès le premier chapitre, la **vision** ne se résume pas à acquérir et filtrer des images, il s'agit aussi d'en réaliser des **interprétations complexes** à la manière de notre cerveau.

Pour répondre à des problèmes complexes de **vision par ordinateur**, on utilise depuis les années 2010 ce que l'on appelle des **réseaux de neurones convolutifs** (CNN).
Il s'agit d'un type particulier de "**réseaux de neurones**" (NN), des modèles de Machine-Learning imitant dans une certaine mesure le fonctionnement des neurones humain pour apprendre à générer des variables de sortie désirées à partir d'une sélection de variables d'entrée.

Mais avant toute chose, nous allons voir une sélection de **problèmes classiques** de vision par ordinateur qu'un CNN est capable de résoudre.

Il existe de **nombreuses problématiques** de vision par ordinateur auxquelles on peut répondre avec un CNN.
Lors de ce cours, nous nous concentrerons sur **2 d'entre elles** : 

* La **classification d'images**.

* La **segmentation d'images**.

Voyons la définition de chacun de ces types de problèmes, leurs enjeux, et comment évaluer les performances d'une solution.

### La classification d'images

En sciences des données, on appelle **classification** le fait d'associer une variable **qualitative** ou **quantitative discrète** appelée "**label**" (ou "étiquette") à des observations d'une sélection de variables.
Ce label correspondra à une catégorie dans laquelle on veut ranger une observation, que l'on appelle sa "**classe**".
On appelle un **modèle** conçu pour prédire le label d'une observation un "**classifieur**".

Dans le cas de la **classification d'images**, on cherche à associer une **identification** à une image numérique, afin d'en caractériser le contenu.
On définit en général un **ensemble fini de labels** possibles, correspondant aux classes que nous avons retenues pour un problème donné.

Il existe différents types de classification suivant le nombre de labels possibles et/ou attribuables à une observation.

#### Classification binaire

Dans les cas où il n'y a que **2 labels possibles**, on parlera de **classification binaire**.
Il s'agit du type de classification le plus simple, servant de base aux autres formes de classification.

Elle revient à décider si une observation appartient ou non à une classe donnée.
Si le classifieur détermine que l'observation appartient bien à cette classe on parlera de "**prédiction positive**".
Dans le cas contraire, on parlera de "**prédiction négative**".

Voici un exemple de classification binaire :

Nous voulons déterminer si une photographie d'oiseau représente un _Bombycilla garrulus_ ou non.
Il n'y aura donc que 2 labels possibles pour le classifieur, et nous choisissons "True" ou "False" : soit l'image représente un _Bombycilla garrulus_, soit elle représente un autre oiseau.
"True" correspond donc à une prédiction positive, et "False" à une prédiction négative.

![Classification binaire](img/Chap3_binary_classification.png)

Un modèle de type "réseau de neurones" (NN) tels que ceux que nous allons traiter dans ce chapitre ne peut pas directement retourner une variable qualitative ou quantitative discrète.
Pour réaliser une classification binaire, un NN retournera une variable **quantitative continue** appelée "**logit**".
Pour une observation en entrée, cette valeur sera plus ou moins grande suivant si le modèle prédit un label plutôt que l'autre.

Les logits sont en général convertis en une valeur entre 0 et 1 par une **fonction de sortie**, afin d'être interprétables comme une **probabilité prédite** que le label positif soit correct.
Nous donnerons plus tard dans ce chapitre la fonction couramment utilisée.

On applique alors un **seuil** (par défaut 0.5) au-dessus duquel on renvoie 1, et sinon 0.
Si 1 est renvoyé, cela veut dire que le modèle réalise une prédiction positive.
Sinon, le modèle réalise une prédiction négative.
Le label correspondant est alors renvoyé.

![Classification binaire par réseau de neurones](img/Chap3_binary_classification_neural_network.png)

Pour **évaluer les performances** d'un classifieur, on peut le tester sur des observations dont la classe est connue et **comparer ses prédictions à la réalité**.

Lorqu'un classifieur réalise une prédiction, il n'y a que **4 situations possibles** :

* Le classifieur réalise une prédiction positive et elle est correcte, on parle alors de "**vrai positif**" (noté TP).

* Le classifieur réalise une prédiction positive mais elle est fausse, on parle alors de "**faux positif**" (noté FP).

* Le classifieur réalise une prédiction négative et elle est correcte, on parle alors de "**vrai négatif**" (noté TN).

* Le classifieur réalise une prédiction négative mais elle est fausse, on parle alors de "**faux négatif**" (noté FN).

TP et TN correspondent donc à des **prédictions correctes**, alors que FP et FN correspondent à des **prédictions incorrectes**.

Après avoir testé les prédictions d'un classifieur pour un certain nombre d'observations, on va en général compter les TP, FP, TN et FN, puis construire un tableau $2 \times 2$ avec leurs nombres.
Les colonnes correspondent aux prédictions (positive ou négative), et les lignes à la réalité (positive ou négative).
Ce type de représentation s'appelle une "**matrice de confusion**".

Elle permet de visualiser rapidement l'origine des erreurs commises par un classifieur, mais pour comparer 2 classifieurs entre eux on préfère souvent utiliser un **score unique** dérivé du nombre de TP, FP, TN et FN.
Voici quelques scores classiques :

* L'**exactitude** mesure le taux de prédictions correctes parmi toutes les prédictions réalisées.

$\frac{TP+TN}{TP+FP+TN+FN}$

On l'utilise quand les différents types de prédictions incorrectes sont comparables et que les observations des 2 classes sont équilibrées.

* La **précision** mesure le taux de prédictions positives correctes parmi toutes les prédictions positive.

$\frac{TP}{TP+FP}$

On l'utilise lorsque l'on veut plutôt éviter les faux positifs.

* Le **rappel** mesure le taux de prédictions positives correctes parmi toutes les observations qui auraient dû recevoir une prédiction positive.

$\frac{TP}{TP+FN}$

On l'utilise lorsque l'on veut plutôt éviter les faux négatifs.

* Le **score F1** est la moyenne harmonique de la précision et du rappel.

$\frac{2}{\frac{1}{precision}+\frac{1}{rappel}}$

Ces 2 scores étant antagonistes, il permet de sélectionner un compromis.
On le préfère à l'exactitude lorsque les observations devant être classées positives sont très minoritaires.

**Il n'y a donc pas de score idéal**, tout dépend du type de prédictions incorrectes que l'on veut minimiser / du type de prédictions correctes que l'on veut maximiser pour répondre à un problème de vision par ordinateur donné.

Voici une illustration d'une matrice de confusion pour une classification multiclasse, avec la détermination des différents scores :

![Matrice de confusion pour une classification binaire](img/Chap3_confusion_matrix_binary.gif)

#### Classification multiclasse

Dans les cas où il y a plus de **2 labels possibles**, on parlera de **classification multiclasse**.

Voici un exemple de classification multiclasse :

Nous voulons déterminer si une photographie d'oiseau représente un _Bombycilla garrulus_, un _Cyanocitta stelleri_ ou un _Perisoreus canadensis_.
Il y aura donc 3 labels possibles pour le classifieur. Nous avons choisi les noms vernaculaires de ces oiseaux : "bohemian_waxing", "Steller_jay" et "Canada_jay".

![Classification multiclasse](img/Chap3_multiclass_classification.png)

Pour réaliser une classification multiclasse, un modèle de type "réseau de neurones" (NN) va donner en sortie **autant de "logits" que de classes possibles**.
Chaque logit en sortie sera donc associé à un des labels définis pour notre problème.

En général, on applique ensuite à ces logits une **fonction de sortie** pour les convertir en valeurs entre 0 et 1.
Afin d'être interprétables comme des **probabilités prédites** d'appartenance à une classe, on ajoute la contrainte que la somme de ces valeurs doit être égale à 1.
Il s'agit donc d'une fonction différente de celle utilisée pour la classification binaire, que nous introduirons plus tard dans ce chapitre.

On retournera 1 pour la sortie ayant donné la probabilité la plus élevée, et 0 pour toutes les autres.
Ainsi, on sait quel label a été prédit par le NN.
Le label est alors renvoyé.

![Classification multiclasse par réseau de neurones](img/Chap3_multiclass_classification_neural_network.png)

Pour évaluer les performances d'un classifieur multiclasse, on peut généraliser le concept de **matrice de confusion** introduit pour la classification binaire.
Chaque colonne correspond à une classe prédite, et chaque ligne à une classe réelle.
Pour une série de tests sur un jeu d'observations, on remplit le tableau avec le nombre de prédictions d'une classe sachant la classe réelle.

La diagonale de la matrice correspond alors aux **prédictions correctes**, et le reste aux **prédictions incorrectes**.
L'**exactitude** du classifieur **toutes classes confondues** sera donc la trace de la matrice divisée par la somme de ses éléments.

On peut lire la matrice de confusion **classe par classe**, en identifiant pour chaque classe le nombre de TP, TN, FP et FN.
La **précision**, le **rappel** et le **score F1** sont alors calculés comme la moyenne des scores obtenus pour chaque classe.

Voici une illustration d'une matrice de confusion pour 5 classes $C_1$, $C_2$, $C_3$, $C_4$ et $C_5$, et l'identification des TP, TN, FP et FN pour la classe $C_3$ :

![Matrice de confusion pour une classification multiclasse](img/Chap3_confusion_matrix_multiclass.png)

Une fois encore, ce type de représentation permet d'identifier l'origine des erreurs : avec quelle autre classe une classe est-elle souvent confondue ?
Mais pour comparer rapidement 2 classifieur, on préfèrera utiliser un score global.

#### Classification multi-étiquette

Jusqu'à présent, nous avons considéré qu'on ne pouvait attribuer qu'un seul label à une observation.
Or, il n'est pas rare que l'on puisse attribuer plusieurs  catégories à une même image.

Dans les cas où on peut attribuer **plus 2 labels** à une même observation, on parlera de **classification multi-étiquette**.

Voici un exemple de classification multi-étiquette :

Nous voulons déterminer quelle est la couleur du plumage d'un oiseau sur une photographie, parmi les labels "white", "red", "green", "blue", "yellow", "orange", "brown", "gray" et "black".
Un oiseau pouvant avoir un plumage de plusieurs couleurs à la fois, plusieurs labels peuvent correspondre à une même image.
Par exemple, le _Bombycilla garrulus_ a un plumage brun, gris et jaune.

![Classification multi-étiquette](img/Chap3_multilabel_classification.png)

Pour réaliser une classification multi-étiquette, un modèle de type "réseau de neurones" (NN) va réaliser **autant de classifications binaires qu'il y a de labels possibles**.

Ce qui veut dire que le NN va renvoyer un logit pour chaque label possible, et à chacun sera appliqué la même **fonction de sortie** que pour la classification binaire, afin d'obtenir une valeur en 0 et 1.
Ces valeurs peuvent être interprétées comme des **probabilités prédites** que chaque label soit correct.

On applique à chacune de ces valeurs un **seuil** (par défaut 0.5) au-dessus duquel on retournera 1, ou sinon 0, pour chacun des labels possibles.
Pour chaque 1, on renvoie le label correspondant.

![Classification multi-étiquette par réseau de neurones](img/Chap3_multilabel_classification_neural_network.png)

|Nota Bene|
|:-|
|Pour la classification multiclasse, comme on ne peut attribuer qu'un label à une observation, nous faisons en sorte que la somme des probabilités prédites par le NN donnent 1.|
|Dans le cas de la classification multi-étiquette, une observation pouvant avoir plusieurs labels à la fois, on ne contraint pas la somme des probabilités prédites à donner 1.|

Pour évaluer les performances d'un classieur multi-étiquette, une matrice de confusion est peu utile, car elle ne permet pas d'identifier clairement l'origine des erreurs commises par le modèle.
En effet, plusieurs labels pouvant être attribués à une observation, il est impossible d'affirmer qu'une classe est confondue avec une autre.

C'est pourquoi on va généralement se contenter d'évaluer des scores sur un jeu d'observations de test.
L**exactitude** peut être calculée comme le nombre d'observations pour lesquelles tous les labels sont correctement prédits divisé par le nombre total d'observations.
On peut aussi évaluer la **précision**, le **rappel** et le **score F1** pour chaque label, puis faire une moyenne.

### La segmentation d'images



![Segmentation sémantique](img/Chap3_semantic_segmentation.png)

![Segmentation par instance](img/Chap3_instance_segmentation.png)

![Segmentation panoptique](img/Chap3_panoptic_segmentation.png)

![Indice de Jaccard](img/Chap3_Jaccard_index.gif)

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