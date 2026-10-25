# Etapes du build

* `Dockerfile.source` génère des images intermédiaires avec le code PHP + les dépendances Composer dans ghcr.io: *ghcr.io/pifou25/jeedom:source-8.2-integration*
* `Dockerfile` génère les images simples `http` dans DB
* `Dockerfile.full`génère les images AIO Standalone avec Supervisor et tous les services.

# Branches du dépot

## Master

docker-compose minimal pour 4 containers :
* `jeedom` : base apache-php + les extentions PHP nécessaires et en particulier XDebug.
* `mariaDb`
* `PhpMyAdmin`
* `premoweb/chadburn` pour le container qui émule la fonctionalité du 'cron'

Cette stack est utilisée pour débuger avec un IDE compatible Visual Studio Code par exemple. La configuration est incluse dans le rép `.vscode`.

**Démarrage simplifié **: le script d'initialisation de jeedom installe (git clone) Jeedom, et si un backup Jeedom est présent dans le répertoire backup, il l'installe également. 

## Develop, Integration

* develop = jeedom/core:develop + xdebug
* integration = pifou25/jeedom-core:integration + xdebug. L'intégration ajoute des PR persos qui sont automatiquement rebase depuis jeedom/core:develop si besoin

## Branche Traefik

Traefik est un reverse-proxy, permettant de gérer des noms de domaines et les certificats SSL (https) mais ne permet pas d'agir directement avec PHP-FPM, il faut donc conserver soit apache pour jeedom soit un autre nginx + php-fpm. [doc Traefik pour Docker](https://doc.traefik.io/traefik/v2.5/providers/docker/)

Contient tout un tas de containers, pour l'exemple : installing / jeedom / db / scheduler / portainer / homebridge / mqtt / zwave2mqtt / traefik / elastic-search / kibana / filebeat

## Branche Nginx

Concurrent de Traefik, cette branche l'a remplacé par Nginx Proxy Manager, un reverse-proxy configurable par une UI graphique très bien faite, qui gère également les certificats SSL.
Le docker-compose contient donc NPM, Portainer-CE, MQTT, ZWave, Jeedom sur Apache, une BDD (MariaDB), un cron dédié dans son propre container et PhpMyAdmin.
Créer le fichier .env avec les variables d'environnement minimales. Et éventuellement un backup dans le répertoire /backup qui sera importé au premier démarrage de la stack (initialisation) pour lancer directement un Jeedom fonctionnel. 
