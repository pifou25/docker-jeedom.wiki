# Download docker image from Docker Hub ?

L'image est enregistrée sur le docker hub:

`docker pull pifou25/jeedom`

lister l'image docker:

`docker image ls` ou `docker images` c'est pareil

démarrer une instance de l'image

# Git et Build image from Scratch ?

`git clone https://github.com/pifou25/docker-jeedom.git`

se placer dans le répertoire créé, créer le fichier .env avec le mot de passe root DB sur le modèle de .env.default ... puis lancer le build + run docker en mode detach:

`docker-compose run -d`

Ceci build et démarre 3 containers qui ont pour nom: jeedom db et adminer

# Inpsecter un container

`docker inspect {{contaier name}}

# 'Entrer' un container pour jouer dedans:

`docker exec -it {{container name}} /bin/bash`

# Re-build container après avoir modifié Dockerfile

`docker-compose up -d --build`

### Liens utiles

[docker hub container](https://github.com/docker-library/docs/blob/master/php/README.md#supported-tags-and-respective-dockerfile-links) et 
[readme sur github](https://github.com/docker-library/docs/blob/master/php/README.md#supported-tags-and-respective-dockerfile-links)

[Configure mariadb env with variables](https://hub.docker.com/r/linuxserver/mariadb)

Reference [Docker Compose](https://docs.docker.com/compose/reference/down/) [Dockerfile](https://docs.docker.com/engine/reference/builder/) and so on...