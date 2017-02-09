Docker peut construire des images automatiquement en lisant les instructions d'un Dockerfile. 

Un Dockerfile est un document texte qui contient toutes les commandes qu'un utilisateur peut appeler sur la ligne de commande pour assembler une image.

les commandes que vous pouvez utiliser dans un Dockerfile: 

- La commande docker **build** génère une image à partir d'un Dockerfile et d'un contexte. Le contexte du build est les fichiers à un emplacement spécifié PATH ou URL. Le PATH est un répertoire sur votre système de fichiers local. L'URL est un emplacement de dépôt Git.

- Docker exécute les instructions dans un Dockerfile dans l'ordre. La première instruction doit être «**FROM**» pour spécifier l'image de base à partir de laquelle vous construisez.

- Docker traite les lignes qui commencent par # comme un commentaire.

- L'instruction **RUN** exécute toutes les nouveaux commandes sur un nouveaux  "layer" sur l'image courante et valide les résultats. L'image commise qui en résulte sera utilisée pour l'étape suivante du Dockerfile.

- L'objectif principal d'un **CMD** est de fournir des valeurs par défaut pour un conteneur d'exécution.

- L'instruction **MAINTAINER** définit le champ Auteur des images générées.

- L'instruction **EXPOSE** informe Docker que le conteneur écoute sur les ports réseau spécifiés au moment de l'exécution

- L'instruction **ENV** définit la variable d'environnement <clé> sur la valeur <valeur>. Cette valeur sera dans l'environnement de toutes les commandes "descendant" Dockerfile et peut être remplacé en ligne dans beaucoup aussi bien.

L'instruction ENV comporte deux formulaires. La première forme, ENV <key> <value>, définira une variable unique à une valeur. La chaîne entière après le premier espace sera traitée comme <valeur> - y compris les caractères tels que les espaces et les guillemets.

La seconde forme, ENV <key> = <value> ..., permet de définir plusieurs variables à la fois. Notez que la deuxième forme utilise le signe égal (=) dans la syntaxe, tandis que la première forme ne le fait pas. Comme l'analyse de ligne de commande, les guillemets et les barres obliques .

- L'instruction **VOLUME** crée un point de montage avec le nom spécifié et le marque en tenant des volumes montés extérieurement à partir d'un hôte natif ou d'autres conteneurs.

...
dockerfile [exemple](https://github.com/walid-amer/docker-container/blob/master/from-file):