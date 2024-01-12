 Developer guide

# _**Developer guide**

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


   
