# Chapitre II : Le traitement d'images, l'art du filtrage et de la transformation

Ce chapitre abordera les fondamentaux du traitement d'images numériques.
Il introduira entre autres les filtres et transformées qui sont à la base des outils "d'apprentissage profond" (ou "Deep Learning" en anglais) utilisés en "vision par ordinateur".

![En-tête chapitre II](img/Chap2_header.png)

_"Vibre la lumière, Chantez les couleurs, Il y met sa vie, Le bruit de son coeur._

_Et comme un bateau, Porté par sa voile, Doucement le pinceau, Glisse sur la toile._

_Et voilà l'homme, Qui croise avec ses yeux, Le temps d'un éclair, Le regard des dieux._

_Cézanne peint, Il laisse s'accomplir le prodige de ses mains._

_Cézanne peint, Et il éclaire le monde pour nos yeux qui n'voient rien."_

**Michel Berger & France Gall, Cézanne peint, 1985**

---

## Images exemples

Ce chapitre sera illustré par quelques images exemples.

Vous trouverez la première [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Prairie_dog.jpg).

Il s'agit d'une photographie d'un _Cynomys ludovicianus_, aussi connu sous le nom de "Black-tailed Prairie Dog", prise en 2022 à Boulder (Colorado, USA).

![Image exemple du Chapitre 2](img/Chap2_example_image_black_tailed_prairie_dog.png)

Par défaut, nous utiliserons cette image pour illustrer les différentes méthodes de traitement d'images.

Dans les cas spécifiques où nous avons besoin d'une image contenant des contours ou des coins bien définis, nous utiliserons une seconde image que vous trouverez [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Vizcacha.jpg).

Il s'agit d'une photographie d'une mosaïque représentant une _Lagidium peruanum_, aussi connue sous le nom de "Vizcacha del Norte", prise en 2025 à Huancayo (Pérou).

![Image exemple du Chapitre 2](img/Chap2_example_image_vizcacha.png)

Et dans les cas spécifiques où nous avons besoin d'une image avec des lignes ou des cercles à détecter, nous utiliserons une troisième image que vous trouverez [ici](https://github.com/NicOudart/UVSQ_EN3901_computer_vision/blob/master/images/Pika.jpg).

Il s'agit d'une photographie d'un _Ochotona princeps_, aussi connu sous le nom d' "American Pika", prise en 2022 au Rocky Mountain National Park (Colorado, USA).

![Image exemple du Chapitre 2](img/Chap2_example_image_pika.png)

N'hésitez pas à aller regarder les détails de la prise de vue des différentes photographies dans les métadonnées des images !

## Le traitement d'image

Lors du chapitre précédent, nous avons introduit le concept de "vision". 
Puis, nous avons parlé des problématiques liées à l'acquisition d'image avec une caméra.
Ensuite, nous avons parlé des problématiques liées à l'enregistrement d'images sous forme numérique.
Et enfin, nous avons introduit les concepts de "retouche" et "d'étalonnage" d'images.

La suite logique dans n'importe quel projet de vision par ordinateur est le **traitement d'image**.
Il s'agit de l'ensemble des **méthodes mathématiques** et **algorithmiques** "classiques" (hors IA) appliquables à des **images numériques** afin de les adapter à une méthode d'analyse, en faisant **ressortir des informations pertinentes**.

Le traitement d'images est une discipline qui remonte aux années 1960-1970, avec l'apparition des premiers ordinateurs modernes.

L'idée est qu'une image peut être considérée comme un signal discret 2D, et par conséquent on peut lui appliquer :

* Des manipulations **géométriques**, permettant d'adapter l'image selon un besoin spécifique en termes de dimensions, d'orientation, ou de translation spatiale.

* Des **filtres**, qui viennent modifier les valeurs des pixels de l'image pour faire **ressortir certaines propriétes spatiales** de l'image (les petits ou les gros élements, les contours, les coins, etc.).

* Des **transformations**, qui donnent accès à des **espaces de représentation différents** pour un image, permettant ainsi d'en tirer des **caractéristiques spatiales quantitatives** (fréquences horizontales ou verticales, lignes, cercles, etc.).

Ce chapitre vous présentera les outils de base en traitement d'image.
Il ne s'agira pas ici d'être exhaustif.
Nous nous attarderons en particulier sur les méthodes qui sont à l'origine de l'analyse d'images par IA, qui sera le sujet des 2 derniers chapitres de ce cours.

## Manipulations géométriques

Certaines applications de vision par ordinateur nécessitent d'adapter la dimension d'une image, de déplacer un objet sur une image, ou de changer son orientation.
Nous allons voir comment réaliser ces manipulations géométriques de base, et ce qu'elles impliquent en termes de reconstitution du signal contenu dans l'image.

### Agrandissement / réduction

Comme mentionné plus tôt, on peut considérer une image numérique comme un **signal 2D discret**.
Par conséquent, modifier les dimensions d'une image numérique revient à **rééchantillonner** ce signal.

C'est ce que l'on appelle du "**redimensionnement d'image**".
Lorsque l'on cherche à augmenter les dimensions d'une image (et donc son nombre d'échantillons), on parle d'un "**agrandissement**".
Lorsque l'on cherche à diminuer les dimensions d'une image (et donc son nombre d'échantillons), on parle d'une "**réduction**".

La grande problématique du redimensionnement d'image est de respecter le **théorème de Nyquist-Shannon** vu au chapitre précédent : pour représenter discrètement un signal n'ayant pas de composantes fréquentielles supérieures à $f_{max}$, il faut choisir une fréquence d'échantillonnage $f_s$ telle que $f_s > 2 f_{max}$.

Une image étant un signal 2D discret, il faut donc que la fréquence d'échantillonnage respecte ce critère vis-à-vis de la plus grand fréquence spatiale contenue dans l'image, **selon les axes horizontaux et verticaux**.
Pour rappel, si ce critère n'est pas respecté lors du redimensionnement, l'image redimensionnée risque de souffrir d'un phénomène appelé **aliasing**, qui sera visible sous la forme d'artefacts appelé "Moiré".

**Agrandir** une image revient à **augmenter sa fréquence d'échantillonnage** horizontale et verticale.
Il n'y a donc **aucun de risque d'enfreindre le critère de Nyquist-Shannon**.

Pour agrandir une image on va donc simplement appliquer l'algorithme suivant :

|Agrandissement d'une image|
|:-|
|- On **étend le maillage** de l'image en augmentant le nombre de lignes et de colonnes de la matrice par l'insertion de zéros avec un pas régulier.|
|- On **interpole** les valeurs de l'image initiale pour compléter les zéros.|

Voici une illustration de cet algorithme pour une image de $4 \times 4$ pixels agrandie pour faire $8 \times 8$ :

![Agrandissement d'une image](img/Chap2_upscaling.png)

**Réduire** une image revient à **réduire sa fréquence d'échantillonnage** horizontale et verticale.
Il y a donc un **risque d'enfreindre le critère de Nyquist-Shannon !**

Pour réduire les dimensions d'une image par un facteur entier, on peut appliquer l'algorithme suivant :

|Réduction d'une image|
|:-|
|- On applique un **filtre passe-bas** "anti-aliasing" afin de respecter le critère de Nyquist-Shannon.|
|- On **décime** l'image en enlevant des lignes et des colonnes à la matrice avec un pas régulier.|

Voici une illustration de cet algorithme pour une image de $8 \times 8$ réduite pour faire $4 \times 4$ :

![Réduction d'une image](img/Chap2_downscaling.png)

Dans le cas où les dimensions désirées ne correspondent pas à un facteur de réduction entier, la décimation ne suffit pas : on doit utiliser une méthode d'interpolation.

C'est pourquoi les méthodes de redimensionnement d'image impliquent en général de **choisir une technique d'interpolation 2D**.

Voici 4 techniques classiques :

* **Plus proches voisins** : le pixel interpolé prend la valeur du pixel le plus proche.

* **Bi-linéaire** : il s'agit d'une interpolation linéaire 2D à partir des 4 pixels voisins.

* **Bi-cubique** : il s'agit d'une interpolation cubique 2D à partir des 8 pixels voisins.

* **Lanczos** : le pixel est interpolé à partir des pixels voisins, avec des pondérations déterminées par une "fenêtre de Lanczos". 

Sous Python, on peut facilement redimensionner une image avec la méthode _resize_ de **Pillow**.

Mettons, que nous ayons importé une image avec **Pillow** sous la forme d'une variable _img_, et que nous voulons lui donner les dimensions $600 \times 600$.
Voici comment faire avec les 4 techniques d'interpolation que nous avons présentées :

~~~
img_resized_nearest = img.resize((600,600),Image.Resampling.NEAREST)
img_resized_bilinear = img.resize((600,600),Image.Resampling.BILINEAR)
img_resized_bicubic = img.resize((600,600),Image.Resampling.BICUBIC)
img_resized_lanczos = img.resize((600,600),Image.Resampling.LANCZOS)
~~~

Voici l'application de cette méthode avec différentes techniques d'interpolation pour augmenter les dimensions d'une version $100 \times 100$ de notre image d'un _Cynomys ludovicianus_ vers $500 \times 500$ :

![Exemples d'agrandissement avec différentes méthodes](img/Chap2_example_upscaling.png)

Et voici à présent l'application de la même méthode avec différentes techniques d'interpolation pour diminuer les dimensions d'une version $500 \times 500$ de notre image d'un _Cynomys ludovicianus_ vers $100 \times 100$ :

![Exemples de réduction avec différentes méthodes](img/Chap2_example_downscaling.png)

On peut faire les observations suivantes :

* La technique des "Plus proches voisins" est **la plus rapide**, mais elle donne un aspect "**pixelisé**" à l'image, ce qui en fait la méthode classique pour le "pixel art".

* La technique Lanczos est celle donnant le **meilleur résultat** sur notre exemple, mais elle est **plus coûteuse en calculs** et peut amplifier certains **artéfacts** dans l'image.

* Les techniques bi-linéaire et cubiques sont souvent considérées comme des **bons compromis**, la méthode bi-cubique donnant généralement un meilleur résultat.

|Nota Bene|
|:-|
|Lorsque l'on redimensionne une image, il faut bien garder à l'esprit que : |
|- **La réduction d'une image ne peut se faire sans perte d'information**.|
|- **L'agrandissement d'une image ne peut pas combler l'information manquante**.|

### Rotation / translation

Lorsqu'une application nécessite de **déplacer un objet à un emplacement donné** de l'image, par exemple pour le centrer, on utilise une combinaison de **translations horizontales et verticales**.

Il s'agit d'une opération très simple : on décale tous les pixels de l'image $I[x,y]$ d'un certain nombre de pas $\Delta x$ à l'horizontale et d'un certain nombre de pas $\Delta y$ à la verticale.

$I[x,y] = I[x - \Delta x , y - \Delta y]$

Mais il y a tout de même un problème : **que faire des pixels qui sortent de la matrice d'un côté, ou qui se retrouvent sans valeur de l'autre ?**

On utilise classiquement les 2 options suivantes :

* La **complétion par des zéros** : on peut supprimer les pixels qui sortent de la matrice, et compléter ceux qui se retrouvent sans valeur par des zéros.

* La **complétion cyclique** : on peut compléter les pixels sans valeurs et récupérant les pixels sortants, de manière à former un cycle.

Aucune des 2 options n'est idéale, on choisira l'une ou l'autre suivant les contraintes de notre application de vision par ordinateur.

Voici une illustration de ces 2 options pour une image de $8 \times 8$ :

![Translation d'une image](img/Chap2_translation.png)

Sous Python, avec **Pillow**, on peut appliquer à une image importée _img_ une translation de 50 pixels vers la droite et de 100 pixels vers le bas, avec complétion par des zéros, en utilisant la méthode _transform_ :

~~~
largeur, hauteur = img.size

img_translation = img.transform((largeur,hauteur),Image.Transform.AFFINE,(1,0,-50,0,1,-100))
~~~

Le premier argument de _transform_ permet de conserver les dimensions de l'image.

Le second argument correspond aux paramètres de la transformation affine à réaliser pour notre translation 2D.
Si on note $x$ et $y$ les positions horizontales et verticales des pixels :

$x = 1x + 0y - 50$
$y = 0x + 1y - 100$

Pour une translation vers la gauche ou vers le haut, il suffit alors de changer le signe du 50 ou du 100.

Si on veut appliquer la même translation à _img_, mais avec complétion cyclique, il faut utiliser _ImageChops.offset_ de **Pillow** :

~~~
img_translation = ImageChops.offset(img,50,100)
~~~

Lorsqu'une application nécessite de **modifier l'orientation d'un objet** de l'image, on utilise une opération de **rotation**.

Appliquer une rotation d'un angle $\theta$ aux pixels d'une image $I[x,y]$ autour de son centre $(c_x,c_y)$ revient à :

$I[x,y] = I[c_x + (x-c_x) cos(\theta) + (y-c_y) sin(\theta) , c_y - (x-c_x) sin(\theta) + (y-c_y) cos(\theta)]$

Un premier problème de cette opération est que $c_x + (x-c_x) cos(\theta) + (y-c_y) sin(\theta)$ et $c_y - (x-c_x) sin(\theta) + (y-c_y) cos(\theta)$ peuvent donner des valeurs non entières.
**La rotation d'une image numérique implique donc forcément une interpolation 2D**.

Les 4 mêmes méthodes d'interpolation que pour le redimensionnement d'images peuvent être utilisées ("Plus proches voisins", bi-linéaire, bi-cubique, Lanczos).

Un second problème est que suivant les dimensions de l'image et l'angle de rotation, une partie des pixels peuvent sortir de la matrice.
Il y a alors 2 options :

* La **découpe** : on ignore simplement les pixels sortant de la matrice.

* L'**expansion** : quitte à interpoler l'image, on la redimensionne pour qu'elle rentre dans la matrice.

En général, les pixels se retrouvant sans valeurs sont complétés par des zéros.

Voici une illustration de ces 2 options pour une image $8 \times 8$ :

![Rotation d'une image](img/Chap2_rotation.png)

Sous Python, on peut appliquer à une image importée avec **Pillow** _img_ une rotation par un angle de 45° avec interpolation bi-cubique en utilisant la méthode _rotate_:

~~~
img_rotation = img.rotate(45,resample=Image.Resampling.BICUBIC)
~~~

Par défaut, il s'agit de l'option avec découpe.
Si l'on veut en plus utiliser l'option avec expansion, il faut utiliser :

~~~
img_rotation = img.rotate(45,resample=Image.Resampling.BICUBIC,expand=True)
~~~

Voici l'application de translations (classique ou cyclique) et de rotations (classique ou avec expansion) à notre image d'un _Cynomys ludovicianus_ :

![Exemples de translation et rotation d'image](img/Chap2_example_translation_rotation.png)

Une fois encore, pour la translation comme pour la rotation, aucune option n'est pleinement satisfaisante.
On choisira l'une ou l'autre selon les besoins d'une application de vision par ordinateur.

## Filtrage linéaire

### Définition

Comme évoqué lors du Chapitre 1, en vision par ordinateur on cherche à reproduire les mécanismes de la vision humaine avec des machines.
Certains traitements réalisés par le cortex visuel humain peuvent être approchés en traitement d'images numériques par ce que l'on appelle des **filtres linéaires**, et plus particulièrement les filtres linéaires "invariant".

Donc, de nombreux traitements classiques en traitement d'image peuvent être définis comme des filtres linéaire ou des combinaisons de filtres linéaires.
Il s'agit d'un principe essentiel en vision par ordinateur, nous verrons dans les chapitres qu'ils sont à la base des outils d'IA utilisés pour analyser des images.

En traitement d'image, un filtre linéaire est une fonction $f$ qui prend en entrée une image $I$ et renvoie une nouvelle image $S = f(I)$.
Elle a les propriétés suivantes :

* **Additivité** :  soit 2 images $I_1$ et $I_2$, alors $f(I_1+I_2) = f(I_1) + f(I_2)$.

* **Homogénéité** : soit $I$ une image et un scalaire $\alpha$, alors $f(\alpha I) = \alpha I$.

Et si le filtre est en plus invariant, il a la propriété suivante :

* **Invariance** : si $S[x,y] = f(I[x,y])$ alors pour toute translation horizontale $\Delta x$ et verticale $\Delta y$ on a $f(I[x - \Delta x , y - \Delta y]) = S[x - \Delta x , y - \Delta y]$.

Un filtre linéaire invariant est entièrement caractérisé par sa **réponse impulsionnelle** $h$, une matrice 2D aussi appellée **noyau de convolution** ou "**kernel**" :

$S[x,y] = \sum_{i=-\infty}^{\infty} \sum_{j=-\infty}^{\infty} h[i,j] I[x-i,y-j]$

Avec cette formulation, on part du principe que le kernel à des **indices centrés** : l'indice correspondant à son centre est (0,0).

C'est pourquoi on définit en général un filtre linéaire invariant par son kernel.

### Convolution

La formule précédente correspond à la version **discrètre** et *2D** d'une opération de **convolution** entre le kernel $h$ et l'image numérique $I$.

Pour simplifier, nous appellerons cette opération "convolution".
Nous la noterons $\ast$.

Voici quelques propriétés utiles de cette opération :

* **Commutativité** : soit 2 matrices $I$ et $J$, alors $I \ast J = J \ast I$.

* **Associativité** : soit 3 matrices $I$, $J$ et $K$, alors $I \ast (J \ast K) = (I \ast J) \ast K$.

* **Distributivité** : soit 3 matrices $I$, $J$ et $K$, alors $I \ast (J + K) = I \ast J + I \ast K$.

* **Homogénéité** : soit 2 matrices $I$ et $J$, et un scalaire $\alpha$k, alors $I \ast (\alpha J) = \alpha (I \ast J)$.

* **Invariance** (en translation) : soit 2 matrices $I$ et $J$, alors $(I \ast J)[x - \Delta x , y - \Delta y] = I[x - \Delta x , y - \Delta y] \ast J = I \ast J[x - \Delta x , y - \Delta y]$.

L'élément **identité** de la convolution est une **impulsion de Dirac** discrète et 2D :

$\delta[x,y]=
\begin{cases}
1 & \text{si } x=0 \text{ et } y=0,\\
0 & \text{sinon}.
\end{cases}$

Donc $I \ast \delta = I$, qui revient à dire qu'une convolution par une impulsion de Dirac ne change pas l'image d'origine.

Une autre propriété importante de la convolution est son lien avec la **transformée de Fourier**.
La transformée de Fourier d'une convolution et le produit des transformées de Fourier :

$\mathcal{F}(I \ast J) = \mathcal{F}(I) \mathcal{F}(J)$

Nous reparlerons de l'analyse spectrale des images par transformée de Fourier dans la suite de ce chapitre.

En pratique, utiliser un kernel de dimensions infinies est bien entendu impossible.
C'est pourquoi on approxime la réponse impulsionnelle du filtrage désiré par un **kernel de dimensions finies**.

Par exemple, pour un kernel $h$ de dimensions $(2k+1) \times (2k+1)$, la convolution avec une image $I$ devient :

$S[x,y] = \sum_{i=-k}^{k} \sum_{j=-k}^{k} h[i,j] I[x-i,y-j]$

Une image étant une matrice 2D finie, si nous appliquons cette formule à tous les pixels de l'image, certains pixels $I[x-i,y-j]$ n'existeront pas.
Alors comment gérer ces **cas sur les bords** ?

Pour permettre à la matrice de sortie $S$ d'avoir les mêmes dimensions que l'image d'origine, on va en général ajouter des lignes et des colonnes à $I$ de manière à ce que la convolution puisse s'appliquer à tous les pixels de l'image.
Cette extension de $I$ peut se faire différentes façons :

* **Complétion par des zéros** : on met juste les pixels ajoutés à zéro.

* **Complétion par répétition** : on répète les pixels situés sur les bords de l'image.

* **Complétion par symétrie** : on reproduit les pixels de l'image par symétrie sur les bords.

* **Complétion circulaire** : on considère l'image comme étant périodique, et on prolonge donc les pixels au-delà d'un bord par ceux du bord opposé.

Cette dernière option est la plus couramment utilisée.
On définit même une opération de **convolution circulaire**, notée $\circledast$. 

Pour une image $I$ de dimensions $M \times N$, la convolution circulaire par un kernel $h$ de dimensions $(2k+1) \times (2k+1)$ sera définie comme : 

$S[x,y] = \sum_{i=-k}^{k} \sum_{j=-k}^{k} h[i,j] I[(x-i) \bmod (M) , (y-j) \bmod (N)]$

Et $S$ aura bien les mêmes dimensions que $I$.

Voici une illustration du fonctionnement de la convolution circulaire d'une image par un kernel :

![Animation d'une convolution circulaire 2D](img/Chap2_circular_convolution.gif)

L'avantage de la convolution circulaire est qu'elle permet de conserver la propriété suivante, vis-à-vis de la **Transformée de Fourier Discrète** (TFD) :

$TFD(I \circledast J) = TFD(I) TFD(J)$

|Nota Bene|
|:-|
|On peut aussi choisir d'appliquer la convolution à $I$ sans extansion.|
|Alors, la matrice $S$ aura des **dimensions plus faibles** que $I$, de $-2k$.|
|Ce sera le choix des méthodes d'IA que nous verrons aux chapitres suivants.|

### Choix du kernel

Nous allons voir quelques exemples classiques de kernels $3 \times 3$ en traitement du signal.

Tout d'abord, comme nous l'avions évoqué plus tôt, l'**idendité** pour la convolution est une impulsion de Dirac.
Pour un kernel $3 \times 3$, ceci revient à une convolution circulaire par la matrice :

$\begin{pmatrix}
0 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 0 \\
\end{pmatrix}$

Après application d'une convolution circulaire à une matrice $I$ avec ce kernel, on obtient $S = I$.
L'identité est donc rarement utilisée seule, mais plutôt combinée avec d'autres filtrages linéaires.

Une application typique du filtrage linéaire d'images numériques est le **lissage**.

Il s'agit de **réduire les composantes haute fréquence** horizontales et verticales de l'image.
Ce type de filtrage peut avoir différentes utilités : réduire l'impact du bruit, faire ressortir les grands objets plutôt que les petits détails, anti-aliasing, etc.

Ceci peut être fait par convolution avec un kernel remplaçant chaque pixel de l'image par une **moyenne** des pixels dans le voisinage $3 \times 3$.
Voici les 2 principaux types de moyennes utilisées :

* Le filtre "**box**", qui réalise simplement une moyenne arithmétique des valeurs du pixel et de ses 8 voisins :

$\frac{1}{9} 
\begin{pmatrix}
1 & 1 & 1 \\
1 & 1 & 1 \\
1 & 1 & 1 \\
\end{pmatrix}$

* Le filtre "**gaussien**", qui approxime une pondération gaussienne 2D des valeurs du pixel et de ses 8 voisins :

$\frac{1}{16} 
\begin{pmatrix}
1 & 2 & 1 \\
2 & 4 & 2 \\
1 & 2 & 1 \\
\end{pmatrix}$

Le filtre "box" est plus simple mais moins efficace que le filtre "gaussien" pour lisser une image.

Une autre application typique du filtrage linéaire d'images numériques est la **détection de contours**.

Il s'agit ici de faire ressortir les transitions entre différentes zones de l'image, en utilisant les **dérivées de l'image** par rapport à l'axe horizontal et l'axe vertical.
L'idée est qu'à la frontière entre 2 zones de l'image, la dérivée sera élevée, et elle le sera d'autant plus que le contraste entre les 2 zones est grand.

En $3 \times 3$, une dérivée horizontale peut être approximée par le kernel $\begin{pmatrix} -1 & 0 & 1 \end{pmatrix}$, et une dérivée verticale par le kernel $\begin{pmatrix} -1 \\ 0 \\ 1 \end{pmatrix}$.

Voici les 3 principaux types de dérivations utilisées en pratique :

* Les 2 filtres de **Sobel**, avec le kernel $G_x$ combinant une dérivation horizontale et un lissage vertical, et le kernel $G_y$ combinant une dérivation verticale et un lissage horizontal :

$G_x = 
\begin{pmatrix}
-1 & 0 & 1 \\
-2 & 0 & 2 \\
-1 & 0 & 1 \\
\end{pmatrix}$

$G_y = 
\begin{pmatrix}
-1 & -2 & -1 \\
0 & 0 & 0 \\
1 & 2 & 1 \\
\end{pmatrix}$

$G_x$ permet de faire ressortir les contours **verticaux**, et $G_y$ les contours **horizontaux**.

* Le filtre "**Laplacien à 4 voisins**", et une approximation de l'opérateur Laplacien en 2D (addition de la dérivée seconde horizontale et de la dérivée seconde verticale) avec 4 pixels voisins :

$\begin{pmatrix}
0 & -1 & 0 \\
-1 & 4 & -1 \\
0 & -1 & 0 \\
\end{pmatrix}$

* Le filtre "**Laplacien à 8 voisins**", et également une approximation de l'opérateur Laplacien en 2D, mais avec les 8 pixels voisins :

$\begin{pmatrix}
-1 & -1 & -1 \\
-1 & 8 & -1 \\
-1 & -1 & -1 \\
\end{pmatrix}$

Avec ce type de kernels, nous faisons ressortir les contours, mais nous ne réalisons pas une réellement une "détection" de contours, dans le sens où nous n'extrayons pas les positions des contours.
Nous verrons dans la suite de ce chapitre des méthodes de "détection de contours" à proprement parler.

Enfin, une dernière application typique du filtrage linéaire d'images numériques est l'**amélioration de la netteté**.

Là où le lissage va donner un aspect flou en faisant ressortir les composantes basse fréquence de l'image, un filtre d'amélioration de la netteté va faire **ressortir les composantes haute fréquence**.
Pour ce faire, une technique possible est de **renforcer les contours** dans l'image, en additionnant l'image originale avec l'image obtenue après filtrage pour de la détection de contours.

La convolution étant distributive :

$I + I \circledast
\begin{pmatrix}
0 & -1 & 0 \\
-1 & 4 & -1 \\
0 & -1 & 0 \\
\end{pmatrix}
= I \circledast
\left(\begin{pmatrix}
0 & 0 & 0 \\
0 & 1 & 0 \\
0 & 0 & 0 \\
\end{pmatrix}
+ \begin{pmatrix}
0 & -1 & 0 \\
-1 & 4 & -1 \\
0 & -1 & 0 \\
\end{pmatrix}\right)$

D'où le kernel suivant pour améliorer la netteté d'une image numérique :

$\begin{pmatrix}
0 & -1 & 0 \\
-1 & 5 & -1 \\
0 & -1 & 0 \\
\end{pmatrix}$

Sous Python, avec **Pillow**, on peut appliquer une convolution par un kernel _ker_ à une image _img_ avec _ImageFilter.Kernel_ :

~~~
filt = ImageFilter.Kernel(size=(3,3),kernel=kernel,scale=1)

img_filtered = img.filter(filt)
~~~

La première commande définit le filtre linéaire (avec ses dimensions, son kernel, et optionnellement un facteur d'échelle), la seconde l'applique à l'image.

Cette méthode ne fonctionne que pour des kernels $3 \times 3$ et $5 \times 5$, qui sont les dimensions les plus classiques.
Mais **Pillow** possède aussi de nombreuses implémentations de filtres avec des kernel pré-définis.

**Open-CV** possède une méthode _filter2D_ pour l'application d'un filtre linéaire à partir d'un kernel donné, qui est un peu plus flexible.

Voici quelques exemples d'application de filtre linéaires à notre image d'un _Cynomys ludovicianus_ :

![Exemples de convolution d'une image par différents kernels](img/Chap2_example_linear_filtering_kernel.png)

|Nota Bene|
|:-|
|Nous avons vu ici des exemples de kernels $3 \times 3$, mais **plus le kernel choisi est grand, meilleure est l'approximation de la réponse impulsionnelle recherchée**.|
|Aussi, les manipulations géométriques vues précédemment peuvent être en partie définies par des filtrages linéaires, notamment les étapes de **filtrage anti-aliasing** et d'**interpolation**.|

## FFT et filtrage fréquentiel

Comme mentionné plus tôt, on peut considérer une image numérique comme un **signal 2D discret**.
Afin de comprendre la structure d'une image, il peut être intéressant de **discriminer ses différentes composantes fréquentielles horizontales et verticales**.

Les **faibles fréquences** vont caractériser les **grands éléments** de l'image, alors que les **hautes fréquences** vont caractériser les **petits détails**.
La **moyenne** des valeurs de l'image correspondra à composante de **fréquence nulle**.
Et si une image présente une forte périodicité horizontale ou verticale, une analyse fréquentielle permettra de la faire ressortir clairement.

Une fois les composantes fréquentielles de l'image caractérisées, on peut lui appliquer différents **filtres dans le domaine fréquentiel**, afin de faire resortir des élements plus ou moins grands.

Nous allons donc voir comme réaliser l'analyse spectrale d'une image, puis lui appliquer un filtrage en fréquences.

### Analyse spectrale d'une image

En traitement du signal, on utilise la **transformée de Fourier** pour obtenir la représentation d'un signal dans le **domaine fréquentiel**, appelé "**spectre**".
Lorsque l'on dispose d'un signal discret, on utilise la **transformée de Fourier discrète** (TFD) pour approcher de manière discrète le spectre du signal continu correspondant.

Soit une image numérique $I$ de dimensions $M \times N$.
Sa TFD sera une matrice 2D $F£, complexe et de mêmes dimensions, définie comme :

$F[u,v] = \sum_{x=0}^{M-1} \sum_{y=0}^{N-1} I[x,y] \exp(-2 \pi j (\frac{u x}{M} + \frac{v y}{N}))$

Mais la complexité de l'algorithme naïf de la TFD est élevée : $\mathcal{O}(N^2 M^2)$ !
C'est pourquoi on utilise en général l'algorithme de la **FFT** ("Fast Fourier Transform"), qui fait descendre la complexité du calcul de la TFD à $\mathcal{O}(N M (log(M) + log(N)))$.

L'idée est que le calcul naïf de la TFD évalue plusieurs fois les mêmes valeurs, ce que la FFT permet d'éviter.

Le spectre discret $F$ étant complexe, on peut en tirer 2 informations :

* L'**amplitude** à partir du module.
Elle donne l'information sur l'amplitude de chacune des composantes fréquentielles de l'image.
On l'affiche en général en décibels (dB).

* La **phase** à partir de l'argument.
Elle donne l'information du décalage spatial des composantes fréquentielles de l'image.
On l'affiche en général en radians.

Pour afficher le module ou la phase de la FFT d'une image, on utilise en général la représentation "**FFTshift**" :

![Représentation FFTshift](img/Chap2_fftshift.png)

* Cette matrice 2D a les **mêmes dimensions que l'image**.

* La **fréquence nulle** est au **centre** de la matrice, et plus on s'en éloigne et plus la fréquence est élevée.

* Une composante sur l'axe horizontal correspond à une **fréquence horizontale**, une composante sur l'axe vertical correspond à une **fréquence verticale**.

Sous Python, on peut utiliser la méthode **Numpy** _fft.fft2_ qui est une implémentation de la FFT en 2D, puis la méthode **Numpy** _fft.fftshift_ qui permet mettre le résultat en représentation FFTshift.
Voici comment appliquer ces méthodes à une image convertie en Numpy array nommée _img array_, en supposant que l'on ait importé **Numpy** sous le nom _np_ :

~~~
F = np.fft.fft2(img_array)
F_shift = np.fft.fftshift(F)
~~~

Le Numpy array obtenu peut être converti en module puis dB avec :

~~~
F_db = 20*np.log10(np.abs(F_shift)+1e-16)
~~~

Il peut également être converti en phase (radians) avec :

~~~
F_phase = np.angle(F_shift)
~~~

Enfin les axes horizontaux et verticaux de nos représentations peuvent s'obtenir de la manière suivante :

~~~
fx = np.fft.fftshift(np.fft.fftfreq(img_array.shape[1]))
fy = np.fft.fftshift(np.fft.fftfreq(img_array.shape[0]))
~~~

L'unité des axes est le **nombre de cycles par pixel**.

Voici l'application de ces méthodes à notre image d'un _Cynomys ludovicianus_ :

![Exemple d'application de la FFT à une image](img/Chap2_example_image_FFT.png)

On observe que la fréquence nulle est très intense, ce qui est classique pour une image non-traitée.
En effet, une fréquence de 0 correspond à l'intensité moyenne des pixels de l'image, qui est en général plus intense que ses autres composantes fréquentielles.

On voit aussi des lignes apparaitre que ce soit sur le module ou sur la phase.
Mais correspondent-elles à des vraies composantes fréquentielles de l'image ?

Non, il s'agit d'artefacts appelés "**lobes secondaires**".

Une image numérique n'est jamais infinie, **elle a donc des bords**.
En traitement du signal, ceci revient à multiplier une image infinie par une fenêtre rectangulaire 2D.

|Rappels sur la fenêtre rectangulaire|
|:-|
|En 1D, une **fenêtre rectangulaire** de largeur unitaire est définie comme :|
|$\operatorname{rect}(x)=\begin{cases} 1 & \text{si } \mid x \mid \leq \dfrac{1}{2},\\0 & \text{si } \mid x \mid > \dfrac{1}{2}. \end{cases}$|
|Pour obtenir une fenêtre de largeur $L$, il suffit d'utiliser $rect(x/L)$.|
|Et pour obtenir une fenêtre rectangulaire 2D $\operatorname{rect2D}$ de largeur horizontale $L_x$ et de largeur verticale $L_y$ : $\operatorname{rect2D}(x,y) = \operatorname{rect}(x/L_x) \times \operatorname{rect}(y/L_y)$.|

Or, nous avons vu plus tôt que multiplier 2 signaux dans le domaine "image" revient à une convolution de leurs spectres dans le domaine fréquentiel.
La transformée de Fourier d'une fenêtre rectangulaire étant un sinus cardinal, **multiplier par une fenêtre rectangulaire 2D dans le domaine "image" revient à un convolution par un sinus cardinal 2D dans le domaine fréquentiel** :

![Lobes secondaires après FFT](img/Chap2_fft_sidelobes.png)

Là où on attendrait une impulsion de Dirac en domaine fréquentiel pour un motif périodique en domaine image, on aura donc un sinus cardinal.
Le lobe principal du sinus cardinal sera bien centré sur la fréquence horizontale/verticale attendue, mais il aura aussi des **lobes secondaires** qui ne correspondent pas à des motifs périodiques existant réellement dans l'image.

Ce sont les sortes de motifs en forme de croix que vous voyez autour du lobe principal sur l'illustration ci-dessus.

|Rappels sur le sinus cardinal|
|:-|
|On définit la fonction **sinus cardinal** normalisée comme :|
|$\operatorname{sinc}(x)=\begin{cases}\dfrac{\sin(\pi x)}{\pi x} & \text{si } x\neq 0,\\1 &\text{si } x=0.\end{cases}$|
|Voici la forme de cette fonction en 1D :|
|![Fonction sinus cardinal](img/Chap2_sinc.png)|
|En traitement du signal, cette fonction est connue pour être liée au spectre d'une fenêtre rectangulaire :|
|Soit une fenêtre rectangulaire de largeur $L$, sa transformée de Fourier sera $F(x) = L sinc(L x)$.|
|En 2D, la transformée de Fourier d'une fenêtre rectangulaire de largeurs $L_x \times L_y$ est $F(x,y) = L_x L_y sinc(L_x x) sinc(L_y y)$.|

Les "lignes" que nous voyons apparaitre dans le spectre de notre image de _Cynomys ludovicianus_ sont probablement des lobes secondaires du pic central (fréquence 0).
Comment réduire cet artefact pour améliorer la lisibilité du spectre ?

La méthode classique en traitement du signal est l'application d'une **fenêtre d'apodisation** : on multiplie le signal par une fenêtre qui donnera des **lobes secondaires plus faibles** dans le domaine fréquentiel que la fenêtre rectangulaire.

Attention toutefois, cette réduction des lobes secondaires se fait toujours au prix d'un **élargissement du lobe principal**, qui peut aussi rendre le spectre plus difficile à lire.
C'est pourquoi le choix d'une fenêtre d'apodisation est toujours un **compromis**.

Un compromis classique est la **fenêtre de Hann** : $\operatorname{hann}(x)= \begin{cases} \displaystyle \frac{1}{2}\left[1+\cos\left(\frac{2\pi x}{L}\right)\right], & |x|\leq \frac{L}{2}\\ 0, & |x|>\frac{L}{2} \end{cases}$.
En 2D, cette formule devient : $\operatorname{hann}(x) \times \operatorname{hann}(y)$.

Sous Python, on peut définir une fenêtre de Hann 2D de dimensions _lx_ et _ly_ avec **Numpy** de la manière suivante :

~~~
hann_x = np.hanning(lx)
hann_y = np.hanning(ly)

hann_2d = np.outer(hann_y, hann_x)
~~~

On peut ensuite appliquer la fenêtre à une image **avant FFT** :

~~~
img_array = img_array * hann_2d
~~~

Voici l'analyse spectrale de notre image d'un _Cynomys ludovicianus_ avec fenêtrage de Hann :

![Exemple d'application de la FFT à une image avec fenêtrage](img/Chap2_example_image_FFT_windowed.png)

Le module du spectre fait à présent ressortir le pic principal au centre de l'image (qui correspond à la moyenne de l'image), mais il est difficile de distinguer clairement d'autres composantes fréquentielles.
La phase est tout aussi difficile à interpréter.

C'est souvent le cas pour une photographie non-traitée.
Mais il y a des exceptions : si une image présente des motifs périodiques d'amplitude élevée, des composantes fréquentielles claires vont apparaitre dans le spectre.

Par exemple, voyons le spectre de l'image de la Stavkirke de Hopperstad (Norvège) vue a chapitre précédent.
Les tuiles du toit du monument forment des motifs périodiques selon l'axe horizontal et l'axe vertical, ce qui fait clairement apparaitre des composantes dans le spectre :

![Exemple d'application de la FFT à une image avec des motifs périodiques](img/Chap2_example_image_FFT_cyclic_pattern.png)

Une image traitée ou retouchée pourra également présenter des composantes identifiables dans son spectre.
C'est d'ailleurs une méthode assez classique de détection de retouches.

Enfin, même si le spectre d'une image est difficilement interprétable par un humain, il peut servir à réaliser des **filtres dans le domaine fréquentiel**.

### Filtrage en fréquences d'une image

Un fois que l'on a obtenu le spectre d'une image numérique, on peut lui appliquer différents **filtrages** pour faire **ressortir certains motifs** de l'image ou en faire **disparaitre d'autres**.

L'idée est toujours la suivante : **appliquer un masque** à la matrice complexe obtenue après FFT afin de diminuer la contribution de certaines composantes fréquentielles, puis lui appliquer une **transformée de Fourier inverse** (IFFT) afin d'obtenir à nouveau une image.

En traitement d'image, on définit souvent un masque grâce à une **fonction gaussienne 2D**, ou une combinaison de plusieurs de ces fonctions.

Voici les 2 types de filtres les plus classiques :

* Le **filtre passe-bas** :

L'idée est de venir couper les hautes fréquences, afin de faire **disparaitre les petits motifs** de l'image.

Pour ce faire, on peut appliquer un masque gaussien $G$ en utilisant la formule suivante :

$G(u,v)=\exp\left(-\frac{(u-u_0)^2+(v-v_0)^2}{2\sigma^2}\right)$

avec $(u_0,v_0)$ les coordonnées de la fréquence zéro sur la matrice 2D du spectre (en convention fftshift), et $sigma$ l'écart-type (en cycles/pixels).
Ce dernier paramètre nous permet de définir la taille du masque : ici plus $\sigma$ est grand et moins de fréquences sont filtrées.

Sous Python, pour définir un tel masque adapté à une image _img array_ avec un écart-type de 16 cycles/pixels, on peut utiliser **Numpy** de la manière suivantes :

~~~
h, w = img_array.shape
y, x = np.ogrid[:h,:w]
cy, cx = h//2, w//2

D2 = (x - cx)**2 + (y - cy)**2

sigma = 16

mask = np.exp(-D2/(2*sigma**2))
~~~

Ensuite, pour appliquer ce masque au spectre complexe, puis le re-transformer en image :

~~~
F_filtered = F_shift*mask

img_filtered_array = np.fft.ifft2(np.fft.ifftshift(F_filtered))
img_filtered_array = np.real(img_filtered_array)
~~~

Voici le résultat sur notre image d'un _Cynomys ludovicianus_ :

![Exemple d'application d'un filtre passe-bas à une image](img/Chap2_example_lowpass_filtering.png)

On voit bien ici que l'application d'un filtre passe-bas réduit la contribution des petits motifs.
Il s'agit donc d'un filtre de **lissage**.

|Nota Bene|
|:-|
|Ce résultat était attendu !|
|En effet, nous avons vu qu'appliquer à une image un produit de convolution avec un kernel gaussien permettait de lisser une image.|
|Or, une convolution dans le domaine "image" revenait à un produit dans le domaine fréquentiel, ce qui est exactement ce que nous faisons ici.|
|Par conséquent, les 2 méthodes sont équivalentes.|

* Le **filtre passe-haut** :

L'idée est de venir couper les basses fréquences, afin de faire **disparaitre les grands motifs** de l'image.

Pour se faire, on peut appliquer un masque gaussien en utilisant la formule suivante :

$G(u,v)=1-\exp\left(-\frac{(u-u_0)^2+(v-v_0)^2}{2\sigma^2}\right)$

avec $(u_0,v_0)$ les coordonnées de la fréquence zéro sur la matrice 2D du spectre (en convention fftshift), et $sigma$ l'écart-type (en cycles/pixels).
Ce dernier paramètre nous permet une fois de plus de définir la taille du masque : ici plus $sigma$ est grand et plus de fréquences sont filtrées.

Sous Python, pour définir un tel masque adapté à une image _img array_ avec un écart-type de 16 cycles/pixels, on peut utiliser **Numpy** de la manière suivantes :

~~~
h, w = img_array.shape
y, x = np.ogrid[:h,:w]
cy, cx = h//2, w//2

D2 = (x - cx)**2 + (y - cy)**2

sigma = 16

mask = 1-np.exp(-D2/(2*sigma**2))
~~~

Ensuite, pour appliquer ce masque au spectre complexe, puis le re-transformer en image :

~~~
F_filtered = F_shift*mask

img_filtered_array = np.fft.ifft2(np.fft.ifftshift(F_filtered))
img_filtered_array = np.real(img_filtered_array)
~~~

Voici le résultat sur notre image d'un _Cynomys ludovicianus_ :

![Exemple d'application d'un filtre passe-haut à une image](img/Chap2_example_highpass_filtering.png)

Attention, lorsque nous appliquons un filtre passe-haut à une image, nous faisons disparaitre sa fréquence 0, c'est-à-dire sa moyenne.
Il est donc possible d'obtenir des valeurs de pixels négatives après IFFT, ce qui va contre les conventions d'encodage des images numériques.
C'est pourquoi nous avons ici ajouté 127 à tous les pixels de l'image filtrée (soit la moitié de 255, l'image étant encodée sur 8 bits).

On voit que ce type de filtre fait ressortir les contours (qui sont des variations de cycles/pixel élevées), mais pas uniquement.
Tous les motifs de petite taille ressortent de l'image.
Il ne s'agit donc pas à proprement parler d'un filtre de détection de contours. 

* Pour aller plus loin :

On peut également définir des filtres "**passe-bande**" ou "**coupe-bande**" si on veut faire ressortir ou disparaitre une taille de motif précise de l'image.
On les fabrique en général en combinant 2 fonctions gaussiennes 2D de **sigmas différents**.

## Filtrage non-linéaire

Nous avons vu précédemment des méthodes de filtrage linéaires pour préparer des images à des applications de vision par ordinateur.
Il existe également des **filtrages non-linéaires** très utiles pour améliorer l'interprétabilité d'une image, ou en extraire des informations.

Dans cette section, nous allons aborder le **filtre médian** ainsi que les **opérations morphologiques**, qui sont les 2 types de filtrages non-linéaires les plus classiques en traitement d'image.

### Filtre médian

Lorsque certains photosites d'un capteur photographique sont défectueux, ou lorsque l'encodage / l'enregistrement / la transmission d'une image manque des pixels, il arrive qu'une image numérique souffre de ce que l'on appelle un **bruit poivre et sel**.

On appelle "bruit poivre et sel" l'apparition aléatoire de pixels noirs et blancs (les 3 primaires à 0 ou les 3 primaires à 255 pour 8 bits) sur une image numérique.
D'où son nom.

La méthode classique pour réduire l'impact d'un tel bruit est le **filtrage médian**.

Il s'agit d'un filtre non-linéaire, qui s'applique de la manière suivante : 

* On fait passer une fenêtre glissante carrée de dimension impaire (en général 3, 5 ou 7) sur l'image.

* Chaque pixel est remplacé par la médiane des valeurs des pixels de la fenêtre centrée sur lui.

* Les effets de bords peuvent être réglés de la même façon que pour la convolution (complétion par des zéros, répétition, symétrie, circulaire).

Voici une illustration du fonctionnement du filtre médian $3 \times 3$ avec gestion des bords circulaire :

![Animation d'un filtrage médian](img/Chap2_median_filtering.gif)

Sous Python, il existe une implémentation **Open-CV** du filtre médian, sous la forme d'une méthode _medianBlur_, que l'on peut appliquer à une image _img_ préalablement importée avec la même bibliothèque.
Voici la commande pour une fenêtre de dimensions $3 \times 3$ :

~~~
img_filtered = cv.medianBlur(img,3)
~~~

Il est possible d'indiquer la convention de gestion des bords désirée dans les paramètres d'entrée de la méthode.

Voici un exemple d'application de ce filtrage médian à notre image d'un _Cynomys ludovicianus_, à laquelle nous avons ajouté artificiellement un "bruit poivre et sel" :

![Exemple d'application d'un filtre médian à une image bruitée "poivre et sel"](img/Chap2_example_median_filter.png)

On voit que le filtre médian a efficacement réduit le "bruit poivre et sel", mais au pris d'un **lissage non désiré** de l'image.
Si la **réduction du bruit** est d'autant plus forte que **la fenêtre est grande**, le **lissage** sera aussi d'autant plus fort.
C'est pourquoi on limite en général la taille de la fenêtre à 7 pixels grand maximum.

### Opérations morphologiques

Le second type de filtrage non-linéaire que nous allons traiter sont les **opérateurs morphologiques**.
Il s'agit d'une application aux images numériques de la théorie de la morphologie en mathématiques.

Nous commencerons par donner la définition de ces opérateurs dans le cas simple d'une image numérique **binaire** (ne contenant que 2 valeurs possibles 0 ou 1), puis nous les généraliserons à une image en **niveaux de gris**.

Partons du principe que la position $(x,y)$ de chaque pixel appartient à $\mathbb{Z}^2$.
Une image numérique **binaire** $I_b$ peut être vue comme **l'ensemble des positions des pixels ayant la valeur 1**, en considérant alors 0 comme une valeur par défaut.
Donc $I_b$ peut être vue comme **un sous-ensemble de $\mathbb{Z}^2$**, soit : $I_b \subset \mathbb{Z}^2$.

On appelle cette manière de modéliser mathématiquement une image numérique binaire "**l'approche ensembliste**".

Le principe des opérations morphologiques est de définir un autre sous-ensemble $E \subset \mathbb{Z}^2$ appelé "**élément structurant**", qui va servir de masque que l'on va déplacer sur l'image pour modifier les valeurs des pixels en fonction de leur voisinage.
Les filtres que nous allons voir dans la suite sont donc toujours définis comme une opération de $I_b$ par $E$.

Les éléments structurants classiques en traitement d'images sont les suivants :

* Le **carré** : $E = \left\{ (x,y) \in \mathbb{Z}^2 \;\middle|\; \max(|x|,|y|) \leq r \right\}$.

* La **croix** : $E = \left\{ (x,y) \in \mathbb{Z}^2 \;\middle|\; |x| + |y| \leq r \right\}$.

* Le **disque** : $E = \left\{ (x,y) \in \mathbb{Z}^2 \;\middle|\; x^2 + y^2 \leq r^2 \right\}$.

Avec $r$ la dimension choisie pour l'élément structurant.

L'idée étant de "déplacer" ce masque sur l'image, on définit la **translation** par $z \in \mathbb{Z}^2$ d'un élément structurant $E$ comme l'ensemble $E_z = \{ e + z \mid e \in E \}$.

On définit aussi le **symétrique** d'un élément structurant comme l'ensemble $\check{E} = \{ -e \mid e \in E \}$.

Les opérations morphologiques élémentaires sont :

* L'**érosion**, souvent notée $\ominus$ est définie comme : $I_b \ominus E = \left\{ z \in \mathbb{Z}^2 \;\middle|\; E_z \subseteq I_b \right\}$.
Son nom vient du fait qu'elle a tendance à "éroder" les objets de l'image.

* La **dilatation**, souvent notée $\oplus$, est définie comme : $I_b \oplus E = \left\{ z \in \mathbb{Z}^2 \;\middle|\; \check{E}_z \cap I_b \neq \emptyset \right\}$.
Son nom vient du fait qu'elle a tendance à "dilater" les objets de l'image.

Il est possible de combiner ces 2 opérations élémentaires pour définir des opérations plus complexes :

* L'**ouverture**, souvent notée $\circ$, est définie comme : $I_b \circ E = (I_b \ominus E) \oplus E$.
Elle permet d'effacer les motifs plus petits que les dimensions de $E$ tout en préservant la taille des autres objets.

* La **fermeture**, souvent notée $\bullet$, est définie comme : $I_b \bullet E = (I_b \oplus E) \ominus E$.
Elle permet de combler les espaces entre les motifs plus petits que les dimensions de $E$ tout en préservant la taille des autres objets.

On choisi les **dimensions de l'élément structurant** suivant la **taille des motifs ** visée.
Sa **forme** (carré, croix, disque) dépend de la **géométrie** des objets de l'image (plutôt lisses, anguleux, ...).

Pour généraliser les opérations morphologiques à des images en **niveaux de gris**, il faut changer d'approche : on passe d'un approche "ensembliste" à une approche "**fonctionnelle**".
Une image numérique en niveaux de gris $I_g(z)$ peut être vue comme une **fonction** de $\mathbb{Z}^2$ dans ${0,...,255}$ pour une profondeur de 8 bits, associant à chaque pixel de coordonnées $z=(x,y)$ de l'image une valeur entière entre 0 et 255.

La définition des opérateurs morphologiques élémentaires devient alors :

* L'**érosion** : $(I_g \ominus E)(z) = \min_{e \in E} I_g(z + e)$.
Ceci revient à donner à chaque pixel de l'image la valeur du **minimum de son voisinage** selon $E$.
Cet opérateur va "éroder" les zones "claires" de l'image au profit des zones "sombres".

* La **dilatation** : $(I_g \oplus E)(z) = \max_{e \in E} I_g(z - e)$.
Ceci revient à donner à chaque pixel de l'image la valeur du **maximum de son voisinage** selon $E$.
Cet opérateur va "dilater" les zones "claires" de l'image au détriment des zones "sombres".

Voici une illustration de l'opération d'érosion, appliquée avec un élément structurant de type "croix" de dimensions $3 \times 3$ :

![Animation de l'érosion d'une image](img/Chap2_erosion.gif)

Et voici une illustration de l'opération de dilatation, appliquée avec un élément structurant de type "croix" de dimensions $3 \times 3$ :

![Animation de la dilatation d'une image](img/Chap2_dilatation.gif)

|Nota Bene|
|:-|
|Les formules de l'érosion et de la dilatation données ici pour une image en niveaux de gris sont celles utilisées par beaucoup d'implémentations des opérateurs morphologiques.|
|Mais il s'agit en réalité d'un cas particulier où $E$ est "plan" : tout comme $I_g$ on peut définir $E$ comme une fonction et non comme un ensemble.|
|Aussi, la différence de signe entre érosion et dilatation n'est qu'une convention.|

Pour ne **pas déformer les objets** de l'image, tout comme pour l'approche ensembliste, on peut définir l'**ouverture** comme $I_g \circ E = (I_g \ominus E) \oplus E$ et la **fermeture** comme $I_g \bullet E = (I_g \oplus E) \ominus E$.

Il existe des implémentations Python des opérateurs morphologiques, dans la bibliothèque **Open-CV**.
Mettons que nous ayons importé la bibliothèque sous le nom _cv_.

On peut définir un élément structurant grâce à la méthode _getStructuringElement_.
Voici par exemple la définition d'un cercle de rayon 4 pixels :

~~~
se = cv.getStructuringElement(cv.MORPH_ELLIPSE,(4,4))
~~~

Mettons que nous ayons importé une image en nuances de gris _img_ avec Open-CV.

Il est possible de lui appliquer une érosion avec l'élément structurant défini précédemment, en utilisant la méthode _erode_ :

~~~
img_erosion = cv.erode(img,se)
~~~

De même, il est possible de lui appliquer une dilatation en utilisant la méthode _dilate_ :

~~~
img_dilation = cv.dilate(img,se)
~~~

Pour appliquer une ouverture ou une fermeture à notre image, il est possible de combiner les 2 méthodes, ou d'utiliser une implémentation toute faite avec la méthode _morphologyEx_ :

~~~
img_opening = cv.morphologyEx(img,cv.MORPH_OPEN,se)
img_closing = cv.morphologyEx(img,cv.MORPH_CLOSE,se)
~~~

Voici ce que donne l'application d'une érosion ou d'une dilatation à notre image d'un _Cynomys ludovicianus_, avec pour élément structurant un disque de diamètre 4 pixels :

![Exemple d'érosion ou de dilatation d'image](img/Chap2_example_erosion_dilatation.png)

On voit bien que d'un côté les éléments clairs de l'image ont été "érodés", et de l'autre "dilatés".
Mais on voit aussi que les objets de l'image paraissent déformés.

Voici à présent ce que donne l'application d'une ouverture ou d'une fermeture à cette même image d'un _Cynomys ludovicianus_, toujours avec le même élément structurant :

![Exemple d'ouverture et de fermeture d'image](img/Chap2_example_opening_closing.png)

On a toujours la diminution des éléments clairs d'unc côté, ou leur augmentation de l'autre, mais cette fois-ci les objets de l'image paraissent moins déformés.

C'est pourquoi l'application classique des opérations d'**ouverture** et de **fermeture** et la **suppression des motifs** "clairs" ou "foncés" de taille **plus petite que la dimension de l'élément structurant**.

Mais on peut également utiliser l'ouverture et la fermeture pour **extraire les motifs** "clairs" ou "foncés de taille inférieure à la dimension de l'élément structurant.
C'est ce que l'on appelle les **transformations "top-hat"**.

Il existe 2 types de transformations "top-hat" :

* La **top-hat blanche** correspond à l'opération $I_g - I_g \circ E$.
Elle permet de faire ressortir les motifs "clairs" plus petits que $E$.

* La **top-hat noire** correspond à l'opération $I_g \bullet E - I_g$.
Elle permet de faire ressortir les motifs "sombres" plus petits que $E$.

Ces transformations sont souvent utilisées pour **faire ressortir des petits motifs "clairs" ou "foncés"** dans des images.
Par exemple, en photographie astronomique pour faire ressortir certaines étoiles, ou en photographie médicale pour faire ressortir les vaisseaux sanguins.

Pour appliquer ces opérations sous Python, on peut une fois de plus utiliser la méthode _morphologyEx_ de **Open-CV** :

~~~
img_white_top_hat = cv.morphologyEx(img,cv.MORPH_TOPHAT,se)
img_black_top_hat = cv.morphologyEx(img,cv.MORPH_BLACKHAT,se)
~~~

Voici un exemple d'application de la transformée "top-hat" noire à notre image d'une mosaïque représentant un _Lagidium peruanum_ :

![Exemple de transformation top-hat noire d'une image](img/Chap2_example_black_top_hat.png)

On a choisi ici comme élément structurant un disque de diamètre 10 ou 25 pixels.
La transformation top-hat noire permet de faire ressortir les espaces entre les carreaux de la mosaïque, qui sont plutôt sombres. 
Avec un diamètre de 10 on fait ressortir uniquement les fins espaces entre carreaux, avec un diamètre de 25 on fait également ressortir les contours plus épais de la mosaïque.

## Détection de contours ou de coins

En vision par ordinateur, il est très classique de vouloir **détecter les objets présents dans une image**, afin de pouvoir les identifier et les suivres d'une image sur l'autre.
Dans ce but, on va chercher à délimiter les **contours** des objets dans une image.

Cette section vous introduira 3 méthodes de **détection de contours** de base en traitement d'images.

### Filtres de Sobel

Nous avons vu dans la section sur le filtrage linéaire que les **filtres de Sobel** étaient une méthode classique pour la détection de contours.

Comme mentionné précédemment, il s'agit de **2 filtres linéaires** $G_x$ et $G_y$, le premier réalisant une **dérivation horizontale** combinée à un **lissage vertical**, et le second réalisant une **dérivation verticale** combinée à un **lissage horizontal**.
L'idée est qu'aux bords d'un objet, il y a un **fort gradient** des valeurs des pixels, qui se traduit par une **dérivée forte**.

On rappelle ici la définition de $G_x$ et $G_y$ :

$G_x = 
\begin{pmatrix}
-1 & 0 & 1 \\
-2 & 0 & 2 \\
-1 & 0 & 1 \\
\end{pmatrix}$

$G_y = 
\begin{pmatrix}
-1 & -2 & -1 \\
0 & 0 & 0 \\
1 & 2 & 1 \\
\end{pmatrix}$

$G_x$ permet de faire ressortir les **contours horizontaux**, et $G_y$ les **contours verticaux**.

On peut choisir de combiner les 2 informations afin de faire ressortir les contours d'une image numérique $I$ de manière générale.

Tout d'abord, on peut calculer la **magnitude** avec :

$\sqrt{(I \circledast G_x)^2+(I \circledast G_y)^2}$

Par défaut, c'est souvent le résultat de cette opération qui est appelée "filtrage de Sobel".
Il est alors possible d'y appliquer un **seuil** pour définir les pixels qui seront considérés comme des contours ou non.

On peut également utiliser ces informations pour étudier la **direction du gradient** au niveau des contours, avec :

$atan2(I \circledast G_x , I \circledast G_y)$

Il existe une implémentation Python du filtrage de Sobel, dans la bibliothèque **Scikit-image**, sous la forme d'une méthode _filters.sobel_.

Mettons que nous avons importé le module _filters_ de Scikit-image, ainsi qu'une image sous le nom _img_.
Il suffit d'utiliser la commande suivante pour appliquer le filtrage de Sobel à cette image, et récupérer la magnitude :

~~~
img_sobel = filters.sobel(img)
~~~

Voici le résultat du filtrage de Sobel appliqué à notre image d'une mosaïque représentant un _Lagidium peruanum_ :

![Exemple de filtrage de Sobel d'une image](img/Chap2_example_Sobel_filter.png)

On affiche ici uniquement la magnitude obtenue à partir de $G_x$ et $G_y$.

On voit bien ressortir les contours des carreaux de la mosaïque.
On pourrait facilement appliquer un seuil sur la magnitude pour récupérer ces contours.

Cependant, les filtres de Sobel présentent de gros désavantages :

* Pour récupérer les contours, on doit **choisir un seuil pour toute une image**, et choisir un compromis entre vraies et fausses détections n'est pas toujours évident.

* **Rien de garanti que les contours feront 1 pixel d'épaisseur**, ce qui n'est pas pratique pour définir exactement les frontières d'un objet dans l'image.

* La méthode est assez **sensible au bruit** dans l'image.

C'est pourquoi on utilise plus souvent le **filtre de Canny**, qui améliore le filtrage de Sobel.

### Filtre de Canny

Les filtres de Sobel sont de simples filtrages linéaires d'une image, dans le but de faire ressortir les contours des objets.
Le **filtre de Canny** est une **chaîne de traitement** complète permettant d'extraire les contours d'une image en se basant sur le filtrage de Sobel.

Voici les différentes étapes de cette chaîne de traitement :

* Un **lissage gaussien** est appliqué à l'image, sous la forme d'un filtre linéaire de kernel :

$H[i,j] = \frac{1}{2\pi\sigma^{2}} \exp\left(-\frac{(i-(k+1))^{2} + (j-(k+1))^{2}}{2\sigma^{2}}\right)$ pour $1 \leq i,j \leq (2k+1)$

avec $2k+1$ la dimension du kernel, et $\sigma$ l'écart-type de la gaussienne utilisée.

Cette étape permet de **réduire la sensibilité** au bruit de la méthode.
Plus $\sigma$ est grand, plus le bruit sera attenué, mais moins de détails seront détectables.

* Un **filtrage de Sobel** est appliqué à l'image lissée, pour faire ressortir les contours.

On récupère $G_x$ et $G_y$ afin de pouvoir déterminer à la fois la magnitude et la direction du gradient.

* Une **suppression des non-maxima** : la valeur de chaque pixel après filtrage de Sobel est comparée à ses 2 voisins dans la direction du gradient.
Si le pixel n'est pas un maximum local, sa valeur deviendra 0.

Ainsi, on s'assure que les contours obtenus fassent bien 1 pixel d'épaisseur.

* Un **double seuil** est appliqué aux pixels non-nuls :

Si la valeur du pixel est supérieure au seuil haut, alors il est considéré comme "contour fort" et est mis à 1.
Si la valeur du pixel est inférieure au seuil bas, alors il est mis à 0.

Si la valeur du pixel est entre les 2 seuils, alors il est considéré comme "contour faible".
Un contour faible sera mis à 1 s'il a un contour fort parmis ses 8 voisins.
Sinon, il sera mis à 0.

De cette manière, on récupère des contours sans discontinuités.

Voici une illustration de la chaîne de traitement du filtre de Canny :

![Chaîne de traitement du filtre de Canny](img/Chap2_Canny_filter.png)

Il existe une implémentation Python du filtre de Canny, dans la bibliothèque **Scikit-image**, sous la forme d'une méthode _feature.canny_.
L'utilisateur peut jouer sur la valeur de $\sigma$ du filtre de lissage gaussien, la taille du kernel est adaptée automatiquement.

Mettons que nous avons importé le module _feature_ de Scikit-image, ainsi qu'une image sous le nom _img_.
Il suffit d'utiliser la commande suivante pour appliquer le filtre de Canny à cette image, avec $\sigma = 3$ :

~~~
img_canny = feature.canny(img,sigma=3)
~~~

Il est à noter que _img canny_ contiendra un tableau de booléens de même dimensions que l'image, les "True" correspondant aux contours détectés.

Voici le résultat du filtre de Canny appliqué à notre image d'une mosaïque représentant un _Lagidium peruanum_, pour un lissage gaussien de $\sigma = 2$ et $3$ :

![Exemple de filtrage de Canny d'une image](img/Chap2_example_Canny_filter.png)

On observe bien ici que **le choix de $\sigma$ est un compromis** entre détecter tous les contours recherchés et éviter de prendre du "bruit" pour des contours.

### Filtre de Harris

Lorsque l'on veut faire de la reconnaissance puis du suivi d'objets dans des images, il est parfois plus simple de se concentrer sur certains points d'intérêt plutôt que sur la totalité des contours des objets.
En particulier, on va chercher ce que l'on appelle les "**coins**" d'un objet.

Si un "contour" est une zone de l'image suivant une ligne où la valeur des pixels change brusquement dans une direction, un "coin" est un point de l'image autour duquel **la valeur des pixels change brusquement dans plusieurs directions**.

Une méthode classique pour détecter les coins d'une image est le **filtre de Harris**.
Tout comme le filtre de Canny, il s'agit d'une chaîne de traitement se basant sur un filtrage de Sobel, dans le but de détecter des points pour lesquels le gradient de valeur des pixels est fort dans toutes les directions.

Le filtre de Harris se base sur l'idée suivante.

Pour étudier les variations locales de la valeur des pixels autour d'un point, on définit la fonction suivante pour une petit décalage $(\Delta x, \Delta y)$ autour de $(x,y)$ :

$E(\Delta x,\Delta y) = \sum_{(x,y)} w(x,y) \bigl[I(x + \Delta x , y + \Delta y) - I(x,y)\bigr]^2$

Il s'agit de la **somme des différences au carré** entre 2 fenêtres sur l'image de centres $(x,y)$ et $(\Delta x , \Delta y)$, avec une pondération $w$ souvent choisie gaussienne.

Si $E$ est grande dans toutes les directions, alors on considère que le pixel de coordonnées $(x,y)$ **est un coin de l'image**.

![Principe de la détection de coins de Harris](img/Chap2_Harris_corner_detection.gif)

En supposant le décalage $(\Delta x, \Delta y)$, on peut réaliser le développement de Taylor suivant au 1er ordre :

$I(x + \Delta x , y + \Delta y) \approx I(x,y) + I_x(x,y) \Delta x + I_y(x,y) \Delta y$

avec $I_x$ et $I_y$ les gradients horizontaux et verticaux de l'image.

D'où l'approximation suivante :

$E(\Delta x,\Delta y) \approx \sum_{(x,y)} w(x,y) \bigl[I_x(x,y) \Delta x + I_y(x,y) \Delta y\bigr]^2$

Qui peut s'écrire sous la forme matricielle :

$E(u,v) \approx \begin{pmatrix} \Delta x & \Delta y \end{pmatrix} T \begin{pmatrix} \Delta x \\ \Delta y \end{pmatrix}$

avec $T = \sum_{(x,y)} w(x,y)
\begin{pmatrix}
I_x^2 & I_x I_y \\
I_x I_y & I_y^2
\end{pmatrix}$
appelé "**tenseur de structure**", qui est une sorte de matrice d'autocorrelation locale de l'image.

Les **2 valeurs propres** $\lambda_1$ et $\lambda_2$ de $T$ permettent de caractériser la **répartition du gradient** selon la direction, de manière invariante en rotation.
Suivant les valeurs relatives de $\lambda_1$ et $\lambda_2$, un considèrera que le pixel de coordonnées $(x,y)$ correspond à une zone plate, un contour ou un coin :

![Interprération des valeurs propres du tenseur de structure](img/Chap2_Harris_filter_eigenvalues.png)

Le but de la chaîne de traitement du filtre de Harris sera donc de déterminer le tenseur de structure $T$ afin d'en interpréter les valeurs propres.

Voici les différentes étapes de la chaîne de traitement du filtre de Harris :

* Un **filtrage de Sobel** est appliqué à l'image pour obtenir $G_x$ et $G_y$.

On récupère 3 matrices $G_x^2$, $G_y^2$ et $G_x G_y$, qui nous servirons à estimer $T$.

* On applique une **pondération gaussienne** à chacune des 3 matrices, sous la forme d'un filtrage linéaire avec un kernel gaussien d'écart-type $\sigma$.

Ce filtrage correspond à la fenêtre $w$ définie précédemment.

* Pour chaque pixel, on génère le **tenseur de structure** $T$ à partir des 3 matrices filtrées.

On considère ici que Sobel nous donne une bonne approximation du gradient dans l'image.

* Pour chaque $T$ on détermine les **valeurs propres** $\lambda_1$ et $\lambda_2$ de $T$, et on calcule le **score** suivant :

$R = \lambda_1 \lambda_2 - k (\lambda_1 + \lambda_2)^2$

avec $k$ un coefficient à définir (en général on choisi empiriquement $k$ de l'ordre de 0.05).

* On applique un **seuil aux valeurs de $R$** obtenues pour les différents pixels de l'image.

Si $R>>0$ on va considérer que le pixel correspondant est un "coin".

Il existe une implémentation Python du filtre de Harris, dans la bibliothèque **Scikit-image**, sous la forme de 2 méthodes _feature.corner harris_ et _feature.corner peaks_.

Mettons que nous avons importé le module _feature_ de Scikit-image, ainsi qu'une image sous le nom _img_.

La méthode _feature.corner harris_ permet de récupérer le score $R$ obtenu pour chaque pixel de _img_, en choisissant une valeur de $\sigma$ pour la pondération gaussienne, et de $k$ pour le calcul de $R$ :

~~~
r_score.corner_harris(img, method='k', k=0.05, sigma=1)
~~~

Ensuite, la méthode _feature.corner peaks_ permet d'appliquer un seuil au score $R$ pour récupérer les coordonnées des "coins" détectés.
Il est même possible de définir une distance minimale entre les "coins" :

~~~
corners = feature.corner_peaks(r_score,min_distance=16,threshold_rel=0.1)
~~~

Voici le résultat du filtre de Harris appliqué à notre image d'une mosaïque représentant un _Lagidium peruanum_ (les paramètres utilisés sont ceux de nos exemples de commandes Python):

![Exemple de filtrage de Harris et détection de coins d'une image](img/Chap2_example_Harris_filter.png)

L'image du milieu montre les valeurs du score $R$ obtenues pour cette image.
On voit que les zones "plates" correspondent à $R=0$, les contours à $R<<0$, et les coins à $R>>0$.
C'est bien le résultat attendu.

|Nota Bene|
|:-|
|On remarque ici que le filtre de Harris peut aussi bien servir à détecter les contours d'une image que ses coins.|

L'image de droite montre les "coins" retenus par la chaîne de traitement.
On peut apprécier le fait que la quasi-intégralité des détections correspondent bien à des coins des carreaux de la mosaïque.

|Nota Bene|
|:-|
|La détection et le suivi de "coins" est couramment utilisée en robotique, pour ce que l'on appelle "l'odométrie visuelle".|
|Le principe ? Déterminer le déplacement d'un robot dans son environnement à partir de la position des "coins" dans des images successives de ses caméras.|
|C'est par exemple ainsi que fonctionne la navigation des rovers martiens.|

## Détection de forme

En vision par ordinateur, une fois obtenus les contours des différents objets d'une image, il est classique de vouloir **détecter des formes** parmis ces objets (lignes, cercles, arcs, polygônes, ...) afin d'en **récupérer les propriétés** (position, orientation, dimensions, ...).
C'est une opération d'autant plus **complexe** que la forme recherchée a une définition complexe, et dans la nature les lignes droites, les cercles ou les polygônes parfaits n'existent pas.

Si la forme recherchée peut être **définie géométriquement** de manière simple, on utilise couramment la **transformée de Hough**.

### La transformée de Hough

Dans sa forme originelle, la transformée de Hough a été conçue pour **détecter les lignes** dans les contours d'une image.

Si on considère une image numérique comme un **plan 2D** d'axe vertical $x$ et d'axe horizontal $y$, une ligne dans les contours de cette image peut être définie comme une **droite affine** de pente $\alpha$ et d'ordonnée à l'origine $\beta$, selon la formule : $y = \alpha x + \beta$.

Le problème de cette définition est qu'elle ne permet pas de représenter une ligne verticale, sa pente serait indéfinie.
C'est pourquoi dans le cadre de la transformée de Hough, on utilise la représentation suivante :

$\rho = x cos(\theta) + y sin(\theta)$

avec $\rho$ la **distance minimale** entre la droite et l'**origine** du plan (défini arbitrairement pour une image), et $\theta$ l'**angle** entre l'**axe horizontal** et l'axe allant de l'**origine** au **point de la droite le plus proche de l'origine**.

Pour déterminer les paramètres $(\rho,\theta)$ d'une droite, il suffit de connaitre les coordonnées de **2 points** $(x_1,y_1)$ et $(x_2,y_2)$ passant par cette droite :

$\rho = \frac{x_2 y_1 - x_1 y_2}{\sqrt{(x_2-x_1)^2+(y_2-y_1)^2}}$

$\theta = atan2(x_2-x_1,y_1-y_2)$

Or, 2 points sont rarement suffisants pour identifier correctement une ligne dans une image.
En effet, une ligne droite parfaite n'existe pas dans la nature, et par conséquent la droite n'est qu'un modèle idéalisé des lignes d'une image, qui sont "bruitées".

Le principe de la transformée de Hough va être de déterminer $(\rho,\theta)$ **pour chaque couple de points** des contours d'une image, puis de rechercher les valeurs de $(\rho,\theta)$ **qui reviennent le plus**.

Voici l'algorithme détaillé de la transformée de Hough :

* On applique une méthode de **détection de contours** à l'image (par exemple le filtre de Canny).

On récupère alors les coordonnées des pixels identifiés comme "contours".

La qualité de la détection de contours aura bien entendu un impact sur la qualité de la détection de lignes.

* On initialise une matrice 2D remplie de zéros que l'on appellera "**accumulateur**".

Les axes de cette matrice correspondront aux valeurs de $\rho$ et de $\theta$ possibles pour modéliser une ligne sur notre image.
La "**résolution**" de notre accumulateur en $\rho$ et $\theta$, c'est-à-dire son nombre de lignes et de colonnes, définira avec quelle précision on estimera les paramètres des lignes de l'image. 

* **Pour tous les couples possibles** de pixels "contours", on calcule $(\rho,\theta)$ de **la droite passant par les 2 points**.

Aux coordonnées dans l'accumulateur correspondant au $(\rho,\theta)$ de chaque droite, on ajoute 1.

C'est l'accumulateur obtenu à la fin de cette boucle qui est la "_transformée_ de Hough" à proprement parler.

* On récupère les **pics dans l'accumulateur**.

En effet, on considère que si une ligne existe vraiment dans l'image, alors de nombreux couples de pixels "contours" donneront le même $(\rho,\theta)$.
Un pic apparaitra donc aux coordonnées correspondantes dans l'accumulateur.
En récupérant les pics, on récupère donc les paramètres des lignes détectées par la transformée de Hough.

Pour effectuer cette recherche de pics, on va en général chercher les **maxima locaux**, puis leur appliquer un **seuil** pour ne garder que les pics "significatifs".
On pourra ajouter d'autres critères, comme une distance minimale entre les pics dans l'accumulateur.

Voici une animation représentant schématiquement quelques itérations de la transformée de Hough :

![Animation de la transformée de Hough](img/Chap2_Hough_transform_lines.gif)

|Nota Bene|
|:-|
|Le choix de la résolution de l'accumulateur est affaire de compromis :|
|Une résolution trop large donnera de mauvaises estimations de $\rho$ et $\theta$, une résolution trop fine sera plus sensible au bruit et on risquera de donner plusieurs pics rapprochés au lieu d'un seul pour une même ligne.|
|Le choix du seuil dans la recherche de pics dans l'accumulateur est aussi affaire de compromis :|
|Un seuil trop élevé et on risque de manquer des lignes de l'image, un seuil trop faible et on risque les fausses détections.|

Il existe une implémentation de la transformée de Hough sous Python, dans la bibliothèque **Scikit-image**, sous la forme de 2 méthodes _transform.hough line_ et _transform.hough line peaks_.

Mettons que nous avons importé le module _transform_ de Scikit-image, ainsi qu'une image sous le nom _img_.

La méthode _hough line_ retourne l'accumulateur _accu_ et ses axes _rho axis_ et _theta axis_ obtenus pour des contours _edges_ tels que retournés par le filtre de Canny vu précédemment :

~~~
edges = feature.canny(gray,sigma=2)

accu, theta_axis, rho_axis = transform.hough_line(edges)
~~~

Avec cette implémentation, on peut paramétrer la résolution en $\theta$ de l'accumulateur, mais pas sa résolution en $\rho$.

La méthode _hough line peaks_ permet de récupérer les paramètres $\rho$ et $\theta$ des lignes détectées comme des pics dans l'accumulateur _accu_, ainsi que le nombre de _votes_ correspondant dans l'accumulateur :

~~~
votes, theta, rho = transform.hough_line_peaks(accu, theta_axis, rho_axis, num_peaks=1)
~~~

Le paramètre _num peaks_ permet à l'utilisateur de spécifier le nombre de lignes à détecter dans l'image.

Voici l'application de ces méthodes à notre image d'un _Ochotona princeps_ :

![Exemple de détection de lignes par transformée de Hough](img/Chap2_example_hough_transform_lines_detection.png)

Sur cette image, une roche au premier plan masque une partie de l'animal. 
Le bord de cet objet forme clairement une ligne, visible dans les contours détectés par filtrage de Canny.

En utilisant la transformée de Hough avec les paramètres de nos exemples de commandes Python, c'est cette ligne qui est détectée.
Nous avons tracé la ligne par dessus l'image, et on peut aprécier la qualité de la détection.

Il est à noter qu'il ne s'agit pas d'une ligne parfaite, et que la transformée de Hough est limitée par la résolution de son accumulateur.
Ceci explique le fait que la ligne tracée ne suit pas parfaitement le bord de la roche.

On peut aussi afficher l'accumulateur de Hough pour comprendre la détection qui a été faite :

![Exemple d'accumulateur de transformée de Hough pour des lignes](img/Chap2_example_hough_transform_lines_detection_accumulator.png)

Quand on regarde l'accumulateur, un pic intense ressort pour $\rho = 520$ pixels et $\theta = 0.855$ radians, avec une valeur de 150 dans l'accumulateur.
Ce qui signifie que 150 couples de pixels "contours" correspondaient à la ligne qui a été détectée.

Vous pouvez essayer d'augmenter le paramètre _num peaks_ de _transform.hough line peaks_, pour voir si d'autres lignes sont détectées, avec un nombre de "votes" significatif dans l'accumulateur de Hough.

|Nota Bene|
|:-|
|La transformée de Hough implique de déterminer la droite passant par chaque couple de points possible dans les contours d'une image.|
|On en déduit que la **complexité** de cet algorithme **augmente avec le carré du nombre de points**, ce qui le rend parfois difficile à appliquer en pratique.|
|Pour cette raison, on utilise souvent la version "**aléatoire**" de l'algorithme : au lieu de tester tous les couples de points possibles, on en sélectionne un **tirage aléatoire** suffisamment représentatif.|

### Adaptation aux cercles

Si la transformée de Hough a été initialement conçue pour la détection de lignes, on peut facilement l'adapter à la **détection de cercles** dans les contours d'une image.

En considérant toujours une image numérique comme un **plan 2D** d'axe vertical $x$ et d'axe horizontal $y$, un cercle de **rayon** $\omega$ et de **centre** de coordonnées $(x_0,y_0)$ dans les contours de cette image peut être défini par la formule : $(x-x_0)^2+(y-y_0)^2 = \omega^2$.

Un cercle est donc caractérisé par 3 paramètres $(x_0,y_0,\omega)$.
On en déduit que pour identifier un cercle, il faut les coordonnées d'au moins **3 points** $(x_1,y_1)$, $(x_2,y_2)$ et $(x_3,y_3)$, non alignés, passant par ce cercle.
Voici les formules :

$x_0 = \frac{(x_1^2+y_1^2)(y_2-y_3)+(x_2^2+y_2^2)(y_3-y_1)+(x_3^2+y_3^2)(y_1-y_2)}{2\left[x_1(y_2-y_3)+x_2(y_3-y_1)+x_3(y_1-y_2)\right]}$

$y_0 = \frac{(x_1^2+y_1^2)(x_3-x_2)+(x_2^2+y_2^2)(x_1-x_3)+(x_3^2+y_3^2)(x_2-x_1)}{2\left[x_1(y_2-y_3)+x_2(y_3-y_1)+x_3(y_1-y_2)\right]}$

$\omega = \sqrt{(x_1-x_0)^2+(y_1-y_0)^2}$

On adapte donc la transformée de Hough aux cercles de la manière suivante :

* L'**accumulateur** n'est plus en 2D mais **en 3D**, avec un axe pour $\omega$, un axe pour $x_0$ et un axe pour $y_0$.

* On ne teste plus tous les couples de pixels "contours", mais tous les **trios** de pixels "contours" de l'image.

* Pour chaque trio de pixels, on détermine les paramètres $(x_0,y_0,\omega)$ du **cercle** passant par ces **3 points**, et on ajoute 1 aux coordonnées correspondantes dans l'accumulateur.

* La **recherche de pics** dans l'accumulateur se fait **en 3D**, pour obtenir les $(x_0,y_0,\omega)$ des **cercles** détectés dans les coutours de l'image.

Comme pour la détection de lignes, il existe une implémentation Python de la transformée de Hough pour la détection de cercles dans la bibliothèque **Scikit-image**, sous la forme de 2 méthodes _hough circle_ et _hough circle peaks_.

La méthode _hough circle_ retourne l'accumulateur _accu_ obtenu pour des contours _edges_ tels que retournés par le filtre de Canny, et un axe de rayons de cercles _omega axis_ défini par l'utilisateur :

~~~
edges = feature.canny(img,sigma=2)

omega_axis = np.linspace(10,50,5)

accu = transform.hough_circle(edges,omega_axis)
~~~

Dans cet exemple, nous allons rechercher les cercles avec des rayons entre 10 et 50 pixels, avec une précision de 5 pixels.

La méthode _hough circle peaks_ permet de récupérer les paramètres $x_0$, $y_0$ et $\omega$ des cercles détectés comme des pics dans l'accumulateur _accu_, ainsi que le nombre de _votes_ correspondant dans l'accumulateur :

~~~
votes, x_0, y_0, omega = transform.hough_circle_peaks(accu,omega_axis,total_num_peaks=2,normalize=False,min_xdistance=10,min_ydistance=10)
~~~

Cette méthode permet à l'utilisateur de définir le nombre de pics désiré avec un paramètre _total num peaks_, de définir une distance minimale et maximale entre les cercles avec les paramètres _min xdistance_ et _min ydistance_, et même de normaliser l'accumulateur si besoin.

Voici l'application de ces méthodes à notre image d'un _Ochotona princeps_ :

![Exemple de détection de cercles par transformée de Hough](img/Chap2_example_hough_transform_circles_detection.png)

Sur cette image, 2 formes circulaires sont visibles dans les contours détectés par le filtre de Canny : l'oreille et l'oeil de l'animal.

En utilisant la transformée de Hough adaptée aux cercles avec les paramètres de nos exemples de commandes Python, on détecte bien ces 2 cercles.
Nous avons tracé ces cercles par dessus l'image, et on peut aprécier la qualité de la détection.

Une fois encore, il est à noter qu'il ne s'agit pas de cercles parfaits, et que la transformée de Hough est limitée par la résolution de son accumulateur.

L'accumulateur étant ici en 3D, son affichage est moins aisé que pour la transformée de Hough adaptée aux lignes.
Nous pouvons néanmoins afficher des "tranches" de cette matrice 3D, pour certaines valeurs de $\omega$.

![Exemple d'accumulateur de transformée de Hough pour des cercles](img/Chap2_example_hough_transform_circles_detection_accumulator.png)

|Nota Bene|
|:-|
|De la même manière que nous l'avons adaptée aux cercles, la transformée de Hough peut être **généralisée** à n'importe quelle forme ayant une définition géométrique.|
|Cependant, plus cette définition a de paramètres, et **plus l'accumulateur sera de dimension élevée**.|
|Par exemple, si un accumulateur 2D était suffisant pour des lignes (2 paramètres), il a fallu un accumulateur 3D pour des cercles (3 paramètres).|

## Vers l'Intelligence Artificielle (IA)

Lors de chapitre, nous avons vu les fondamentaux du **traitement d'images**.

Dans le contexte de ce cours de vision par ordinateur, nous avons posé le cadre suivant : nous voulons **préparer une image** en vue de son **analyse**.
L'idée est de **faire ressortir l'information pertinente** de l'image par des **filtrages** et **transformations**.

Nous avons donc parlé des méthodes de traitement d'images pour :

* Des **manipulations géométriques** telles que l'agrandissement, la réduction, la translation et la rotation d'une image.

* Appliquer n'importe quel type de **filtrage linéaire**, par exemple pour lisser, améliorer la netteté ou faire ressortir les contours d'une image.

* Analyser le **spectre** d'une image et lui appliquer des filtres dans le **domaine fréquentiel** (passe-haut, passe-bas, coupe-bande, passe-bande) afin de faire disparaitre ou ressortir certains motifs périodiques.

* Appliquer des **filtres non-linaires** afin de réduire le bruit "poivre et sel", ou de faire disparaitre ou ressortir des objets selon leur taille dans une image.

* Faire ressortir puis récuperer les **contours** et les **coins** dans une image.

* Détecter des formes géométriques telles que des **lignes** et des **cercles** dans les contours d'une image.

Dans le **chapitre suivant**, nous allons toucher à ce qui est le coeur de ce cours : l'analyse d'images par **Intelligence Artificielle** (IA).

Nous verrons que les méthodes d'analyse d'image par IA se basent sur des notions évoquées dans ce chapitre, en particulier la **convolution**.
