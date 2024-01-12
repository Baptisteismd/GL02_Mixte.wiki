**GL02 - Manuel d’utilisation**
`Baptiste ISMEDON, Enguerrand LUCAT, Romain RUDENT`
1. Installation :
    $ npm install -i

***

2. Utilisation :
    $ node caporalCli.js <command> -h
    -f or --help :          afficher l'aide du programme

***

3. Commandes : 
   
***
readme : Afficher le manuel dans la console
    $ node caporalCli.js readme
***

    getSalle : Afficher les salles d'une matière donnée
    paramètres : ue - nom d'UE (exemple : GL02)

    $ node caporalCli.js getSalle <ue>
***

    getSallesLibres : Afficher les salles libres sur un créneau donné
    paramètres: heureDébut - début du créneau souhaité (exemple : 9:00)
                heureFin - fin du créneau souhaité (exemple : 18:00)
                jour - jour (exemple : L)
    $ node caporalCli.js getSallesLibres <heureDébut> <heureFin> <jour>
***

    getCreneauDispo : Déterminer les créneaux disponible d'une salle donnée
    paramètres: salle - L'ID de la salle en question
    $ node caporalCli.js getCreneauDispo <salle>
***

    getCapaciteMax : Détermine la capacité maximale d'une salle donnée
    paramètres: salle - Le nom de la salle à déterminer la camacité maximale
    $ node caporalCli.js getCapaciteMax <salle>
***

    getNbSalleCapacite : Détermine le nombre de salles par capacité d'accueil maximale
    paramètres: néant 
    $ node caporalCli.js getNbSalleCapacite
***

    exportEDT: Export d'un type de cours de l'utilisateur entre 2 dates données
    paramètres:1.  ue - Liste des UE inscrit : ['UE1','UE2','UE3']
               2. type - Catégorie du cours à exporter : C / D / T
               3. jourDebut - Première balise pour la recherche des jours de la semaine
               4. horaireDebut - Première balise pour la recherche des heures
               5. jourFin - Deuxième balise pour la recherche des jours de la semaine
               6. horaireFin - Deuxième balise pour la recherche des heures
               7. dateDebutEDT - Première balise pour l'affichage de l'emploi du temps
               8. dateFinEDT -  Deuxième balise pour l'affichage de l'emploi du temps
    $ node caporalCli.js <ue> <type> <jourDebut> <horaireDebut> <jourFin> <horaireFin> <dateDebutEDT> <datefinEDT>

***

4. Jeu de données : 
Les données fournies sont présentes dans le dossier SujetA_data. Il contient des fichiers triés par ordre alphabétique listant les horaires d'occupations des différentes salles de l’établissement ainsi que les noms des matières associés aux créneaux occupés.

Test Unitaires : 
    npm test

***

5. Test_semantic :
"can create a new CRU"

"should return an array with different room"

Test_syntactic :

"can read a 'ue' from a simulated input"

"can read a 'place' from a simulated input"

"can read a 'salle' from a simulated input"

"can read a 'statut' from a simulated input"

"can read a 'type' from a simulated input"

"can read a 'sousgroupe' from a simulated input"


