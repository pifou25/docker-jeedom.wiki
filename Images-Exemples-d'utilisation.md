# Commandes utiles utilisant des images officielles

## Composer: installer les dépendances

utilisons [l'image officielle](https://hub.docker.com/_/composer) 
```
$ docker run --rm --interactive --tty \
  --volume $PWD:/app \
  composer <command>
```
exemple pour l'install:
```
docker run --rm -ti -v $PWD:/app composer install
```

## Lancer php-apache sur mon projet

j'utilise toujours le répertoire courant $PWD comme source du projet, et je dirige le port 80 du container vers le 8080 de l'hôte
```
docker run --rm -ti -v $PWD:/var/www/html -p 8080:80 php:7.3-apache-buster
```
