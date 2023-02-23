# Liste des services Docker

## Jeedom

Il s'agit d'une base Debian Buster avec php et - soit apache en tant que serveur HTTP, soit seulement le demon PHP-FPM pour mettre derrière un serveur proxy nginx.
cette image ne contient pas forcément le code applicatif php jeedom, celui-ci était dans un volume partagé et donc présent sur l'hôte de Docker.
[[Jeedom](https://jeedom.com/fr/)] [[Community / Docker](https://community.jeedom.com/c/materiel-jeedom-hardware/docker/81)] [[Docker Hub](https://hub.docker.com/r/jeedom/jeedom/)] [[Github](https://github.com/jeedom/core)]

## db - MariaDB

La base de données SQL du projet. Cette image persiste ses bases dans un répertoire partagé de l'hôte /data. [[docker](https://hub.docker.com/_/mariadb)]

## adminer

Facultatif, cet outil permet d'administrer la base de données. Jeedom contient tout ce qu'il faut pour installer et gérer sa base de données, adminer n'est donc pas nécessaire. D'autres applications pourront néanmoins être installées et partager la même db (même service db) [[Docker](https://hub.docker.com/_/adminer)] [[adminer.org](https://www.adminer.org/)] [[Github](https://github.com/vrana/adminer)] (Voir aussi PhpMyAdmin [Docker](https://hub.docker.com/_/phpmyadmin))

## MQTT

Eclipse-Mosquitto, un serveur - broker - de messages MQTT. [[docker](https://hub.docker.com/_/eclipse-mosquitto)] [[mosquitto.org](http://mosquitto.org/)]

## zwaveJsMqtt

Le projet qui écoute le protocole ZWave et convertit les messages zwave dans le serveur MQTT et réciproquement. [[docker](https://hub.docker.com/r/zwavejs/zwavejs2mqtt)] [[github](https://github.com/zwave-js/zwavejs2mqtt)] [[z-wave](https://www.z-wave.com/)] est devenu [zwave-js-ui](https://github.com/zwave-js/zwave-js-ui)

## Portainer

Outil graphique de gestion des images et containers Docker. [[Portainer CE (Community Edition)](https://www.portainer.io/products/community-edition)] [[Docker](https://hub.docker.com/r/portainer/portainer-ce)]

## Nginx

Nécessaire si l'on choisit l'option PHP-FPM, le serveur Nginx reçoit les requêtes et les redirige selon des règles. C'est un serveur proxy, il se configure via le fichier `nginx.conf` avec une syntaxe vaguement json. [[Guide Nginx Débutant](http://nginx.org/en/docs/beginners_guide.html)] [[Docker](https://hub.docker.com/_/nginx)]

## Scheduler

**Ofelia **- Cette image permet de programmer des tâches, comme cron. Remplace le cron dans les images, il permet de déclencher des tâches dans les autres containers actifs. [[Github](https://github.com/mcuadros/ofelia)] [[Docker hub](https://hub.docker.com/r/mcuadros/ofelia)] - Image: `docker pull mcuadros/ofelia`

Remplacé par le fork [[ChadBurn](https://github.com/PremoWeb/chadburn)] qui fait pareil mais en mieux.

## Git - Installing

Cette image est utile à l'installation pour télécharger via git (clone) des projets sur l'hôte Docker, via un volume partagé. Il se lance, télécharge l'application puis s'arrête. (mais ne marche pas - abandonné)

## Certbot

Cette image contient le script nécessaire pour générer / renouveler des certificats SSL. Un certain paramétrage est nécessaire (nom de domaine, email, clé et méthode d'authentification au fournisseur DSN). [Certbot OVH challenge](https://certbot-dns-ovh.readthedocs.io/en/stable/)

## Traefik

[Un proxy pour docker](https://doc.traefik.io/traefik/providers/docker/), est capable de gérer des noms de domaines / sous-domaines via de simples labels ajouté sur les autres containers. Il est donc le point d'entrée HTTP et / ou HTTPS et redirige les requêtes vers les autres containers. Il peut également gérer les certificats de sécurité. [[Docker](https://hub.docker.com/_/traefik)]

## Nginx Proxy Manager

Concurrent de Traefik, fait la même chose (reverse proxy + certificat SSL) mais tout en ligne via l'UI, alors que Traefik fonctionne uniquement par paramétrage (ligne de commande ou fichiers de configuration). (1ère connexion: Email: admin@example.com
Password: changeme) [[NPM Home page](https://nginxproxymanager.com/)] [[Docker](https://registry.hub.docker.com/r/jc21/nginx-proxy-manager)] [[Github](https://github.com/jc21/nginx-proxy-manager)] [[Configurer PHP-FPM](https://github.com/jc21/nginx-proxy-manager/issues/58#issuecomment-822000582)]

## WatchTower

Un service pour les monitorer tous - surveille le docker-hub et met à jour chaque image locale s'il y en existe une plus récente. [[WatchTower](https://containrrr.dev/watchtower/)] -Note pour Jeedom il faudra relancer les dépendances du plugin après MAJ du container par WatchTower [[voir ce topic](https://community.jeedom.com/t/docker-et-mise-a-jour-des-dependances/47940/14?u=pifou)]

## ELK - ElasticSearch Kibana Filebeat

Combo gagnant de 3 containers pour récolter les logs de Docker (Filebeat), les indexer (Elasticsearch), et les visualiser (Kibana).

https://www.sarulabs.com/post/5/2019-08-12/sending-docker-logs-to-elasticsearch-and-kibana-with-filebeat.html

## Yourls

[[Shortener URL](https://yourls.org/) ]gadget pour raccourcir les URL

## Bitwarden

Bitwarden est un gestionnaire de mots de passes. On peut utiliser l'application Mobile (Android ou Apple) et / ou Desktop (Windows Linux MacOS) et / ou les extensions de navigateurs (Chrome Edge & co). Les mots de passe sont conservés dans un coffre-fort online (dans le cloud) mais on peut également  héberger son propre serveur Bitwarden chez soi - [[notamment via Docker](https://hub.docker.com/r/bitwarden/setup)]. Mais il est très lourd (nombreux containers)
[[VaultWarden](https://github.com/dani-garcia/vaultwarden)] est une version light du serveur Bitwarden (1 seul container) fonctionnant sur un Raspberry (3 ou 4) et compatible avec les applications Bitwarden. [[Vaultwarden Backup](https://hub.docker.com/r/bruceforce/vaultwarden-backup)] permet de planifier un backup des données Bitwarden.

## Redis

Un outil pour mettre en cache, améliore la réactivité du système, est compatible Jeedom. [[docker](https://hub.docker.com/_/redis)] [[install](https://community.jeedom.com/t/moteur-de-cache-prise-en-charge-de-redis/46451/6?u=pifou)]

## CrowdSec

Equivalent de Fail2Ban pour les containers Docker [[Docker](https://hub.docker.com/r/crowdsecurity/crowdsec)] [[Secure Compose Stack with CrowdSec](https://www.crowdsec.net/blog/secure-docker-compose-stacks-with-crowdsec)]

## TODO : Serveur de mails SMTP

... work in progress ...

# Stack

Un fichier docker-compose représente une "stack" donc un empilement de containers. Il n'est pas idéal d'en empiler trop: certes c'est pratique de pouvoir lancer toute la stack en une seule commande `docker-compose up -d` mais un tel couplage pose problème, pour le backup, pour arrêter / relancer une partie seulement de la stack...
