Conteneuriser une application

Pour conteneuriser une application avec Docker, il faut :

1. Créer un Dockerfile à la racine du projet. Il décrit les instructions nécessaires pour construire l'image Docker de l'application.
2. Construire l'image Docker à partir du **Dockerfile** :
   `docker build -t app-name .`
   
   - `docker build` : construit une image Docker.
   - `-t app-name` : donne un nom à l'image.
   - `.` : indique que le contexte de construction est le répertoire courant.
3. Créer et démarrer un **conteneur** à partir de cette image :
   `docker run --rm -it -p 3332:3332 app-name`
   
   - `docker run` : crée et démarre un conteneur.
   - `--rm` : supprime automatiquement le conteneur lorsqu'il s'arrête.
   - `-it` : permet une interaction avec le terminal.
   - `-p 3332:3332` : publie le port `3332` du conteneur sur le port `3332` de la machine.
   - `app-name` : indique l'image à utiliser.

L'option `-p` est nécessaire si l'on veut accéder à l'application depuis la machine hôte via ce port. 

Le **Dockerfile** permet de construire une image, puis cette image permet de créer et de démarrer un conteneur.