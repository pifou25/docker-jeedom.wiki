# Download docker image from Docker Hub ?

L'image est enregistrée sur le docker hub:

`docker pull pifou25/jeedom`

lister l'image docker:

`docker image ls` ou `docker images` c'est pareil

démarrer une instance de l'image

# Git et Build image from Scratch ?

`git clone https://github.com/pifou25/docker-jeedom.git`

créer le fichier .env avec le mot de passe root DB... puis lancer le build + run docker en mode detach:

`docker-compose run -d`

# 'Ouvrir' un container pour jouer dedans:

`docker exec -it {{container name}} /bin/bash`

# Re-build container après avoir modifié Dockerfile

`docker-compose up -d --build`
