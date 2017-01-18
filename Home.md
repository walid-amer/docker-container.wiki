###  introduction:
L’installation et la configuration de package/logiciel sont une problématique omniprésente dans la gestion du SI. Ces processus, bien qu’existants depuis la création de l’informatique, restent une activité complexe :
•	Gestion des dépendances –ex: l’installation de Tomcat nécessite une JVM
•	Gestion de version –ex: Tomcat 7 nécessite une JVM 7, la machine host peut avoir  3 JVM installées en v6, v7   et v8. Comment s’assurer d’utiliser la bonne ?
•	Gestion de la configuration –ex: un Tomcat nécessite l’ouverture de port, de configuration de sécurité…
•	Gestion des mises à jour
•	Gestion des actions & commandes – lancement du service, installation de modules applicatifs…
Ces problématiques sont d’autant plus importantes qu’il est nécessaire de les dérouler de nombreuses fois en fonction de différentes cibles : multi instance, environnements dev/recette/prod….
### Qu’est que Docker?
Vous pouvez penser Docker comme étant un gestionnaire de conteneurs pour les systèmes d'exploitation basés sur UNIX. Donc, fondamentalement, il vous permet de créer de nombreux environnements isolés sur un seul noyau .
Docker permet d'embarquer une application dans un container virtuel qui pourra s'exécuter sur n'importe quel serveur. D'abord optimisé pour Linux, il l'est désormais pour Windows Server.

## Docker## propose une manière pour construire un container auto suffisant et léger, qui peut être installé sur différentes cibles de manière identique.

### histoire du docker : 
Docker a été développé par Solomon Hykes pour un projet interne de dotCloud, une société proposant une plate-forme en tant que service, avec les contributions d'Andrea Luzzardi et Francois-Xavier Bourlet, également employés de dotCloud. Docker est une évolution basée sur les technologies propriétaires de dotCloud, elles-mêmes construites sur des projets open source.
Docker a été distribué en tant que projet open source à partir de mars 2013.
Au 18 novembre 2013, le projet a été mis en favoris plus de 7 300 fois sur GitHub (14e projet le plus populaire), avec plus de 900 forks et 200 contributeurs.
Au 9 mai 2014, le projet a été mis en favoris plus de 11 000 fois sur GitHub, avec plus de 1 900 forks et 420 contributeurs.
En octobre 2015, le projet a été mis en favoris plus de 25 000 fois sur GitHub, avec plus de 6 500 forks et 1 100 contributeurs.
En septembre 2016, le projet a été mis en favoris plus de 34 000 fois sur GitHub, avec plus de 10 000 forks et 1 400 contributeurs.
