Un dockerfile est un fichier de configuration situé à la racine de votre projet.
Il contient l'ensemble des commandes pour la mise en place d'un projet :

```
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install 

COPY . .

EXPOSE 3332

CMD ["npm","run", "start","--","--host", "0.0.0.0"]
```

**FROM** : Définit l'image de base utilisée pour construire notre image. Ici, nous utilisons une image contenant Node.js version 22.

**WORKDIR** : Définit le répertoire de travail dans lequel les prochaines instructions seront exécutées. Ici, /app. Docker crée ce répertoire s'il n'existe pas.

**COPY** : Copie des fichiers ou des dossiers depuis notre machine vers l'image Docker. Ici, nous copions d'abord les fichiers de dépendances, puis le reste du projet.

**RUN** : Exécute une commande pendant la construction de l'image. Ici, npm install installe les dépendances du projet.

**EXPOSE** : Indique le port sur lequel l'application est censée écouter dans le conteneur. Ici, le port 3332. Cette instruction ne publie pas le port sur la machine hôte. (N.B: utiliser la section 'port' dans docker-compose permet de ne plus avoir besoin de cette ligne dans le Dockerfile)

**CMD** : Définit la commande exécutée par défaut au démarrage d'un conteneur créé à partir de cette image. Ici, elle démarre l'application avec npm run start.