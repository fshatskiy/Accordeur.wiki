#  Accordeur guitare en temps réel
Ce projet a pour objectif d'appliquer des notions d’analyse de spectre et d’analyse temps fréquence dans le cadre d’une application concrète : la réalisation d’un accordeur de guitare en temps réel.
Pour y parvenir, nous utiliserons le logiciel > Matlab >  ainsi
que ...

## Un peu de théorie
Chaque corde de la guitare possède sa propre longueur d'onde. Celle-ci représente une vibration de fréquence donnée qui va générer, par amplification dans la caisse de résonance de la guitare, la note de musique qui lui correspond.
Ainsi, en cherchant un peu sur internet les différentes fréquences de base générées par chaque corde doivent être :
1. Mi grave = 82.4 Hz
2. La = 110 Hz
3. Ré = 146.8 Hz
4. Sol = 196 Hz
5. Si = 246.9 Hz
6. Mi aigu = 329.6 Hz

Sachant qu'il faut une fréquence de référence pour accorder une guitare, nous avons choisi d'utiliser 440Hz comme référence. Donc il faut régler notre accordeur vis à vis.
Voir : ([Comment accorder une guitare](https://www.jegratte.com/accorder-sa-guitare)

Pourquoi avoir choisi 440Hz comme fréquence de référence ? 
Car c'est une fréquence universelle du "La" sur la plupart des instruments.

## L'objectif
L’objectif consiste à accorder la guitare afin que les fréquences générées correspondent bien à ces références. Cela suppose différentes étapes 
1. Parvenir à enregistrer un signal sonore
2. Parvenir à analyser la fréquence du signal sonore
3. Afficher la fréquence mesurée


### Travail à effectuer
## Analyse technique
* l’analyse spectral du signal sonore
* Expliquer le choix des librairies et à quoi elles servent
* Problèmes rencontrés
* Amélioration du programme
* Commenter le code
* Pouvoir expliquer les fonctions du  code : fft, plot, pyaudio,...
Lien très utile au niveau présentation technique : http://damienvivet.pagesperso-orange.fr/cours/ibats_math/projet1_accordeur.pdf?fbclid=IwAR0YPqG-oUdvO5cmQbO4SiY7yZwSJu4LpBjTLrhc09jm01gHtXgWCfmXu4Y

* fft : Transformée de Fourirer Discrète
Permet de caractériser un signal par son spectre de fréquence ~
* pyaudio
Nous permet d’utiliser le microphone du pc pour enregistrer l’accord
* numpy
Sert à manipuler des matrices ou tableaux multidimensionnels ainsi que des fonctions mathématiques opérant sur ces tableaux
* plot
Affichage graphique de notre signal