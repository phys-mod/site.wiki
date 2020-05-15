# phys-mod – Syllabus

## Sommaire
<!-- toc -->

- [Semaine 0 - Cours en amphi (2h)](#Semaine-0---Cours-en-amphi-2h)
- [Semaine 1 et 2 - Introduction à Python](#Semaine-1-et-2---Introduction-à-Python)
  * [Les bases de Python - Semaine 1 (8h)](#Les-bases-de-Python---Semaine-1-8h)
    + [Python: 1ère prise en main](#Python-1ère-prise-en-main)
    + [Les listes Python](#Les-listes-Python)
    + [Fonctions et modules](#Fonctions-et-modules)
    + [NumPy](#NumPy)
    + [Les fonctions de Numpy](#Les-fonctions-de-Numpy)
    + [Matplotlib](#Matplotlib)
  * [Python intermédiaire - Semaine 2 (8h)](#Python-intermédiaire---Semaine-2-8h)
    + [Dictionnaires – Pandas](#Dictionnaires-–-Pandas)
    + [Logique, structures de contrôle et filtrage](#Logique-structures-de-contrôle-et-filtrage)
    + [Les boucles](#Les-boucles)
    + [Ecrire ses propres fonctions](#Ecrire-ses-propres-fonctions)
    + [Entrées-sorties, manipulation de fichiers](#Entrées-sorties-manipulation-de-fichiers)
    + [Python expert (facultatif)](#Python-expert-facultatif)
- [Semaine 3 à 8 - la modélisation avec Python](#Semaine-3-à-8---la-modélisation-avec-Python)
  * [Semaine 3 - La démarche de modélisation en physique](#Semaine-3---La-démarche-de-modélisation-en-physique)
    + [Intro à la modélisation (à la maison 1h)](#Intro-à-la-modélisation-à-la-maison-1h)
    + [La modélisation, démarche du physicien (3h)](#La-modélisation-démarche-du-physicien-3h)
    + [Préparation sur la physique du problème (à la maison 1h)](#Préparation-sur-la-physique-du-problème-à-la-maison-1h)
    + [Mini-projet sur les exoplanètes (3h)](#Mini-projet-sur-les-exoplanètes-3h)
  * [Semaine 4 - Suites et relations de récurrence](#Semaine-4---Suites-et-relations-de-récurrence)
    + [Limite d'une suite, compréhension de liste (à la maison 1h)](#Limite-dune-suite-compréhension-de-liste-à-la-maison-1h)
    + [Modèles basés sur des relations de récurrence (3h)](#Modèles-basés-sur-des-relations-de-récurrence-3h)
    + [Préparation sur la physique du problème (à la maison 1h)](#Préparation-sur-la-physique-du-problème-à-la-maison-1h-1)
    + [Mini-projet sur le chaos ??? (3h)](#Mini-projet-sur-le-chaos--3h)
  * [Semaine 5 - Ajuster un modèle aux données expérimentales](#Semaine-5---Ajuster-un-modèle-aux-données-expérimentales)
    + [Ajustement moindres carrés linéaire (à la maison 1h)](#Ajustement-moindres-carrés-linéaire-à-la-maison-1h)
    + [Ajuster un modèle quelconque (3h)](#Ajuster-un-modèle-quelconque-3h)
    + [Préparation sur la physique du problème (à la maison 1h)](#Préparation-sur-la-physique-du-problème-à-la-maison-1h-2)
    + [Mini-projet sur le réchauffement climatique (3h)](#Mini-projet-sur-le-réchauffement-climatique-3h)
  * [Semaine 6 - Dérivation et intégration numérique](#Semaine-6---Dérivation-et-intégration-numérique)
    + [méthodes simples à la maison (trapèze et diff)](#méthodes-simples-à-la-maison-trapèze-et-diff)
    + [d'autres méthodes](#dautres-méthodes)
    + [Préparation sur la physique du problème (à la maison)](#Préparation-sur-la-physique-du-problème-à-la-maison)
    + [Mini-projet sur les franges d'interférences ??? (3h)](#Mini-projet-sur-les-franges-dinterférences--3h)
  * [Semaine 7 - Systèmes d'équations différentielles linéaire](#Semaine-7---Systèmes-déquations-différentielles-linéaire)
    + [méthode d'Euler](#méthode-dEuler)
    + [Système d'ODE](#Système-dODE)
    + [Préparation sur la physique du problème (à la maison)](#Préparation-sur-la-physique-du-problème-à-la-maison-1)
    + [Mini-projet sur mécanique céleste](#Mini-projet-sur-mécanique-céleste)
  * [Semaine 8 - Systèmes d'équations non-linéaires](#Semaine-8---Systèmes-déquations-non-linéaires)
    + [La méthode par dichotomie (à la maison)](#La-méthode-par-dichotomie-à-la-maison)
    + [D'autres méthodes - exercices (3h)](#Dautres-méthodes---exercices-3h)
    + [Préparation sur la physique du problème (à la maison)](#Préparation-sur-la-physique-du-problème-à-la-maison-2)
    + [Mini-projet sur les atmosphères planétaires ??? (3h)](#Mini-projet-sur-les-atmosphères-planétaires--3h)
- [Semaines 9 à 13 - Projet de modélisation](#Semaines-9-à-13---Projet-de-modélisation)

<!-- tocstop -->

------------------------------------------------
## Semaine 0 - Cours en amphi (2h)
- Présentation du cours: admin, pédagogie
- Présentation des enseignants sur l'utilisation du numérique dans leur recherches

------------------------------------------------
## Semaine 1 et 2 - Introduction à Python
- Une suite de cours de ~1h30 en notebook Jupyter avec des exercices très simples. 1 module=
  - ~12 points de cours avec 1 exercice très simple par point de cours pour illustrer
  - 2-3 vidéos max 5mn
  - 1 questionnaire Moodle avec des questions simples sur le module (auto-évaluation certificative).
- On prévoit chaque semaine 8h de travail (2*1h à la maison en préparation + 2*3h en présentiel).
- Le syllabus est inspiré de la formation Datacamp. A prévoir des questionnaires Moodle et une ou plusieurs Cheat Sheet, voir un index sur les fonctions introduites (readthedocs ?).

------------------------------------------------
### Les bases de Python - Semaine 1 (8h)
Compétence: Science des données Niveau 1

#### Python: 1ère prise en main
1. intro à Python (interface Jupyter, quand et pourquoi utiliser Python, la "calculette" Python)
2. variables et types (affectation, calculs, les autres types, quel type?, les opérations par type, conversion)

#### Les listes Python
1. les listes avec Python (création, liste de liste)
2. indexation/slicing (extraire un élément, extraire un sous-ensemble, liste de liste)
3. manipulation (remplacer, ajouter, supprimer) (sans fonction ou méthode)

#### Fonctions et modules
1. fonctions (fonctions usuelles, aide, arguments)
2. méthodes (string, list)
3. modules (méthodes d'importation)
> Note: on fera la création de fonction plus tard

#### NumPy
1. Numpy (1ere création et calcul sur les tableaux, différence avec les listes, indexation)
2. Tableaux à 2 dimensions (1ère création, opérations)
3. Statistiques basiques (moyenne, écart-type)

#### Les fonctions de Numpy
1. créer des tableaux
2. manipuler des tableaux
3. autre

#### Matplotlib
1. premiers graphiques (2D)
2. histogrammes
3. personnalisation

------------------------------------------------
### Python intermédiaire - Semaine 2 (8h)
Compétence: Science des données Niveau 2

#### Dictionnaires – Pandas
1. Dictionnaires
2. DataFrames

#### Logique, structures de contrôle et filtrage
1. opérateurs de comparaison (egalité, > <, comparer des tableaux)
2. opérateurs booléens (and or not, avec Numpy)
3. if then else

#### Les boucles
1. la boucle while
2. la boucle for
3. exemples

#### Ecrire ses propres fonctions
1. fonctions définies par l'utilisateur
2. argument et retour multiples
3. fonction lambda

#### Entrées-sorties, manipulation de fichiers
1. imprimer à l'écran (print, formats)
2. lire un fichier
3. écrire un fichier

#### Python expert (facultatif)
Compétence: Science des données Niveau 3
A voir si on fait un cours pour python avancé, pour ceux qui voudraient aller plus loin  (non prioritaire)
3-4 modules pour la programmation orientée objet

------------------------------------------------
## Semaine 3 à 8 - la modélisation avec Python
L'idée est d'aborder la physique par la modélisation et la simulation. Chaque semaine il y aura:
- Un module de cours ~1h à faire à la maison: intro sur un modèle et ses représentations numériques
- Une suite d'exos corrigés en présentiel ~3h + questionnaire moodle pour l'auto-évaluation
- Un mini-projet qui reprend les notions vues au travers d'une application physique ~3h, avec préparation sur la physique du problème ~1h à la maison

------------------------------------------------
### Semaine 3 - La démarche de modélisation en physique
#### Intro à la modélisation (à la maison 1h)
Lire un texte sur la modélisation - en anglais : modèle objet, interaction, système, processus (équation d'état, équation causale)
puis faire un test de compréhension sur plusieurs exemples (Moodle)

#### La modélisation, démarche du physicien (3h)
Mise en application de la syntaxe et des fonctions de la semaine précédente sur des modèles vus dans les autres cours (optique, électrocinétique, mécanique, thermodynamique)
1. modéliser un système (objets et interactions)
2. modéliser un processus (équations d'état, loi)
ex: particule avec accélération constante, rayons lumineux et loi de Descartes, loi des noeud/mailles, loi d'Ohm?, gaz parfait, ....

#### Préparation sur la physique du problème (à la maison 1h)

#### Mini-projet sur les exoplanètes (3h)
Lois de Kepler, zone d'habitabilité, ballistique, évaporation de l'atmosphère, ...

------------------------------------------------
### Semaine 4 - Suites et relations de récurrence
#### Limite d'une suite, compréhension de liste (à la maison 1h)
LangtanenPrimer p601 (A)
https://realpython.com/list-comprehension-python/

#### Modèles basés sur des relations de récurrence (3h)
LangtanenPrimer p601 (A)
Fibonacci, attracteur de Hénon, équation logistique, Taylor, ....

#### Préparation sur la physique du problème (à la maison 1h)

#### Mini-projet sur le chaos ??? (3h)

------------------------------------------------
### Semaine 5 - Ajuster un modèle aux données expérimentales
eg. https://physics.nyu.edu/pine/pymanual/html/chap8/chap8_fitting.html

#### Ajustement moindres carrés linéaire (à la maison 1h)
eg. https://physics.nyu.edu/pine/pymanual/html/chap7/chap7_funcs.html#example-linear-least-squares-fitting
1. modèle linéaire
2. régression linéaire
3. ajustement chi2 avec pondération

#### Ajuster un modèle quelconque (3h)
eg. https://physics.nyu.edu/pine/pymanual/html/chap8/chap8_fitting.html
1. modèle exponentiel - constante de temps
2. modèle loi de puissance - vent solaire
3. modèle non linéaire avec curve_fit

#### Préparation sur la physique du problème (à la maison 1h)

#### Mini-projet sur le réchauffement climatique (3h)
Alternative: réchauffement climatique, extinction des espèces, modèle logistique, démographie, fonte des glaciers

-----------------------------------------------------
### Semaine 6 - Dérivation et intégration numérique
http://hplgit.github.io/prog4comp/doc/pub/p4c-sphinx-Python/._pylight004.html#
https://physics.nyu.edu/pine/pymanual/html/chap9/chap9_scipy.html#numerical-integration

#### méthodes simples à la maison (trapèze et diff)
#### d'autres méthodes
#### Préparation sur la physique du problème (à la maison)
#### Mini-projet sur les franges d'interférences ??? (3h) -> est-ce qu'ils l'auront vu? (au 1er semestre pas sûr)
Alternative: électrostatique ???

------------------------------------
### Semaine 7 - Systèmes d'équations différentielles linéaire
#### méthode d'Euler
#### Système d'ODE
Runge kutta, odeint...
#### Préparation sur la physique du problème (à la maison)
#### Mini-projet sur mécanique céleste
Alternative: RLC

------------------------------------------------
### Semaine 8 - Systèmes d'équations non-linéaires
http://hplgit.github.io/prog4comp/doc/pub/p4c-sphinx-Python/._pylight007.html
https://physics.nyu.edu/pine/pymanual/html/chap9/chap9_scipy.html#solving-non-linear-equations
#### La méthode par dichotomie (à la maison)
#### D'autres méthodes - exercices (3h)
1. Newton, Secant, Bisection
2. comparaisons
3. Systèmes d'équations
#### Préparation sur la physique du problème (à la maison)
#### Mini-projet sur les atmosphères planétaires ??? (3h)
lois de la thermodynamique
Alternative: Vibrations of Cantilever Beams
http://emweb.unl.edu/Mechanics-Pages/Scott-Whitney/325hweb/Beams.htm
http://hplgit.github.io/prog4comp/doc/pub/p4c-sphinx-Python/._pylight007.html#exercise-78-solve-nonlinear-equation-for-a-vibrating-beam

---------------------------------------------------------
## Semaines 9 à 13 - Projet de modélisation
Long projet d’application mené par un groupe d’étudiants pendant 4 semaines. Le projet est possible seulement si les étudiants ont complétés les activités précédentes. Ils choisissent alors un thème et doivent produire des résultats intéressants. Pour cela, ils peuvent utiliser les connaissances/compétences/outils acquis lors des SP, et/ou en acquérir de nouveaux. La partie gestion de projet sera très guidée, avec des objectifs explicités dans le temps et un suivi actif de l’enseignant.
Idées de projets
quelques idées de problème qui pourraient être traités numériquement (Romain Bernard pour l'UE LU1MEPY2 (mécanique-physique 2))

- Mouvement d'un objet soumis à la pesanteur et à une force de traînée proportionnelle à v^2. Nous leur faisons résoudre le problème dans le cas d'une force de frottement proportionnelle à v, mais dans le cas (plus fréquent) d'une force proportionnelle à v^2, on se limite à déterminer l'expression de la vitesse limite. On pourrait intégrer numériquement l'équation du mouvement pour obtenir la vitesse et la position au cours du temps. 

- Dans le poly de TD nous avons un exercice consacré  au saut réalisé par Félix Baumgartner pour franchir le mur du son. C'est le même problème que celui indiqué précédemment mais en prenant en compte le fait que la masse volumique de l'air varie avec l'altitude. J'ai fait la simu et on obtient une courbe v(h) correspondant très bien aux données indiquées dans l'énoncé. 

- Mouvement d'un objet soumis à l'attraction gravitationnelle d'une planète. Nous voyons en cours l'expression de la force de gravitation et nous traitons le cas simple des orbites circulaires mais le traitement général avec l'étude des différentes trajectoires est hors programme (c'est au programme de l'UE de méca de L2). 

- Dans le poly de TD il y a un exercice présentant un modèle simple du ralentissement d'un satellite dû au frottement de l'atmosphère résiduelle (encore un frottement en v^2). Le modèle permet d'étudier le début du ralentissement, lorsqu'on peut supposer que la trajectoire est encore quasi-circulaire. Numériquement on peut étudier la chute complète du satellite, en prenant en compte la variation de la masse volumique de l'air avec l'altitude. 

- poly de TD, exercice "oscillateur de Landau". On doit pouvoir utiliser les outils numérique à la fois pour étudier les positions d'équilibre du système et pour étudier son comportement lorsqu'on fait varier la longueur du ressort. 

- poly de TD, exercice 24: éloignement d'une comète (?) 