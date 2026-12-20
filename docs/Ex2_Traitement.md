# Exercice 2 : traitement d'une image 

## Sujet

Le but de cet exercice est de traiter une image afin d'en extraire l'information pertinente en vue de son analyse.
Vous la trouverez [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Nazca_sapo.jpg).

Il s'agit d'une image JPEG d'un des géoglyphes de Nazca, nommé "Las manos" et parfois surnommé "El sapo" pour sa forme de crapaud avec de grandes mains :

![Image exemple de l'Exercice 2](img/Ex2_example_image_nazca_sapo.png)

Cette photographie a été prise depuis un mirador sur le site archéologique des lignes de Nazca au Pérou.
Elle a été retouchée afin d'améliorer son contraste.

Au fur et à mesure des questions, nous mettrons au point une chaîne de traitement de cette image.
L'idée sera de récupérer les contours et les coins du géoglyphes, et de le réorienter de manière à ce qu'il soit "à l'endroit".

## Question 1 : analyse spectrale de l'image

Une bonne pratique quand on veut comprendre la structure d'une image est commencer par en faire une analyse spectrale.

Importez l'image et convertissez-la en niveaux de gris.
Appliquez-lui une FFT 2D, puis affichez le module en dB du spectre 2D obtenu, avec la convention FFTshift.
On utilisera un fenêtrage pour réduire l'influence des lobes secondaires.

* Commentez le spectre obtenu, en le mettant en perspective avec l'image de base.

## Question 2 : lissage de l'image

Afin de faire ressortir le géoglyphe, nous allons essayer de réduire le bruit dans l'image, et d'en faire disparaitre les plus petits motifs, en appliquant un filtre de lissage.

* Quel kernel utiliser pour générer un filtre gaussien de dimensions $5 \times 5$ ?

Implémentez ce filtre gaussien, et testez-le sur notre image pour différentes valeurs d'écart-type $\sigma_1$.

* Avec votre implémentation, comment sont gérés les bords de l'image lors de la convolution ?

* Quel est l'effet de diminuer ou d'augmenter $\sigma_1$ ? Que risque-t-on avec un $\sigma_1$ trop faible ou trop fort ?

* Quel serait l'effet d'utiliser un kernel plus petit ($3 \times 3$) ou plus grand ($9 \times 9$) ?

Cherchez une valeur de $\sigma_1$ qui permette de réduire le bruit, tout en conservant au mieux le géoglyphe que l'on veut étudier.
Il n'y a pas de compromis parfait, à vous de choisir.

* Si vous réalisez une analyse spectrale de l'image obtenue après lissage, qu'observez-vous sur le module du spectre ?
Est-ce le résultat attendu ?

Enregistrez l'image obtenue après le lissage choisi au format PNG.

## Question 3 : filtrage passe-haut

Pour faire ressortir encore plus le géoglyphe, qui est constitué de motifs de périodes courtes, par rapport au reste du paysage, qui est constitué de motifs de périodes longues, on va chercher à appliquer à notre image un filtre passe-haut.
En effet, on voit assez nettement sur l'image que les variations de la luminosité du sol sur lequel le géoglyphe est dessiné varie avec une large période horizontalement et verticalement.

Implémentez un filtre passe-haut avec masquage gaussien, et testez-le sur notre image pour différentes valeurs d'écart-type $\sigma_2$.

* Que va permettre de contrôler $\sigma_2$ ? Qu'observez-vous en diminuant ou augmentant $\sigma_2$ ?

Cherchez une valeur de $\sigma_2$ qui permette de réduire l'influence des variations de luminosité du sol, tout en conservant au mieux le géoglyphe que l'on veut étudier.
Encore une fois, il n'y a pas de compromis parfait, c'est à vous de choisir.

* Si vous réalisez une analyse spectrale de l'image obtenue après filtrage passe-haut, obtenez-vous bien le spectre attendu ?

L'image obtenue contient des valeurs négatives...

* Pourquoi ? Comment faire pour respecter les conventions d'encodage d'une image numérique sur 8 bits (avec des valeurs allant de 0 à 255) ?

Implémentez ce correctif et enregistrez l'image obtenue avec votre filtrage passe-haut au format PNG.

## Question 4 : détection de contours

Maintenant que nous avons fait ressortir le géoglyphe de l'image, nous allons essayer d'en récupérer les contours.

Appliquez à notre image un filtrage de Sobel.

* A quoi correspond l'image obtenue en sortie du filtrage ? S'agit-il directement de contours ? Expliquez.

Appliquez à l'image obtenue après filtrage de Sobel un seuil, afin de choisir les pixels considérés comme "contours".
Les "contours" seront mis à 1, le reste des pixels à 0.

Testez différentes valeurs de seuils, et choisissez un compromis entre détecter le géoglyphe et ne pas détecter trop de bruit.

* Vous observez sûrement que les "lignes" de Nazca présentent dans l'image ont l'air comme dédoublées. Selon vous, d'où vient ce problème ?

Enregistrez l'image obtenue après filtrage de Sobel et seuillage en format PNG.

## Question 5 : fermeture et squelettisation

Afin de régler le problème des contours dédoublés, qui peuvent gêner notre interprétation, nous allons appliquer 2 opérations morphologiques : une fermeture afin de combler le vide entre les 2 contours, et une "squelettisation" afin de réduire l'épaisseur d'un contour à 1 pixel.

Commencez par appliquer une opération de fermeture à l'image obtenue après filtrage de Sobel et seuillage, en utilisant un élément structurant circulaire :

* Comment choisissez-vous la dimension de l'élément structurant pour combler l'espace entre les doubles contours ?

Enregistrez l'image obtenue après l'opération de fermeture au format PNG.

Passons à l'opération de squelettisation :

|Squelettisation morphologique|
|:-|
|En morphologie mathématique, on appelle "squelette" la représentation la plus fine possible d'une forme.|
|Sur une image binaire, le résultat est un ensemble de lignes d'épaisseur 1 pixel centrées dans la forme d'origine.|
|La bibliothèque **Scikit-image** propose une implémentation de la "squelettisation" avec la méthode _skeletonize_ du module _morphology_.|

Faites des recherches pour comprendre comment la méthode _skeletonize_ fonctionne, et appliquez-là notre image obtenue après fermeture morphologique.
Enregistrez ensuite le résultat au format PNG.

* Une autre approche pour obtenir des contours de 1 pixel d'épaisseur aurait pu être de réduire les dimensions de l'image originale.
Que risque-t-on lorsque l'on applique une réduction à une image ?
Que devrions-nous ajouter comme traitement pour éviter ce problème ?

## Question 6 : détection de lignes

Maintenant que nous avons récupéré les contours de l'image, en nous assurant qu'ils avaient une épaisseur de 1 pixel, nous allons essayer de détecter les lignes dans cette image, afin de récupérer le géoglyphe.

Appliquez la transformez de Hough aux contours récupérés par squelettisation, et affichez l'accumulateur obtenu.

* Commentez l'accumulateur obtenu, en le mettant en perspective avec les contours extraits de l'image.

Mettons que nous voulons récupérer la pente et l'ordonnée à l'origine de la ligne traversant le "crapaud" de la tête au pied.

* Dans l'accumulateur, pouvez-vous repérer le pic correspondant à cette ligne ? 

Récupérez ce pic en utilisant la méthode vue en cours, avec des paramètres pertinents.
Convertissez ses coordonnées dans l'accumulateur en une pente et une ordonnée à l'origine de l'image.

Afin de vérifier que vous avez retenu le bon pic dans l'accumulateur, tracez la droite correspondant à cette ligne par dessus l'image originale.
Enregistrez le résultat au format PNG.

## Question 7 : rotation de l'image

Nous allons maintenant nous servir de la pente de la ligne que nous avons récupérée pour "réorienter" l'image.

Appliquez à l'image originale une rotation de manière à ce que la ligne soit alignée avec la verticale.

* Avez-vous choisi une rotation avec ou sans expansion ? Pourquoi ?

* Comment avez-vous choisi l'angle de rotation pour arriver à ce résultat ?

Enregistrez l'image obtenue après rotation au format PNG.

## Question 8 (bonus) : détection de coins

Récupérez l'image "réorientée", et 