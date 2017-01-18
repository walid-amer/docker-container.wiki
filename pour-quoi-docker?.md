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
