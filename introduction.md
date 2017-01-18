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

 Docker propose une manière pour construire un container auto suffisant et léger, qui peut être installé sur différentes cibles de manière identique. deux notion de base pour docker : image et contener:
image : c est le base d ou on construire notre conteneur (comme classe en java)
Un conteneur est une enveloppe virtuelle qui permet de packager une application avec tous les éléments dont elle a besoin pour fonctionner : fichiers source, runtime, librairies, outils et fichiers. Ils sont packagés en un ensemble cohérent et prêt à être déployé sur un serveur et son OS.
Contrairement à  la virtualisation de serveurs et à une machine virtuelle, le conteneur n’intègre pas d’OS, il s’appuie directement sur le système d’exploitation du serveur sur lequel il est déployé.

### histoire du docker : 
Docker a été développé par Solomon Hykes pour un projet interne de dotCloud, une société proposant une plate-forme en tant que service, avec les contributions d'Andrea Luzzardi et Francois-Xavier Bourlet, également employés de dotCloud. Docker est une évolution basée sur les technologies propriétaires de dotCloud, elles-mêmes construites sur des projets open source.
Docker a été distribué en tant que projet open source à partir de mars 2013.
Au 18 novembre 2013, le projet a été mis en favoris plus de 7 300 fois sur GitHub (14e projet le plus populaire), avec plus de 900 forks et 200 contributeurs.
Au 9 mai 2014, le projet a été mis en favoris plus de 11 000 fois sur GitHub, avec plus de 1 900 forks et 420 contributeurs.
En octobre 2015, le projet a été mis en favoris plus de 25 000 fois sur GitHub, avec plus de 6 500 forks et 1 100 contributeurs.
En septembre 2016, le projet a été mis en favoris plus de 34 000 fois sur GitHub, avec plus de 10 000 forks et 1 400 contributeurs.

En bref Docker est habituellement utilisé pour :
•	Automatiser le packaging et déploiement d’application.
•	Création de PAAS environnement léger et / ou privé.
•	Intégration continue, déploiement continu, test automatisé : DevOps.
•	Gestion de déploiement d’applications “scalable”.

Docker va également permettre aux administrateurs IT d'accélérer le déploiement des applications aussi bien pour la phase de développement que de production, et va permettre une circulation plus rapide entre serveurs sur site et machines virtuelles dans le cloud. Les experts techniques peuvent délivrer plus rapidement des applications d'entreprise sur tout type de plate-forme, à travers les serveurs sur site et les machines virtuelles dans le cloud, sans les modifier. Cela accroit leur agilité : ils peuvent mieux répondre aux besoins de l'entreprise et à l'évolution du marché. Et la procédure est vraiment plus simple : un « Copier>Exécuter » suffit, au lieu du traditionnel « Installer>Configurer>Exécuter ».
  Un développeur travaille souvent sur son PC avec une configuration en propre. Mais au fil des tests, recette, déploiement et mise en production sur d’autres serveurs dans le cloud, privé et public, les configurations peuvent êtres différentes. Les réactions de l’application seront alors différentes et vous pouvez avoir des régressions fonctionnelles. Avec les containers, chaque partie de l’application est dans un container. Du fait que cela soit standard, l’environnement sera identique sur n’importe quelle plateforme, ce qui fait gagner un temps précieux dans les projets de développements. »

Pour comparer avec la virtualisation classique,
 les hyperviseurs doivent créer une copie complète du système d’exploitation qui fonctionne sur un espace matériel virtuel. L’hyperviseur est donc responsable de tous les échanges de données. Exécuter plusieurs machines virtuelles sur un même serveur demande de grosses performances et un nombre suffisant de ressources pour assumer plusieurs machines virtuelles.
Tandis que les conteneurs peuvent fournir:
•	Vitesse - au lieu de minutes, il est probablement 2 à 3 secondes
•	Petite mémoire applications allocation en mémoire plutôt que de disques
•	Encombrement minimal - à la place de milliers de Mo, il est des dizaines de Mo
•	De nombreuse exécution - 100 conteneurs pourraient être exécutés en parallèle sur une seule  
               boîte
•	Résilience - lorsque vous avez un accident, vous pouvez relancer immédiatement
•	Sécurité - si un conteneur à une attaque DDOS, les autres ne seront pas affectés
      Sauvegarde - à l'aide des fichiers file-systems

###  Quelles sont les limites de la technologie Docker ? 

Initialement limité à Linux, Docker va être porté sur Windows dans le cadre de la prochaine version du serveur de Microsoft (Windows Server 2016). Cette annonce fait suite à un partenariat signé par Docker avec l'éditeur de Redmond. Il n'en reste pas moins que les containers créés sur Linux, ne pourront être portables sur Windows, et réciproquement. Il s'agit là de la limite majeure de Docker, et sa principale différence avec la virtualisation traditionnelle. Une machine virtuelle embarquant Linux peut en effet tourner sur un serveur Windows, et inversement.

Les Basiques:
a) La récupération :
Docker propose également d’héberger et partager des containers ce qui permet de pouvoir facilement les rechercher et les utiliser.
Recherche en ligne de commande:	
