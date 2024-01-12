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
Explication des Fonctions compliquées de chaque Spec :

**_SPEC3 :_**

Il y a une fonction principale qui s'appelle SPEC3, cette fonction effectue les étapes suivantes :

1. Parcours des répertoires : Elle itère sur une liste de répertoires définie par tabAlph.

2. Lecture des fichiers EDT : Pour chaque répertoire, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

3. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

4. Filtrage des créneaux occupés : Les créneaux occupés pour une salle spécifique (définie par IDsalle) sont filtrés en fonction d'une condition définie dans la fonction fonctionDePassage.

5. Mise à jour du tableau des créneaux occupés : Les créneaux filtrés sont ajoutés au tableau occupe.

6. Traitement des créneaux occupés : Chaque créneau occupé est traité, extrayant le jour, l'heure de début et l'heure de fin.

7. Affichage des créneaux libres : Elle affiche ensuite la liste des créneaux libres pour la salle spécifique en se basant sur la semaine et les heures de 8h à 19h.

La fonction utilise des promesses (Promise.all) pour s'assurer que toutes les lectures de fichiers se font en parallèle, améliorant ainsi les performances. Elle utilise les modules fs pour la manipulation des fichiers et CRUParser pour l'analyse des données EDT.

**_SPEC4 :_**

Il y a une fonction principale qui s'appelle SPEC3, cette fonction effectue les étapes suivantes :


1. Lecture des fichiers EDT : Pour chaque répertoire dans tabAlph, elle lit le fichier EDT (edt.cru) correspondant en utilisant le module fs.

2. Analyse des données EDT : Les données du fichier EDT sont analysées à l'aide du parseur CRUParser.

3. Filtrage des créneaux occupés : Les créneaux occupés pour une salle spécifique (définie par args) sont filtrés, et la variable CRUFiltres est obtenue.

4. Comparaison de la capacité maximale : La fonction compare l'attribut 'place' de chaque objet dans CRUFiltres et affiche la capacité maximale de la salle.

5. Mise à jour de placeMax : La variable placeMax est mise à jour si une capacité supérieure est trouvée.

6. Condition de fin : Si la boucle parcourt tous les répertoires et filtre tous les créneaux, elle affiche la capacité maximale de la salle et met à jour fini à true pour sortir de la boucle while.