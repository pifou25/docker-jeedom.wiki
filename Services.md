# Liste des services Docker

## Jeedom

Il s'agit d'une base buster avec php et - soit apache en tant que serveur HTTP, soit seulement le demon PHP-FPM pour mettre derrière un serveur proxy nginx.
cette image ne contient pas forcément le code applicatif php jeedom, celui-ci était dans un volume partagé et donc présent sur l'hôte de Docker.

## db - MariaDB

La base de données SQL du projet. Cette image persiste ses bases dans un répertoire partagé de l'hôte /data

## adminer

Facultatif, cet outil permet d'administrer la base de données. Jeedom contient tout ce qu'il faut pour installer et gérer sa base de données, adminer n'est donc pas nécessaire. D'autres applications pourront néanmoins être installées et partager la même db (même service db)

## MQTT

Eclipse-Mosquito, un serveur - broker - de messages MQTT

## zwaveJsMqtt

Le projet qui écoute le protocole ZWave et convertit les messages zwave dans le serveur MQTT et réciproquement

## Portainer

Outil graphique de gestion des images et containers Docker

## Nginx

Nécessaire si l'on choisit l'option PHP-FPM, le serveur Nginx reçoit les requêtes et les re-route selon des règles. C'est un serveur proxy.

## Ofelia - Scheduler

Cette image permet de programmer des tâches, comme cron. Remplace le cron dans les images, il permet de déclencher des tâches dans les autres containers actifs.

## Git - Installing

Cette image est utile à l'installation pour télécharger via git (clone) des projets sur l'hôte Docker, via un volume partagé. Il se lance, télécharge l'application puis s'arrête.

## Certbot

Cette image contient le script nécessaire pour générer / renouveler des certificats SSL. Un certain paramétrage est nécessaire (nom de domaine, email, clé et méthode d'authentification au fournisseur DSN)
