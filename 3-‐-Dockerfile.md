<html><head></head><body><p><span>Un </span><strong><span>Dockerfile</span></strong><span> est un fichier de configuration situé à la racine du projet. Il contient les instructions nécessaires pour construire une image Docker et préparer l'environnement dans lequel l'application sera exécutée.</span></p><h2><span>1. Créer un Dockerfile</span></h2><p><span>Pour conteneuriser une application, créez un fichier nommé </span><code><span>Dockerfile</span></code><span> à la racine du projet.</span></p><p><span>Voici un exemple pour une application Node.js :</span></p><pre><code><span>FROM node:22

WORKDIR /app

COPY package*.json ./

RUN npm install

COPY . .

EXPOSE 3332

CMD <span>["npm", "run", "start"]</span></span></code></pre><p><span>Ce fichier décrit les différentes étapes nécessaires à la préparation de l'application.</span></p><h2><span>2. Les instructions principales</span></h2>
Instruction | Rôle
-- | --
FROM | Définit l'image de base utilisée pour construire notre image. Ici, une image contenant Node.js version 22.
WORKDIR | Définit le répertoire de travail dans lequel les prochaines instructions seront exécutées. Docker crée ce répertoire s'il n'existe pas.
COPY | Copie des fichiers ou des dossiers depuis le contexte de construction vers l'image.
RUN | Exécute une commande pendant la construction de l'image. Ici, npm install installe les dépendances du projet.
EXPOSE | Documente le port sur lequel l'application est censée écouter dans le conteneur. Cette instruction ne publie pas le port sur la machine hôte.
CMD | Définit la commande exécutée par défaut au démarrage du conteneur.

<h2><span>3. Pourquoi copier les fichiers en plusieurs étapes ?</span></h2><p><span>Dans notre exemple, nous utilisons deux instructions </span><code><span>COPY</span></code><span> :</span></p><pre><code><span>COPY package*.json ./

RUN npm install

COPY . .</span></code></pre><p><span>Cette organisation permet de profiter du </span><strong><span>cache de Docker</span></strong><span>.</span></p><p><span>Docker peut réutiliser les couches précédentes lorsque les instructions et les fichiers dont elles dépendent n'ont pas changé.</span></p><p><span>Par exemple :</span></p><ul><li><p><span>Si vous modifiez uniquement le code de l'application, Docker peut réutiliser la couche contenant les dépendances installées.</span></p></li><li><p><span>Si vous modifiez </span><code><span>package.json</span></code><span> ou </span><code><span>package-lock.json</span></code><span>, Docker doit généralement réexécuter l'installation des dépendances.</span></p></li></ul><p><span>Cela permet d'accélérer la reconstruction des images.</span></p><h2><span>4. Exclure les fichiers inutiles avec </span><code><span>.dockerignore</span></code></h2><p><span>Lors de la construction d'une image, Docker utilise un contexte de construction : l'ensemble des fichiers accessibles aux instructions de construction.</span></p><p><span>Pour éviter de copier des fichiers inutiles ou sensibles dans ce contexte, vous pouvez créer un fichier </span><code><span>.dockerignore</span></code><span> à la racine du projet.</span></p><p><span>Exemple :</span></p><pre><code><span>node_modules
.git
.env</span></code></pre><p><span>Ces règles excluent les éléments correspondants du contexte de construction.</span></p><p><span>Cela évite notamment de copier les dépendances déjà installées sur votre machine et limite le risque d'inclure accidentellement des fichiers contenant des secrets dans l'image.</span></p><h2><span>5. Construire une image Docker</span></h2><p><span>Une fois le Dockerfile créé, vous pouvez construire l'image avec la commande suivante :</span></p><pre><code><span>docker build -t mon-application .</span></code></pre><ul><li><p><code><span>docker build</span></code><span> : construit une image Docker.</span></p></li><li><p><code><span>-t mon-application</span></code><span> : attribue un nom à l'image.</span></p></li><li><p><code><span>.</span></code><span> : indique que le répertoire courant est le contexte de construction.</span></p></li></ul><p><span>Pour vérifier que l'image a été créée :</span></p><pre><code><span>docker images</span></code></pre><h2><span>6. Démarrer un conteneur</span></h2><p><span>Une image peut ensuite être utilisée pour créer et démarrer un conteneur :</span></p><pre><code><span>docker run --rm -it -p 3332:3332 mon-application</span></code></pre><ul><li><p><code><span>docker run</span></code><span> : crée et démarre un conteneur à partir de l'image.</span></p></li><li><p><code><span>--rm</span></code><span> : supprime automatiquement le conteneur lorsqu'il s'arrête.</span></p></li><li><p><code><span>-it</span></code><span> : permet d'interagir avec le terminal.</span></p></li><li><p><code><span>-p 3332:3332</span></code><span> : publie le port </span><code><span>3332</span></code><span> du conteneur sur le port </span><code><span>3332</span></code><span> de la machine hôte.</span></p></li></ul><p><span>Pour que cet exemple fonctionne, l'application doit écouter sur le port </span><code><span>3332</span></code><span> dans le conteneur et le script </span><code><span>start</span></code><span> doit être défini dans le fichier </span><code><span>package.json</span></code><span>.</span></p></body></html>