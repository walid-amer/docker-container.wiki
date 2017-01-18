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
