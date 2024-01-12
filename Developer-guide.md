 ***

Description SPECs :  

Spec1 :  L’utilisateur doit pouvoir connaître les salles de classe associées au cours de son choix.

SPEC2 : L’utilisateur doit être en mesure de savoir quelles salles sont disponibles à un créneau défini.

SPEC3 : L’utilisateur doit être en mesure de savoir à quels horaires une salle désignée est disponible durant la semaine.

SPEC4 : L’utilisateur doit pouvoir avoir accès à la capacité maximale de la salle de classe de son choix.

SPEC5 : L’utilisateur doit avoir la possibilité de générer un fichier iCalendar (RFC 5545) correspondant à son emploi du temps entre deux dates données.

SPEC6 : Le gestionnaire des locaux doit pouvoir réaliser un classement du nombre de salles de classe pour chaque capacité d’accueil.

SPEC7 : Le gestionnaire des locaux doit être en mesure d’identifier les salles de classe qui sont sur-exploitées et sous-exploitées sur la semaine.

***

Création d'un Caporal :

La première étape consiste à importer toutes les dépendances nécessaires au bon fonctionnement du fichier, telles que prompt ou ical-generator.

Ensuite, nous importons tous les modules à partir desquels nous allons construire nos commandes.

Passons maintenant à la création des commandes, en suivant ces 4 étapes : .command(), .alias(), .argument(), .action()

Dans le bloc .command(), il faut écrire le nom de la commande et sa description de la manière suivante : .command("nom de la commande", "description de la commande").
Dans le bloc .alias(), vous pouvez définir des alias pour votre commande. Un alias est un autre nom par lequel la commande peut être invoquée. Cela permet d'offrir une flexibilité supplémentaire aux utilisateurs en leur permettant d'utiliser des raccourcis ou des noms alternatifs pour exécuter la même commande.
Pour le bloc .argument(), nous devons lister les arguments d'entrée de la commande comme suit : .argument("nom de l'argument", "description de l'argument").

Enfin, dans le bloc .action(), nous décrivons l'action effectuée par la commande.

***
Explication des fonctions principales dans chaque Specs :

**_SPEC1 :_**

Il y a une fonction principale qui s'appelle SPEC1, cette fonction effectue les étapes suivantes :

1. Parcours des répertoires : Elle itère sur une liste de répertoires définie par tabAlph.

2. Lecture des fichiers EDT : Pour chaque répertoire, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

3. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

4. Filtrage des créneaux : Les créneaux de cours associés à une UE spécifique (définie par ueCurrent) sont filtrés grâce à des boucles for dépendant de nombre de créneaux présents dans les fichiers lus. 

5. Mise à jour du tableau des créneaux : Les créneaux filtrés sont ajoutés à la liste outputList.

6. Traitement des créneaux : Chaque créneau occupé est traité, extrayant le nom de la matière et le numéro de la salle associée

7. Affichage des créneaux et gestion des erreurs : Les informations stockées dans la liste outputList sont affichées à l'utilisateur. Si celle-ci est vide, un message alternatif s'affiche afin d'expliquer à l'utilisateur ses potentielles erreurs.

**_SPEC2 :_**

Il y a une fonction principale qui s'appelle SPEC2, cette fonction effectue les étapes suivantes :

1. Contrôle des paramètres d'entrée : Les informations transmises par l'utilisateur sont analysées afin de vérifier leur cohérence. Si celles-ci sont correctes, le programme s'exécute normalement. Dans le cas où la saisie de l'utilisateur est incorrecte, il recevra un message d'erreur personnalisé en fonction de l'origine du problème.

2. Parcours des répertoires : La fonction itère sur une liste de répertoires définie par tabAlph.

3. Lecture des fichiers EDT : Pour chaque répertoire, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

4. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

5. Rassemblement des données : L'ensemble des données récupérées est rassemblé dans le tableau uniqueSalle en veillant à supprimer tout doublon. 

6. Filtrage des créneaux : Les données correspondants aux arguments saisis par l'utilisateur (définis par args.jour args.heureDebut et args.heureFin) sont utilisées pour vérifier si des indices du tableau uniqueSalle remplissent les conditions demandées.

7. Mise à jour du tableau des créneaux : Les données filtrées satisfaisants les conditions précédentes sont retenues. Les salles de cours associées aux créneaux lus sont ajoutées à un tableau appelé final.

8. Affichage des salles libres : La fonction affiche ensuite la liste des salles libres entre les horaires indiqués par l'utilisateur ou, dans le cas échéant où aucune salle n'est disponible, un message indiquant qu'aucune salle n'a pu satisfaire les conditions indiquées par l'utilisateur.


**_SPEC3 :_**

Il y a une fonction principale qui s'appelle SPEC3, cette fonction effectue les étapes suivantes :

1. Parcours des répertoires : Elle itère sur une liste de répertoires définie par tabAlph.

2. Lecture des fichiers EDT : Pour chaque répertoire, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

3. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

4. Filtrage des créneaux occupés : Les créneaux occupés pour une salle spécifique (définie par IDsalle) sont filtrés en fonction d'une condition définie dans la fonction fonctionDePassage.

5. Mise à jour du tableau des créneaux occupés : Les créneaux filtrés sont ajoutés au tableau occupe.

6. Traitement des créneaux occupés : Chaque créneau occupé est traité, extrayant le jour, l'heure de début et l'heure de fin.

7. Affichage des créneaux libres : Elle affiche ensuite la liste des créneaux libres pour la salle spécifique en se basant sur la semaine et les heures de 8h à 19h.


**_SPEC4 :_**

Il y a une fonction principale qui s'appelle SPEC4, cette fonction effectue les étapes suivantes : 

1. Lecture des fichiers EDT : Pour chaque répertoire dans tabAlph, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

2. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

3. Filtrage des créneaux occupés : Les créneaux occupés pour une salle spécifique (définie par args) sont filtrés, et la variable CRUFiltres est obtenue.

4. Comparaison de la capacité maximale : La fonction compare l'attribut 'place' de chaque objet dans CRUFiltres et affiche la capacité maximale de la salle.

5. Mise à jour de placeMax : La variable placeMax est mise à jour si une capacité supérieure est trouvée.

6. Condition de fin : Si la boucle parcourt tous les répertoires et filtre tous les créneaux, elle affiche la capacité maximale de la salle et met à jour fini à true pour sortir de la boucle while.


Le code que vous avez partagé semble être une implémentation en JavaScript d'une fonction nommée `spec5` qui effectue des opérations liées à la gestion des emplois du temps. Voici une explication détaillée du code, en m'inspirant de la structure que vous avez fournie (SPEC3 et SPEC4) :

**_SPEC5 :_**

1. **Importation de bibliothèques :**
   - Le code commence par importer différentes bibliothèques nécessaires, telles que `fs` pour la gestion des fichiers, `ical.js` pour la manipulation d'objets ICAL, et d'autres modules personnalisés.

2. **Variables globales :**
   - Des variables globales sont déclarées pour stocker des informations nécessaires tout au long du processus, telles que les répertoires (`tabAlph`), un compteur externe (`counterExterne`), et des listes pour stocker les cours affectés et exportés.

3. **Création d'un objet calendrier ICAL :**
   - Un objet de calendrier ICAL est créé à l'aide de la bibliothèque `ical-generator`.

4. **Fonction asynchrone pour lire un fichier :**
   - Une fonction asynchrone `readFileAsync` est définie pour lire un fichier de manière asynchrone en utilisant le module `fs`.

5. **Fonction pour créer un événement ICAL :**
   - La fonction `createEvent` prend une liste de cours affectés et génère des événements ICAL correspondants. Ces événements sont ensuite ajoutés au calendrier ICAL et sauvegardés dans un fichier `.ics`.

6. **Fonction principale `spec5` :**
   - La fonction `spec5` est définie avec des paramètres d'entrée interactifs (utilisation du module `prompt-sync`).
   - Elle effectue des opérations complexes pour filtrer et formater les cours en fonction des critères spécifiés.
   - Les fichiers EDT de chaque répertoire sont lus, analysés et filtrés en fonction des critères fournis.
   - Les cours filtrés sont ensuite formatés et ajoutés à la liste `listCoursAffectes`.
   - Les cours formatés sont ensuite convertis en événements ICAL et ajoutés à la liste `listeCoursExport`.
   - Enfin, la fonction `createEvent` est appelée pour générer le fichier ICAL à partir de la liste des cours exportés.

**_SPEC6 :_**

1. **Importation de bibliothèques :**
   - Le code commence par importer différentes bibliothèques nécessaires, telles que `fs` pour la gestion des fichiers, `CRUParser` pour le parsing des fichiers CRU, et d'autres modules comme `vega` et `vega-lite` pour la génération de graphiques.

2. **Variables globales :**
   - Une liste `tabAlph` est définie pour stocker des codes de répertoires.
   
3. **Fonction principale `spec6` :**
   - La fonction prend trois paramètres en entrée : `file` (le chemin du fichier où sauvegarder le graphique), `args` (le jour de la semaine sous forme de chaîne de caractères), et `logger` (un objet pour la gestion des journaux).

   - La fonction utilise des promesses pour lire de manière asynchrone les fichiers EDT de chaque répertoire spécifié dans `tabAlph`.
   
   - Elle filtre les cours en fonction du jour de la semaine fourni en utilisant le parsing de fichiers CRU.

   - Les données filtrées sont utilisées pour calculer les heures quotidiennes d'occupation des salles et créer une représentation graphique des taux d'occupation des salles.

   - Les résultats sont ensuite affichés dans la console et sauvegardés dans un fichier, le tout basé sur la bibliothèque de visualisation `vega-lite`.

4. **Fonction `cruDuration` :**
   - Une fonction `cruDuration` est définie pour calculer la durée d'un cours en heures, en fonction des heures de début et de fin fournies sous forme de chaînes de caractères.

5. **Fonctions `dayToNum`, `numToDay`, et `fullDayToNum` :**
   - Ces fonctions effectuent des conversions entre les jours de la semaine (sous forme de chaînes de caractères ou de nombres) et les indices numériques correspondants.

Le code utilise des fonctionnalités asynchrones, des promesses, des boucles `for`, et des opérations de filtrage et de manipulation de données. La génération de graphiques est effectuée à l'aide de la bibliothèque `vega-lite`.

**_SPEC7 :_**

1. **Importation de bibliothèques :**
   - Le code commence par importer différentes bibliothèques nécessaires, telles que `fs` pour la gestion des fichiers et `CRUParser` pour le parsing des fichiers CRU.

2. **Variables globales :**
   - Une liste `tabAlph` est définie pour stocker des codes de répertoires.

3. **Fonction principale `spec7` :**
   - La fonction prend un seul paramètre en entrée, `logger`, un objet pour la gestion des journaux.

   - La fonction crée un tableau de promesses, chaque promesse correspondant à la lecture et à l'analyse d'un fichier CRU.

   - Une fonction interne `readAndParseFile` est définie pour lire et analyser un fichier, renvoyant une promesse résolue avec les informations pertinentes extraites du fichier CRU.

   - La fonction principale utilise `Promise.all` pour attendre que toutes les promesses soient résolues. Elle aplati ensuite le tableau de résultats et utilise une fonction `removeDuplicates` pour éliminer les doublons en ne conservant que les salles avec la capacité maximale.

   - Elle compte ensuite le nombre de salles pour chaque capacité et affiche le résultat dans la console.

4. **Fonction `removeDuplicates` :**
   - La fonction prend une matrice en entrée et crée un objet `capacityMap` pour suivre la capacité maximale pour chaque salle.

   - Elle parcourt la matrice d'entrée et conserve uniquement la salle avec la capacité maximale dans l'objet `capacityMap`.

   - Enfin, elle transforme l'objet `capacityMap` en une matrice unique et la renvoie.

Le code utilise des promesses, des fonctions asynchrones, et des opérations de manipulation de données pour créer un classement du nombre de salles de classes par capacité maximale, en éliminant les doublons. La fonctionnalité de journalisation (`logger`) est également intégrée pour enregistrer des informations.