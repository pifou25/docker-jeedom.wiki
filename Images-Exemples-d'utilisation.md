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
```
docker run --rm -ti -v $PWD:/var/www/html php:7.3-apache-buster
```
