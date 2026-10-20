Une application web est souvent composée de plusieurs éléments :
- Un frontend Angular, qui fournit l'interface utilisateur.
- Une API Express, qui contient la logique métier et communique avec la base de données grâce à Prisma.
- Une base de données MySQL, qui stocke les informations de l'application.

Dans cet exemple, le frontend et l'API sont stockés dans deux dépôts Git distincts. Un troisième dépôt est dédié à Docker Compose et à la configuration de l'environnement.

## 1. Organiser les dépôts
Nous allons utiliser trois dépôts indépendants :
```
frontend-angular/          # Dépôt Git 1
├── Dockerfile
├── .dockerignore
└── ...

api-express/               # Dépôt Git 2
├── Dockerfile
├── .dockerignore
├── prisma/
│   ├── schema.prisma
│   └── migrations/
└── ...

docker-environnement/      # Dépôt Git 3
├── docker-compose.yaml
├── .env
└── .gitignore
```
Le troisième dépôt ne contient pas le code source des applications. Il permet de réunir les services et de centraliser leurs variables de configuration.

Pour utiliser cette organisation, les deux dépôts applicatifs doivent être récupérés localement à côté du dépôt Docker, ou leurs images doivent être publiées dans un registre. Dans cet exemple, nous utiliserons des chemins relatifs vers les deux dépôts locaux.
## 2. Configurer les Dockerfiles
Chaque application possède son propre `Dockerfile`. Ces fichiers décrivent comment construire l'image nécessaire à son exécution.

### 2.1. Dockerfile du frontend
Fichier `frontend-angular/Dockerfile` :
```
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

EXPOSE 4200

CMD ["npm", "start", "--", "--host", "0.0.0.0"]
```

- `FROM` : utilise une image contenant Node.js.
- `WORKDIR` : définit le répertoire de travail.
- `COPY` : copie les fichiers du projet dans l'image.
- `RUN` : installe les dépendances à partir du fichier de verrouillage avec npm ci.
- `EXPOSE` : documente le port utilisé par le serveur de développement Angular.
- `CMD` : démarre le serveur Angular et le rend accessible depuis l'extérieur du conteneur.

Cet exemple suppose que le script start du `package.json` lance Angular avec `ng serve`. Il s'agit d'une configuration de développement local.

### 2.2. Dockerfile de l'API
Fichier `api-express/Dockerfile` :
```
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npx prisma generate

EXPOSE 3332

CMD ["sh", "-c", "npx prisma migrate deploy && npm start"]
```

Ce Dockerfile suit la même logique que celui du frontend, mais prépare et démarre l'API Express.
- `RUN npx prisma generate` : génère le client Prisma utilisé par l'application.
- `EXPOSE 3332` : documente le port utilisé par l'API.
- `CMD ["sh", "-c", "npx prisma migrate deploy && npm start"]` : applique les migrations en attent et démarre l'API avec le script `start` défini dans `package.json`. (si les migrations échouent, l'api ne sera pas lancé)

Ajoutez un fichier `.dockerignore` dans chaque dépôt applicatif :
```
node_modules
.git
.env
```
Le fichier `.dockerignore` empêche de copier les dépendances locales et le dossier Git au moment du build.

## 3. Configurer les services avec Docker Compose
Dans le troisième dépôt, créez le fichier `docker-environnement/docker-compose.yaml`.

Cet exemple suppose que les trois dépôts sont placés côte à côte sur votre machine :
```
projets/
├── frontend-angular/
├── api-express/
└── docker-environnement/
```

Fichier `docker-compose` complet :
```
services:
  frontend:
    build:
      context: ../frontend-angular
    ports:
      - "${FRONTEND_PORT}:4200"
    depends_on:
      - api

  api:
    build:
      context: ../api-express
    ports:
      - "${API_PORT}:3332"
    environment:
      DATABASE_URL: ${DATABASE_URL}
      PORT: 3332
    depends_on:
      database:
        condition: service_healthy

  database:
    image: mysql:8.4
    environment:
      MYSQL_DATABASE: ${MYSQL_DATABASE}
      MYSQL_USER: ${MYSQL_USER}
      MYSQL_PASSWORD: ${MYSQL_PASSWORD}
      MYSQL_ROOT_PASSWORD: ${MYSQL_ROOT_PASSWORD}
    volumes:
      - mysql_data:/var/lib/mysql
    healthcheck:
      test:
        - CMD-SHELL
        - 'mysqladmin ping -h 127.0.0.1 -uroot -p"$$MYSQL_ROOT_PASSWORD"'
      interval: 5s
      timeout: 5s
      retries: 20

volumes:
  mysql_data:
```

### Comprendre les points importants
- `context: ../frontend-angular` : indique à Docker où trouver le code du frontend et son Dockerfile, même si le fichier Compose se trouve dans un autre dépôt.
- `context: ../api-express` : permet de construire l'image de l'API. Le même contexte est utilisé par le service migrate.
- `condition: service_healthy` : attend que MySQL soit correctement lancé avant de démarrer l'API.
- `volumes` : conserve les données de MySQL indépendamment du cycle de vie des conteneurs.

## 4. Configurer les variables d'environnement

Dans le dépôt `docker-environnement`, créez un fichier `.env` :
```
FRONTEND_PORT=4200
API_PORT=3332

MYSQL_DATABASE=app_db
MYSQL_USER=app
MYSQL_PASSWORD=app_password
MYSQL_ROOT_PASSWORD=root_password

DATABASE_URL=mysql://app:app_password@database:3306/app_db
```
Docker Compose lit automatiquement ce fichier pour remplacer les expressions `${VARIABLE}` présentes dans `docker-compose.yaml`.

## Pourquoi utiliser un fichier .env ?
Il permet de centraliser les paramètres de l'environnement :
- les ports exposés sur la machine ;
- le nom de la base de données ;
- les identifiants MySQL ;
- l'URL de connexion utilisée par Prisma.
Le fichier `.env` doit être placé à côté de compose.yaml et ne doit pas être versionné s'il contient des secrets.

Ajoutez au `.gitignore` du dépôt Docker :
`.env`


**NE VERSIONNER JAMAIS VOTRE** `.env` **!**

En revanche vous pouvez versionner un fichier `.env.example` contenant les mêmes variables avec des valeurs fictives, afin que les autres développeurs sachent comment configurer leur environnement.

Les identifiants ci-dessus sont réservés à un environnement local. Pour un déploiement réel, utilisez des secrets adaptés.

### 5. Comment les services communiquent ?

Docker Compose crée un réseau interne pour les services du projet.

L'API Express se connecte à MySQL avec l'URL suivante :
`mysql://app:app_password@database:3306/app_db`

- `app` : utilisateur MySQL.
- `app_password` : mot de passe correspondant.
- `database` : nom du service MySQL dans Compose.
- `3306` : port interne de MySQL.
- `app_db` : nom de la base de données.
Il ne faut pas utiliser `localhost` dans cette URL : depuis le conteneur de l'API, `localhost` désignerait le conteneur de l'API lui-même.

Le port de MySQL n'est pas accessible sur la machine hôte, car seule l'API à l'intérieur du conteneur a besoin d'y accéder, docker passera donc par une communication interne entre service du même réseau. C'est une configuration plus restrictive.

Le navigateur, en revanche, doit pouvoir accéder à l'API sur `http://localhost:3332`. L'application Angular doit donc être configurée pour appeler cette adresse en développement. La variable `DATABASE_URL` est réservée au backend : elle ne doit jamais être exposée au frontend.

## 6. Démarrer l'application complète
Depuis le dossier docker-environnement, exécutez :
`docker compose up --build`


Docker Compose va :
1. Construire les images Angular et Express.
2. Démarrer MySQL et attendre qu'il soit prêt.
3. Exécuter les migrations Prisma déjà présentes dans le dépôt de l'API.
4. Démarrer l'API si les migrations ont réussi.
5. Démarrer le frontend.

## Commandes utiles : 
Vérifier l'état des services

`docker compose ps`

Consulter les logs de l'API

`docker compose logs -f api`

Consulter les logs des migrations-ils 

`docker compose logs migrate`

Arrêter les services

`docker compose down`


Le frontend est accessible sur `http://localhost:4200` et l'API sur `http://localhost:3332`.

Le volume `mysql_data` conserve les données entre les redémarrages. La commande `docker compose down -v` supprime également ce volume et donc les données persistées.