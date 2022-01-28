# Apache

Cas simple db + Jeedom all-in-one géré par `supervisor` qui lance apache + cron

inclus `composer` pour la gestion des dépendances PHP

inclu également le container adminer (commun à toutes les branches)

# XDebug

Idem Apache (Jeedom + DB + phpmyadmin) avec l'extension XDebug activée dans le container Jeedom, utile pour débuger avec un IDE compatible Visual Studio Code par exemple.

# Master

docker-compose complet pour 9 containers :
* `installing` ; git clone pour avoir le projet sur l'host
* `Jeedom` : base `PHP-FPM` + toutes les extensions PHP nécessaires
* le scheduler : container pour remplacer le cron, exécute des actions planifiées dans d'autres containers 
* `nginx` : le serveur HTML + proxy pour PHP-FPM
* db
* adminer
* `portainer` : gestion graphique des containers docker
* `zwavejs2mqtt` : pour les objets zwave
* `mqtt` : serveur (broker) MQTT dédié

# Bullseye

comme Master (9 containers) mais utilise la version Debian 11 Bullseye + php7.4 pour le container Jeedom.

# Beta

Mix des 2 précédentes:
* Jeedom sur apache + supervisord
* db
* adminer
* MQTT
* ZWavejs2Mqtt
* node-red
* pas de installing ni nginx ni scheduler

# Traefik

Traefik est un reverse-proxy, permettant de gérer des noms de domaines et les certificats SSL (https) mais ne permet pas d'agir directement avec PHP-FPM, il faut donc conserver soit apache pour jeedom soit un autre nginx + php-fpm. [doc Traefik pour Docker](https://doc.traefik.io/traefik/v2.5/providers/docker/)

# Nginx

Concurrent de Traefik, cette branche l'a remplacé par Nginx Proxy Manager, un reverse-proxy configurable par une UI graphique très bien faite, qui gère également les certificats SSL.
Le docker-compose contient donc NPM, Portainer-CE, MQTT, ZWave, Jeedom sur Apache, une BDD (MariaDB), un cron dédié dans son propre container... 