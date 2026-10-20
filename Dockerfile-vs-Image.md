## Dockerfile vs Image Docker

Pour créer un conteneur, Docker a besoin d'une image. Cette image peut être construite à partir d'un Dockerfile ou récupérée depuis un registre d'images comme Docker Hub.

### 1. L'image Docker

Une image Docker est un modèle contenant les éléments nécessaires à l'exécution d'une application : système de fichiers, dépendances et configuration.

Elle sert de base à la création des conteneurs.

Une image peut être construite localement à partir d'un Dockerfile ou téléchargée depuis un registre d'images.

### 2. Docker Hub : récupérer des images existantes

Docker Hub est un registre en ligne qui héberge des images Docker, notamment celles de nombreux logiciels courants.

Vous pouvez y trouver, par exemple, des images pour Node.js, MongoDB, PostgreSQL ou Nginx.

Site officiel : [[Docker Hub](https://hub.docker.com/)](https://hub.docker.com/)

Plutôt que de construire vous-même une image pour une base de données, vous pouvez utiliser directement une image existante :

```yaml
services:
  database:
    image: mongo:8
```

Ici, `image` indique l'image à utiliser. Si elle n'est pas disponible localement, Docker peut la télécharger depuis un registre.

### 3. `build` vs `image` dans Docker Compose

Dans le fichier `docker-compose.yaml`, ces deux propriétés répondent à des besoins différents.

**`build` : construire une image**

```yaml
services:
  app:
    build: .
```

Docker Compose construit l'image à partir du Dockerfile situé dans le contexte de construction indiqué par `.`.

**`image` : utiliser une image**

```yaml
services:
  database:
    image: mongo:8
```

Docker Compose utilise l'image MongoDB indiquée, en la récupérant si nécessaire depuis un registre.