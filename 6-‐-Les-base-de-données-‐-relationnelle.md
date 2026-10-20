## Utiliser une base de données avec Docker

Il est possible d'exécuter une base de données dans un conteneur Docker, comme n'importe quel autre service de notre application.

Cela permet d'installer et de configurer rapidement une base de données sans avoir à l'installer directement sur notre machine.

Par exemple, nous pouvons utiliser PostgreSQL ou MongoDB dans un conteneur.

### 1. Ajouter une base de données avec Docker Compose

Pour ajouter une base de données à notre application, il suffit de déclarer un nouveau service dans le fichier `docker-compose.yaml`.

Exemple avec PostgreSQL :

```yaml
services:
  app:
    build: .
    ports:
      - "3332:3332"

  database:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app_db
```

Dans cet exemple :

- `database` est le nom du service.
- `image` indique l'image Docker à utiliser. Ici, PostgreSQL version 17.
- `environment` permet de transmettre des variables d'environnement au conteneur.
- `POSTGRES_USER` définit l'utilisateur de la base de données.
- `POSTGRES_PASSWORD` définit son mot de passe.
- `POSTGRES_DB` définit le nom de la base de données à créer.

Pour démarrer les services, exécutez :

```bash
docker compose up -d
```

L'option `-d` permet de démarrer les conteneurs en arrière-plan.

**Attention :** ceci est un exemple dans un projet réel, il faut utiliser un secret adapté et ne pas versionner les identifiants sensibles dans le dépôt Git.

### 2. Comprendre la persistance des données

Par défaut, les données d'une base de données ne doivent pas être considérées comme durablement conservées si elles sont stockées uniquement dans la couche d'écriture du conteneur.

Si le conteneur est supprimé et recréé, les données qui n'ont pas été stockées de manière persistante peuvent être perdues.

Pour éviter cela, Docker propose les **volumes**.

Un volume permet de conserver des données indépendamment du cycle de vie d'un conteneur.

### 3. Ajouter un volume à la base de données

Modifiez le service `database` :

```yaml
services:
  database:
    image: postgres:17
    environment:
      POSTGRES_USER: app
      POSTGRES_PASSWORD: password
      POSTGRES_DB: app_db
    volumes:
      - postgres_data:/var/lib/postgresql/data

volumes:
  postgres_data:
```

Dans cette configuration :

- `postgres_data` est le nom du volume Docker.
- `/var/lib/postgresql/data` est le répertoire dans lequel PostgreSQL stocke ses données dans le conteneur.
- La déclaration finale `volumes` permet à Docker Compose de gérer ce volume.

Les données sont ainsi conservées lorsque le conteneur est supprimé puis recréé, tant que le volume est conservé.

**À retenir :** supprimer un conteneur et supprimer un volume sont deux opérations différentes. La commande `docker compose down -v` supprime également les volumes déclarés par le projet.

### 4. Comment l'application communique-t-elle avec la base de données ?

Lorsque plusieurs services sont déclarés dans le même fichier Compose, Docker Compose crée un réseau permettant aux conteneurs de communiquer entre eux.

L'application peut donc accéder à la base de données en utilisant le nom du service comme nom d'hôte.

Par exemple, pour PostgreSQL :

```env
DB_HOST=database
DB_PORT=5432
DB_NAME=app_db
DB_USER=app
DB_PASSWORD=password
```

Ici, `database` correspond au nom du service défini dans le fichier Compose.

Il n'est généralement pas nécessaire de publier le port de la base de données sur la machine hôte si seul le backend doit y accéder.
