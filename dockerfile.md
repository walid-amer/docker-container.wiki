Docker peut construire des images automatiquement en lisant les instructions d'un Dockerfile. 

Un Dockerfile est un document texte qui contient toutes les commandes qu'un utilisateur peut appeler sur la ligne de commande pour assembler une image.

les commandes que vous pouvez utiliser dans un Dockerfile: 

- FROM Définit l'image de base pour les instructions suivantes.

- MAINTAINER Définir le champ Auteur des images générées..

- RUN Exécuter toutes les commandes d'un nouveau layer sur l'image courante et valider les résultats.

- CMD Fournir des valeurs par défaut pour un conteneur d'exécution.

- EXPOSEInforme Docker que le conteneur écoute sur les ports réseau spécifiés au moment de l'exécution. REMARQUE: ne rend pas les ports accessibles.

- ENV Définit la variable d'environnement.
- ADD Ouvre de nouveaux fichiers, des répertoires ou des fichiers distants vers le conteneur. Invalide les caches. Évitez ADD et utilisez COPY à la place.

- COPY Copie de nouveaux fichiers ou répertoires dans le conteneur.

- ENTRYPOINT Configure un conteneur qui s'exécutera en tant qu'exécutable.


- VOLUME Crée un point de montage pour des volumes montés à l'extérieur ou d'autres conteneurs.

- USER Définit le nom d'utilisateur pour les commandes suivantes RUN / CMD / ENTRYPOINT.

- WORKDIR Définit le répertoire de travail.

- ARG Définit une variable de temps de construction.

- ONBUILD Ajoute une instruction de déclenchement lorsque l'image est utilisée comme base pour une autre construction.

- STOPSIGNAL Définit le signal d'appel système qui sera envoyé au conteneur pour quitter.

- LABEL Appliquer des métadonnées clé / valeur à vos images, conteneurs ou démons.

-[Exemple dockerfile](https://github.com/walid-amer/docker-container/blob/master/from-file)