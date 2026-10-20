<html><head></head><body><h2><span>Docker Compose</span></h2><p><span>Docker Compose permet de </span><strong><span>configurer et de gérer une application conteneurisée à l'aide d'un seul fichier de configuration</span></strong><span>.</span></p><p><span>Plutôt que de lancer manuellement chaque conteneur avec plusieurs commandes </span><code><span>docker run</span></code><span>, nous décrivons les services de notre application dans un fichier </span><code><span>docker-compose.yaml</span></code><span>, pour les démarrer ensemble.</span></p>

<h2>Qu'est-ce qu'un service ?</h2>

Un **service** représente un élément de notre application que nous souhaitons exécuter dans un conteneur.

Par exemple, une application web peut être composée de plusieurs services :
- Un service pour le frontend (interface utilisateur).
- Un service pour le backend (API).
- Un service pour la base de données.

Chaque service possède sa propre configuration et peut être démarré ou arrêté indépendamment des autres.

Docker Compose permet de **décrire et de gérer l'ensemble de ces services depuis un seul fichier de configuration**.

<h2> Structure d'un docker-compose </h2>
<h3><span>1. Créer le fichier </span><code><span>docker-compose.yaml</span></code></h3><p><span>À la racine du projet, créez un fichier </span><code><span>docker-compose.yaml</span></code><span> :</span></p><pre><code><span>services:
  app:
    build: .
    ports:
      - "3332:3332"</span></code></pre><p><span>Ce fichier décrit les services nécessaires à l'application.</span></p><ul><li><p><code><span>services</span></code><span> : définit les services qui composent l'application.</span></p></li><li><p><code><span>app</span></code><span> : nom du service. Vous pouvez choisir le nom que vous souhaitez.</span></p></li><li><p><code><span>build: .</span></code><span> : indique que l'image doit être construite à partir du Dockerfile situé dans le répertoire courant.</span></p></li><li><p><code><span>ports</span></code><span> : permet de rendre un port du conteneur accessible depuis la machine hôte.</span></p></li><li><p><code><span>"3332:3332"</span></code><span> : associe le port </span><code><span>3332</span></code><span> de la machine au port </span><code><span>3332</span></code><span> du conteneur.</span></p></li></ul><h3><span>2. Démarrer l'application</span></h3><p><span>Pour construire l'image et démarrer le conteneur, exécutez :</span></p><pre><code><span>docker compose up --build</span></code></pre><p><span>Docker Compose construit l'image si nécessaire, puis démarre les services définis dans le fichier.</span></p><p><span>Pour arrêter les services, utilisez :</span></p><pre><code><span>docker compose down</span></code></pre><h3><span>3. Les commandes essentielles</span></h3>


<li><code>docker compose up</code> : Démarre les services.</li>
<li><code>`docker compose up --build`</code> : Reconstruit les images nécessaires avant de démarrer les services.</li>
<li><code>`docker compose down`</code> : Arrête et supprime les conteneurs et le réseau créés par Compose.</li>
<li><code>`docker compose logs`</code> : Affiche les journaux des services.</li>