###  introduction:
L’installation et la configuration de package/logiciel sont une problématique omniprésente dans la gestion du SI. Ces processus, bien qu’existants depuis la création de l’informatique, restent une activité complexe :
•	Gestion des dépendances –ex: l’installation de Tomcat nécessite une JVM
•	Gestion de version –ex: Tomcat 7 nécessite une JVM 7, la machine host peut avoir  3 JVM installées en v6, v7   et v8. Comment s’assurer d’utiliser la bonne ?
•	Gestion de la configuration –ex: un Tomcat nécessite l’ouverture de port, de configuration de sécurité…
•	Gestion des mises à jour
•	Gestion des actions & commandes – lancement du service, installation de modules applicatifs…
Ces problématiques sont d’autant plus importantes qu’il est nécessaire de les dérouler de nombreuses fois en fonction de différentes cibles : multi instance, environnements dev/recette/prod….

**Docker **propose une manière pour construire un container auto suffisant et léger, qui peut être installé sur différentes cibles de manière identique.

Vous pouvez penser Docker comme étant un gestionnaire de conteneurs pour les systèmes d'exploitation basés sur UNIX. Donc, fondamentalement, il vous permet de créer de nombreux environnements isolés sur un seul noyau .
Docker permet d'embarquer une application dans un container virtuel qui pourra s'exécuter sur n'importe quel serveur. D'abord optimisé pour Linux, il l'est désormais pour Windows Server.

