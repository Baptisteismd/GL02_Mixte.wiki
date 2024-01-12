
***

Plan de tests et résultats - GL02
Plan de tests :
Afin de définir les éléments de programmes à débugger en priorité, nous avons priorisé les problèmes en les répartissant en 3 catégories : 
Tout d’abord, nous avons cherché à résoudre les problèmes majeurs présents dans les différents programmes. Ceux-ci sont en réalité des bouts de codes rendant non fonctionnelle une SPEC liée à la demande du client. Ces erreurs rendant le logiciel non conforme aux exigences du client, nous avons décidé de prioriser le débogage de celles-ci.

Dans notre cas, nous n’avons trouvé qu’une seule partie du code non fonctionnelle : celle du iCalendar. Nous avons donc un membre de l’équipe de débogage qui s’est chargé de rédiger un ticket. Sa mission était alors de comprendre l’origine de l’erreur rencontrée par l’équipe de développement du logiciel et de la corriger.

Ensuite, nous nous sommes focalisés sur la résolution des problèmes considérés comme mineurs, bien que non négligeables. De façon générale, cette catégorie comprend les programmes guidant mal l’utilisateur lors de sa navigation ainsi que ceux ne l’assistant pas correctement en cas d’erreur ou d’incompréhension.
Pour procéder, nous avons testé tous les programmes un à un en nous laissant guider par les instructions du readme et avons analysé la gestion d’erreur et de succès.

Ainsi, un autre membre de l’équipe de débogage a rédigé deux tickets liés aux programmes exécutant les SPECs 1 et 2. Ceux-ci, bien que fonctionnels, ne guidaient aucunement l’utilisateur lorsqu’il effectuait une erreur lors de la saisie de commande. 
Aussi, un membre de l’équipe s’est chargé de compléter le readme proposé par l’équipe de développement : Ce dernier ne permettait pas d’assurer des instructions suffisantes pour exécuter la SPEC 3 du programme.
Enfin, afin de réaliser un nombre de tickets significatif (2 par personne donc 6), nous avons réalisé des améliorations dans la description du code afin de mieux le commenter.

C’est dans cette optique que nous avons commenté de façon plus détaillée les SPECs 3, 4 et 5 du programme.

***

Résultats : 
1. Ticket bug iCalendar : Le ticket est encore ouvert. Le problème lié au non fonctionnement de cette SPEC a été identifié mais n’a pour l’heure pas encore été résolu. Le code créant générant les informations dans le iCalendar est fonctionnel mais ne permet pas d’être exporté dans un fichier lisible.
2. Ticket amélioration SPEC 1 : Des messages d’erreurs plus spécifiques à la situation ont été intégrés. Si l’utilisateur en difficulté suit les instructions de la console, il comprendra son erreur et pourra rectifier ses saisies. De plus, le readme lié à la section de la SPEC 1 a été complété par un complément d’information afin de s’assurer que l’utilisateur puisse, sans l’assistance d’un message d’erreur, exécuter le programme par lui-même. 
3. Ticket amélioration SPEC 2 : Un message d’erreur a été intégré lorsque l’utilisateur n’obtient aucun résultat à sa demande. Plusieurs hypothèses lui seront alors émises afin qu’il sache si cela est dû à une erreur de saisie ou une erreur de matière.
4. Ticket amélioration README : Le readme a été complété dans la section de la SPEC 3 afin de s’assurer que l’utilisateur puisse à partir des instructions exécuter la fonction du programme. Les fautes d’orthographe dans le readme ont aussi été corrigées.
5. Ticket amélioration SPEC 3 : La SPEC 3 a été commentée afin de permettre à un nouveau développeur de comprendre immédiatement la structure et le fonctionnement du programme.
6. Ticket amélioration SPEC 4 et 5 : Les SPECs 4 et 5 ont été commentées afin de permettre à un nouveau développeur de comprendre immédiatement la structure et le fonctionnement du programme.

