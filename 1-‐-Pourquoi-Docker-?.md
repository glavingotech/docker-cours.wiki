# Comprendre Docker : fonctionnement et utilité

## 1. Pourquoi utiliser Docker ?

Lorsqu'on développe une application, celle-ci dépend d'un environnement pour fonctionner : une version de Node.js, des bibliothèques, une base de données ou encore certaines configurations.

Un problème fréquent apparaît lorsqu'une application fonctionne sur la machine du développeur, mais pas sur celle d'un autre développeur ou sur le serveur de production.

Ces différences peuvent provenir des versions des logiciels installés, des dépendances ou de la configuration de l'environnement.

**Docker permet de standardiser l'environnement d'exécution d'une application** en regroupant les éléments nécessaires dans une image, à partir de laquelle on peut créer des conteneurs.

L'objectif est de faciliter le développement, les tests, le déploiement et la reproduction d'un environnement sur différentes machines.

## 2. Comment fonctionne Docker ?

Docker s'appuie principalement sur trois éléments : le Dockerfile, l'image et le conteneur.

### Le Dockerfile

Le Dockerfile contient les instructions permettant de construire une image Docker.

Il décrit notamment l'environnement de base à utiliser, les fichiers à copier et les commandes à exécuter pour préparer l'application.

### L'image Docker

L'image est un modèle construit à partir d'un Dockerfile, ou récupéré depuis un registre d'images comme Docker Hub.

Elle contient le système de fichiers, les dépendances et les éléments nécessaires à l'exécution de l'application.

### Le conteneur

Le conteneur est une instance créée à partir d'une image.

Il permet d'exécuter l'application dans un environnement isolé du reste de la machine. Plusieurs conteneurs peuvent être créés à partir d'une même image.

## 3. Le cycle de vie d'une application avec Docker

1. On décrit l'environnement de l'application dans un Dockerfile.
2. On construit une image Docker.
3. On crée et démarre un conteneur à partir de cette image.
4. On peut arrêter, supprimer ou recréer le conteneur sans avoir à reconstruire systématiquement l'image.

## 4. À quoi sert Docker Compose ?

Une application peut être composée de plusieurs éléments : un frontend, une API et une base de données.

Docker Compose permet de décrire et de gérer ces différents services depuis un fichier `docker-compose.yaml`.

Il devient ainsi possible de configurer leurs images, leurs ports, leurs volumes et leurs variables d'environnement, puis de démarrer l'ensemble avec une seule commande :

```bash
docker compose up
```

Docker Compose facilite le lancement d'une application composée de plusieurs services.

## 5. Pourquoi utiliser Docker dans un projet ?

Docker apporte plusieurs avantages :

- **Reproductibilité :** les développeurs peuvent utiliser un environnement défini de manière cohérente.
- **Portabilité :** une image peut être utilisée sur différentes machines compatibles avec Docker.
- **Isolation :** les applications et leurs dépendances sont isolées dans des conteneurs.
- **Simplicité :** il est possible de démarrer rapidement une base de données ou un service sans l'installer directement sur sa machine.
- **Déploiement :** les images permettent de préparer et de distribuer un environnement d'exécution de façon standardisée.