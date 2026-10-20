# Utiliser MongoDB avec Docker Compose

Comme PostgreSQL, MongoDB peut être exécuté dans un conteneur Docker. Docker Compose permet de déclarer ce conteneur comme un service de notre application.

## 1. Ajouter un service MongoDB

Dans le fichier `docker-compose.yaml`, ajoutez un service `database` :

```yaml
services:
  app:
    build: .
    ports:
      - "3332:3332"

  database:
    image: mongo:8
    environment:
      MONGO_INITDB_ROOT_USERNAME: admin
      MONGO_INITDB_ROOT_PASSWORD: password
    ports:
      - "27017:27017"
    volumes:
      - mongo_data:/data/db

volumes:
  mongo_data:
```

Voici le rôle des principales instructions :

- `image: mongo:8` : utilise l'image MongoDB version 8.
- `MONGO_INITDB_ROOT_USERNAME` : définit le nom de l'utilisateur administrateur initial.
- `MONGO_INITDB_ROOT_PASSWORD` : définit son mot de passe initial.
- `ports` : rend le port MongoDB accessible depuis la machine hôte.
- `mongo_data` : conserve les données de MongoDB indépendamment du conteneur.
- `/data/db` : répertoire utilisé pour stocker les données de MongoDB dans ce conteneur.

Les identifiants de cet exemple sont destinés à l'apprentissage. Dans un véritable projet, utilisez des secrets adaptés et évitez de versionner les mots de passe dans Git.

## 2. Démarrer MongoDB

Pour construire et démarrer les services :

```bash
docker compose up -d
```

Vérifiez ensuite leur état :

```bash
docker compose ps
```

Pour consulter les logs de MongoDB :

```bash
docker compose logs -f database
```

Ces logs permettent notamment de vérifier si le serveur démarre correctement ou si une erreur survient pendant son initialisation.

## 3. Comprendre les identifiants MongoDB

Les variables `MONGO_INITDB_ROOT_USERNAME` et `MONGO_INITDB_ROOT_PASSWORD` servent à créer l'utilisateur administrateur initial lors de l'initialisation d'un répertoire de données vide.

Comme pour les autres bases de données, **modifier ces variables après l'initialisation ne modifie pas automatiquement le mot de passe enregistré dans MongoDB**.

Si le volume `mongo_data` contient déjà une base initialisée, MongoDB conserve son état existant.

Il faut donc distinguer :
- la configuration transmise au conteneur ;
- les utilisateurs réellement enregistrés dans MongoDB ;
- les données persistées dans le volume.

## 4. Se connecter à MongoDB

### Depuis un autre conteneur

Si votre API utilise le même projet Docker Compose, elle peut accéder à MongoDB avec le nom du service comme hôte.

Par exemple, la chaîne de connexion peut être stockée dans une variable d'environnement :

```env
MONGODB_URI=mongodb://admin:password@database:27017/?authSource=admin
```

Dans cette URL :
- `admin` est le nom de l'utilisateur ;
- `password` est son mot de passe ;
- `database` est le nom du service Compose ;
- `27017` est le port MongoDB ;
- `authSource=admin` indique la base dans laquelle l'utilisateur administrateur est authentifié.

Dans un véritable projet, placez les identifiants dans une configuration sécurisée plutôt que de les écrire directement dans le code source.

## 5. Conserver les données avec un volume

Sans volume persistant, les données stockées uniquement dans la couche d'écriture du conteneur risquent d'être perdues lorsque celui-ci est supprimé.

La configuration suivante associe un volume au répertoire de données de MongoDB :

```yaml
volumes:
  - mongo_data:/data/db
```

Le volume nommé `mongo_data` conserve les données lorsque le conteneur est recréé.

Vous pouvez donc arrêter les services puis les redémarrer :

```bash
docker compose down
docker compose up -d
```

Les données restent présentes tant que le volume est conservé.

En revanche, la commande suivante supprime également les volumes gérés par le projet :

```bash
docker compose down -v
```

**Attention : cette commande peut supprimer définitivement les données de la base.** Ne l'utilisez que si vous souhaitez réellement réinitialiser l'environnement et que les données peuvent être perdues.

## 6. Déboguer MongoDB

Si votre application ne parvient pas à se connecter, commencez par examiner l'état du service et ses logs.

```bash
docker compose ps
docker compose logs database
```

Vous pouvez ensuite ouvrir un shell MongoDB dans le conteneur :

```bash
docker compose exec database mongosh \
  -u admin \
  -p \
  --authenticationDatabase admin
```

Le client vous demandera le mot de passe. Cette méthode évite de l'inscrire directement dans la commande.

Une fois connecté, vous pouvez consulter les bases de données :

```javascript
show dbs
```

Pour consulter la base courante :

```javascript
db
```

Pour vérifier l'utilisateur authentifié :

```javascript
db.runCommand({ connectionStatus: 1 })
```

Si l'authentification échoue après un changement de mot de passe, vérifiez notamment :
- le mot de passe réellement enregistré dans MongoDB ;
- la base d'authentification utilisée ;
- les identifiants transmis par l'application ;
- le volume associé au conteneur.