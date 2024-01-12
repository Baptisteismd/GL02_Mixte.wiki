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