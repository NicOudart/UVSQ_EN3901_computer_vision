# Exercice 2 : traitement d'une image 

## Sujet

Le but de cet exercice est de traiter une image afin d'en extraire l'information pertinente en vue de son analyse.
Vous la trouverez [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Nazca_sapo.jpg).

Il s'agit d'une image JPEG d'un des géoglyphes de Nazca, nommé "Las manos" et parfois surnommé "El sapo" pour sa forme de crapaud avec de grandes mains :

![Image exemple de l'Exercice 2](img/Ex2_example_image_nazca_sapo.png)

Cette photographie a été prise depuis un mirador sur le site archéologique des lignes de Nazca au Pérou.
Elle a été retouchée afin d'améliorer son contraste.

Au fur et à mesure des questions, nous mettrons au point une chaîne de traitement de cette image.
L'idée sera de réorienter l'image pour mettre le géoglyphe "à l'endroit", puis d'en récupérer les contours et les coins.

## Question 1 : analyse spectrale de l'image

Une bonne pratique quand on veut comprendre la structure d'une image est commencer par en faire une analyse spectrale.

Importez l'image et convertissez-la en niveaux de gris.
Appliquez-lui une FFT 2D, puis affichez le module en dB du spectre 2D obtenu, avec la convention FFTshift.
On utilisera un fenêtrage pour réduire l'influence des lobes secondaires.

* Commentez le spectre obtenu, en le mettant en perspective avec l'image de base.

## Question 2 : lissage de l'image

Afin de réduire le bruit dans l'image, et d'en faire disparaitre les plus petits motifs, nous allons lui appliquer un filtre de lissage.

* Quel kernel utiliser pour générer un filtre gaussien de dimensions $5 \times 5$ ?

Implémentez ce filtre gaussien, et testez-le sur notre image pour différentes valeurs d'écart-type $\sigma_1$.

* Avec votre implémentation, comment sont gérés les bords de l'image lors de la convolution ?

* Quel est l'effet de diminuer ou d'augmenter $\sigma_1$ ? Que risque-t-on avec un $\sigma_1$ trop faible ou trop fort ?

* Quel serait l'effet d'utiliser un kernel plus petit ($3 \times 3$) ou plus grand ($9 \times 9$) ?

Cherchez une valeur de $\sigma_1$ qui permette de réduire le bruit, tout en conservant au mieux le géoglyphe que l'on veut étudier.
Il n'y a pas de compromis parfait, à vous de choisir.

* Si vous réalisez une analyse spectrale de l'image obtenue après lissage, qu'observez-vous sur le module du spectre ?
Est-ce le résultat attendu ?

## Question 3 : filtrage passe-haut

Pour faire ressortir le géoglyphe, qui est constitué de motifs de périodes courtes, par rapport au reste du paysage, qui est constitué de motifs de périodes longues, on va chercher à appliquer à notre image un filtre passe-haut.
En effet, on voit assez nettement sur l'image que les variations de la luminosité du sol sur lequel le géoglyphe est dessiné varie avec une large période horizontalement et verticalement.

Implémentez un filtre passe-haut avec masquage gaussien, et testez-le sur notre image pour différentes valeurs d'écart-type $\sigma_2$.

* Que va permettre de contrôler $\sigma_2$ ? Qu'observez-vous en diminuant ou augmentant $\sigma_2$ ?

Cherchez une valeur de $\sigma_2$ qui permette de réduire l'influence des variations de luminosité du sol, tout en conservant au mieux le géoglyphe que l'on veut étudier.
Encore une fois, il n'y a pas de compromis parfait, c'est à vous de choisir.

* Si vous réalisez une analyse spectrale de l'image obtenue après filtrage passe-haut, obtenez-vous bien le spectre attendu ?

## Question 4 : détection de contours

## Question 5 : squelettisation

## Question 6 : détection de lignes

## Question 7 : rotation de l'image

## Question 8 : détection de coins