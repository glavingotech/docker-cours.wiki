Une application web est souvent composée de plusieurs éléments :

- Un **frontend**, qui fournit l'interface utilisateur.
- Une **API**, qui contient la logique métier et communique avec la base de données.
- Une **base de données**, qui stocke les informations de l'application.

Docker Compose permet de décrire ces différents services dans un seul fichier et de les démarrer ensemble.

## 1. Organiser le projet

Prenons l'exemple d'une application organisée de la manière suivante :

```text
mon-projet/
├── frontend/
│   └── Dockerfile
├── api/
│   └── Dockerfile
└── docker-compose.yaml
```

Chaque application possède son propre Dockerfile, tandis que le fichier `docker-compose.yaml` se trouve à la racine du projet.

### 1. Dockerfile du frontend
Fichier frontend/Dockerfile :

```
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 5173

CMD ["npm", "run", "dev", "--", "--host", "0.0.0.0"]
```

- `FROM` : utilise une image contenant Node.js.
- `WORKDIR` : définit le répertoire de travail.
- `COPY` : copie les fichiers du projet dans l'image.
- `RUN` : installe les dépendances.
- `EXPOSE` : documente le port utilisé par le serveur de développement.
- `CMD` : démarre Vite en mode développement.
Le paramètre `--host 0.0.0.0` permet au serveur de développement d'être accessible depuis l'extérieur du conteneur.

### 2. Dockerfile de l'API
Fichier api/Dockerfile :

```
FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3332

CMD ["npm", "run", "start"]
```
Ce Dockerfile suit la même logique que celui du frontend, mais démarre l'API avec le script start défini dans son `package.json`.

## 2. Configurer les services

Voici un exemple complet de fichier `docker-compose.yaml` utilisant un frontend React, une API Node.js et une base MongoDB.

```yaml
services:
  frontend:
    build: ./frontend
    ports:
      - "5173:5173"
    depends_on:
      - api

  api:
    build: ./api
    ports:
      - "3332:3332"
    environment:
      MONGODB_URI: mongodb://database:27017/app_db
    depends_on:
      - database

  database:
    image: mongo:8
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

Cet exemple suppose que le frontend utilise Vite, que l'API écoute sur le port `3332` et que MongoDB est configuré sans authentification, uniquement pour un environnement de développement isolé.

## 3. Comprendre la configuration

### Le frontend

```yaml
frontend:
  build: ./frontend
  ports:
    - "5173:5173"
  depends_on:
    - api
```

- `build: ./frontend` : construit l'image à partir du Dockerfile situé dans le dossier `frontend`.
- `ports` : rend le serveur de développement accessible depuis le navigateur sur le port `5173`.
- `depends_on` : indique que le service API doit être démarré avant le frontend.

Le frontend est accessible à l'adresse `http://localhost:5173`.

### L'API

```yaml
api:
  build: ./api
  ports:
    - "3332:3332"
  environment:
    MONGODB_URI: mongodb://database:27017/app_db
  depends_on:
    - database
```

- `build: ./api` : construit l'image de l'API à partir de son Dockerfile.
- `ports` : permet d'accéder à l'API depuis la machine hôte.
- `environment` : transmet à l'application l'URL de connexion à MongoDB.
- `depends_on` : indique que le service de base de données doit être démarré avant l'API.

### La base de données

```yaml
database:
  image: mongo:8
  volumes:
    - mongo_data:/data/db
```

- `image: mongo:8` : utilise une image MongoDB existante.
- `volumes` : conserve les données de la base indépendamment du conteneur.

Nous n'avons pas défini de `ports` pour MongoDB, car seul le backend a besoin de s'y connecter. Les services du même projet Compose peuvent communiquer sur leur réseau interne.

### Le volume

```yaml
volumes:
  mongo_data:
```

Cette déclaration permet à Docker Compose de gérer un volume nommé `mongo_data`, utilisé par MongoDB pour conserver ses données.

Supprimer le conteneur ne supprime pas automatiquement ce volume.

## 4. Comment les services communiquent-ils ?

Docker Compose crée un réseau permettant aux services de communiquer entre eux.

L'API peut joindre MongoDB grâce au nom du service `database` :

```text
mongodb://database:27017/app_db
```

En revanche, le navigateur de l'utilisateur ne peut pas résoudre directement le nom `database`. Si le frontend doit appeler l'API depuis le navigateur, il doit utiliser une adresse accessible depuis ce navigateur, par exemple :

```text
http://localhost:3332
```

Le frontend doit donc être configuré pour appeler l'API à cette adresse dans notre environnement local. En production, l'adresse sera généralement différente.

## 5. Démarrer l'application

Depuis la racine du projet, exécutez :

```bash
docker compose up --build
```

Cette commande construit les images nécessaires puis démarre les services.

Pour vérifier leur état :

```bash
docker compose ps
```

Pour consulter les logs de l'API :

```bash
docker compose logs -f api
```

Pour arrêter les services :

```bash
docker compose down
```

Les données de MongoDB restent conservées dans le volume nommé `mongo_data`.